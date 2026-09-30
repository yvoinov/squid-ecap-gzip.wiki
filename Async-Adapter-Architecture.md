# Async Adapter Architecture

The GZIP/DEFLATE adapter is implemented as an asynchronous eCAP adapter.
The eCAP host thread does not perform compression. Input data is copied into
per-transaction queues, processed by a worker pool, and returned to the host
through the eCAP asynchronous notification mechanism.

The implementation is based on C++11 facilities and the public libecap API.
The adapter does not use std::tr1 internally.

## Architecture

The adapter has two execution domains:

1. The eCAP host/event-loop thread.
2. A pool of compression worker threads.

Each Xaction owns its input and output queues. Service owns the worker pool
and the two service-level scheduling queues.

```
Service
  |
  +-- WorkQueue  ---> worker threads ---> Xaction::processOne()
  |
  +-- ReadyQueue ---> Service::resume() ---> host Xaction callbacks
  |
  +-- Workers

Xaction
  |
  +-- CompressionContext
  |     +-- inputQueue
  |     +-- outputQueue
  |     +-- z_stream
  |     +-- compression state
  |
  +-- SchedulerContext
  |     +-- workScheduled
  |     +-- readyScheduled
  |     +-- stopped
  |
  +-- transaction state
  +-- atEnd
```

Service is non-owning from Xaction's point of view. Xaction keeps a raw
Service pointer. The Xaction keeps a weak self-reference used to obtain a
shared pointer when scheduling itself.

## Service lifecycle

Service implements the eCAP asynchronous service interface:

```
configure()
reconfigure()
start()
suspend()
resume()
stop()
retire()
makeXaction()
```

The adapter reports asynchronous operation through:

```
makesAsyncXactions() == true
```

start() creates the configured number of worker threads. The default worker
count is the number reported by std::thread::hardware_concurrency(), with one
worker used when that value is unavailable. The configured count is limited
to 64 workers.

stop() sets the atomic stopping flag and wakes all workers. Workers finish
any transaction already removed from WorkQueue but do not schedule additional
work while stopping. stop() waits for every worker to finish and then clears
the work and ready queues.

Workers wait on WorkCondition while WorkQueue is empty. A worker exits when
stopping is requested and there is no queued work.

## Work scheduling

Each transaction has one work scheduling token:

```
workScheduled
```

The token is protected by WorkMutex and represents the transaction's single
active work scheduling slot. While the token is set, the transaction either
has an entry in WorkQueue or is being processed by a worker that removed
that entry. A transaction therefore cannot acquire a second work scheduling
slot while its current work turn is still active.

enqueue() checks the stopping state and workScheduled while holding
WorkMutex. If the transaction already has a work scheduling slot, it is not
queued again. Otherwise the token is set and the transaction is appended to
WorkQueue.

A worker removes a transaction from WorkQueue while holding WorkMutex and
then calls processOne() without holding WorkMutex. The work scheduling token
remains set while processOne() is running.

After processOne() returns, the worker acquires WorkMutex and then the
CompressionContext::queueMutex. While both locks are held, it checks whether more
input or finalization work is pending. If work remains, the transaction is appended
to WorkQueue and the existing work scheduling token remains set. If no work
remains, the worker clears workScheduled and releases the scheduling slot.

This prevents a producer from adding work between the worker's pending-work
check and clearing the scheduling token. Without this synchronization, a
producer could append new input while the token was still set, observe the
existing scheduling slot, and return; the worker could then clear the token
without requeueing the transaction, leaving the new input unprocessed.

Only one input chunk or one final-compression operation is processed per
worker queue turn. This prevents a large transaction from monopolizing one
worker while other transactions are waiting.

## Ready scheduling

Host notification uses a separate atomic token:

```
readyScheduled
```

signalReady() obtains the transaction's shared self-reference and uses
compare_exchange_strong() to ensure that a transaction is present in
ReadyQueue at most once at a time.

ReadyQueue is protected by ReadyMutex. Service::ready() checks the stopping
state and appends the transaction while holding ReadyMutex.

The eCAP event loop eventually calls Service::resume(), which swaps
ReadyQueue under ReadyMutex and processes the pending transactions outside
the queue lock.

For each ready transaction:

```
readyScheduled = false
Xaction::resumeHost()
```

resumeHost() checks the transaction lifecycle state and calls the host
Xaction's resume() method for an active transaction.

This keeps host callbacks out of the worker threads.

## Transaction data flow

A transaction follows this general path:

```
host
  |
  | noteVbContentAvailable()
  v
host->vbContent()
  |
  | copy
  v
Xaction::compression.inputQueue
  |
  | enqueue()
  v
WorkQueue
  |
  | worker
  v
processOne()
  |
  | processInput()
  v
zlib
  |
  v
Xaction::compression.outputQueue
  |
  | signalReady()
  v
ReadyQueue
  |
  | Service::resume()
  v
host resume()
  |
  | abContent()
  v
compressed data
  |
  | abContentShift()
  v
outputQueue consumption
```

The host remains responsible for driving the eCAP transaction. Workers only
perform compression and transaction-local queue/state operations.

## Input handling

noteVbContentAvailable() obtains available virgin-body data with:

```
hostx->vbContent(0, libecap::nsize)
```

The returned data is copied into an InputChunk and appended to inputQueue.
The corresponding virgin-body data is then consumed with vbContentShift().

An input chunk is therefore independent of the host buffer before it is
submitted to a worker.

noteVbContentDone() records the final state and schedules the transaction for
final compression. The atEnd flag is retained so that the final
noteAbContentDone() notification can preserve the host's end-of-message
state.

## Worker-side compression

processOne() removes either:

```
- one InputChunk from inputQueue, or
- the pending finalization request.
```

The queue mutex is held only while transaction state and queue ownership are
changed. Compression itself runs without queueMutex.

For normal input, processInput() updates the original byte count and, for
GZIP mode, the CRC32 checksum.

The output buffer size is based on zlib's deflateBound() for the actual input
chunk, plus the adapter's fixed zlib overhead allowance. There is no
fixed-size output chunk heuristic.

The first GZIP input chunk receives the ten-byte GZIP header. Subsequent
chunks continue the same deflate stream.

Compression uses:

```
deflate(..., Z_SYNC_FLUSH)
```

The complete input chunk must be consumed. A zlib error or unconsumed input
marks the transaction as failed and discards pending input and output.

## Final compression

After the host signals end of input, processOne() calls finishCompression().

The final operation uses:

```
deflate(..., Z_FINISH)
```

The final output buffer uses the same fixed zlib overhead allowance. On GZIP
output, the adapter appends the eight-byte GZIP trailer containing CRC32 and
ISIZE.

After final compression, zlib is closed with deflateEnd().

The compression log records the total original size, total compressed size,
compression ratio, content type, and selected encoding.

## Output handling

Output data is stored as OutputChunk objects:

```
struct OutputChunk {
    std::vector<unsigned char> data;
    std::size_t offset;
};
```

abContent() exposes a slice of the first output chunk without copying it.

abContentShift() advances the current chunk offset. When the chunk is fully
consumed it is removed from outputQueue.

If another output chunk remains, the host is notified that more adapted
content is available. If compression has finished and no output remains,
signalReady() schedules the final host notification.

The adapter does not clamp abContentShift() internally. The size supplied by
the host is consumed according to the eCAP content-shift contract.

## Completion and failure

resume() is the host-facing transaction state bridge.

When normal output is available, it calls:

```
hostx->noteAbContentAvailable()
```

When all output has been consumed and final compression has completed, it
calls:

```
hostx->noteAbContentDone(atEnd)
```

The final notification changes the adapted-body and virgin-body operation
states to complete.

Worker-side compression errors set processingFailed. The worker then
schedules the transaction through the normal ready path. resume() detects
processingFailed, clears pending transaction data and calls:

```
hostx->adaptationAborted()
```

This keeps worker-side failures and host-side eCAP callbacks separated.

## Synchronization

The adapter uses separate synchronization domains for the two service
queues.

```
WorkMutex
    protects WorkQueue, workScheduled, and ActiveWork.

ReadyMutex
    protects ReadyQueue.

Stopping
    is atomic because it is accessed by worker threads and the
    controlling thread without holding WorkMutex.
```

Each Xaction has:

```
CompressionContext::queueMutex
    protects inputQueue, outputQueue and compression state shared
    between host and worker execution paths.

SchedulerContext
    contains transaction scheduling and stopped state.
```

The work scheduling token is protected by WorkMutex rather than being atomic.
The mutex makes checking the token, inspecting pending transaction work, and
changing queue ownership part of one synchronization protocol.

readyScheduled is atomic because it is used by host and worker execution
paths to deduplicate ready notifications without holding ReadyMutex across
the scheduling decision.

There is no nested locking between WorkMutex and ReadyMutex.

The worker requeue path uses a fixed lock order:

```
WorkMutex -> CompressionContext::queueMutex
```

After processOne() returns, the worker acquires WorkMutex and then the
CompressionContext::queueMutex. While both locks are held, it checks whether the
transaction still has pending input or finalization work and whether it may
be requeued. If work remains, the transaction is appended to WorkQueue and
workScheduled remains set. Otherwise workScheduled is cleared.

This ordering closes the lost-work race between the worker finishing a queue
turn and the host thread submitting new input. A producer cannot append new
input and observe a cleared scheduling token between the worker's pending-work
check and its requeue decision.

No code path acquires CompressionContext::queueMutex and then WorkMutex, so the worker
requeue path does not introduce a lock-order cycle.

ActiveWork is modified while holding WorkMutex and counts transactions
currently removed from WorkQueue and being processed by workers.

zlib state belongs exclusively to its Xaction and is accessed by the worker
performing that transaction's compression.

## Host callback boundary

Worker threads never call host resume callbacks directly.

Worker-side code may call signalReady(), which only schedules the Xaction in
ReadyQueue. The host/event-loop side later calls resumeHost(), and only that
path invokes the host Xaction's resume() method.

This separation prevents compression workers from executing host event-loop
callbacks.

## Transaction state

The transaction uses explicit operation states:

```
opUndecided
opOn
opComplete
opNever
```

receivingVb describes virgin-body production.
sendingAb describes adapted-body production.

Additional flags track:

```
CompressionContext
    finalPending
    compressionFinished
    processingFailed
    zstreamInitialized

SchedulerContext
    stopped
    workScheduled
    readyScheduled

Xaction
    atEnd
```

The state transitions are protected by CompressionContext::queueMutex where they are
shared between the host and worker execution paths.

## Service configuration

The service accepts these adapter parameters:

```
maxsize
level
errlog
errlogname
complog
complogname
workers
bypassable
```

maxsize defaults to 16777216 bytes.

level defaults to 6 and is limited to the zlib range 0 through 9.

workers defaults to the detected logical processor count and is limited to
64.

bypassable is accepted because Squid passes it to eCAP services; the adapter
does not use the value.

Error logging is disabled unless errlog is enabled. Compression logging is
controlled independently by complog.

The default log files are:

```
/var/log/ecap_gzip_err.log
/var/log/ecap_gzip_comp.log
```

## Compression mode

The adapter selects GZIP when the request accepts gzip. If gzip is not
selected but deflate is accepted, it uses the DEFLATE format.

GZIP mode uses a raw DEFLATE stream with the GZIP header and trailer supplied
by the adapter. Plain DEFLATE mode uses zlib's normal DEFLATE stream.

The response is not adapted when the required response/request conditions
are not satisfied. The original message is then passed through unchanged.

## Ownership model

The adapter uses the libecap shared-pointer types exposed by the eCAP API.
There is no internal std::tr1 dependency.

Service creates each Xaction and retains no ownership of it after returning
the eCAP pointer. Xaction stores the Service pointer as non-owning state.

The Xaction self-reference is weak so that scheduling can acquire a shared
reference only while a queued operation needs to keep the transaction alive.

WorkQueue and ReadyQueue hold shared references while transactions are
queued.

## Design properties

The asynchronous design provides these properties:

* Compression does not run on the eCAP host/event-loop thread.
* A transaction cannot occupy a worker indefinitely because only one input
  chunk is processed per worker queue turn.
* A transaction has at most one active work scheduling slot at any time.
* The work scheduling token remains set from queue insertion through the
  corresponding worker processing turn and is cleared only when no further
  work remains.
* A transaction cannot be placed in the ready queue more than once while its
  ready scheduling token is set.
* Host callbacks are executed through the host/event-loop resume path.
* Input and output buffers are owned by the transaction while asynchronous
  processing is in progress.
* Output sizing is based on zlib's actual input bound rather than a
  hand-tuned chunk-size heuristic.
* Work and ready scheduling use separate synchronization domains.
* The worker scheduling protocol prevents lost work when new input arrives
  concurrently with completion of a worker queue turn.
* The public eCAP interface remains the boundary between the adapter and
  the host implementation.
