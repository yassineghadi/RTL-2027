# Six project reviews

Each project needs a contract, design diagram, independent reference, negative test, reproducible run and one measured trade-off. Retain test commands, versions, seeds, expected and observed results. Review in English. Any open data-loss, ordering, permission or timing-contract defect blocks a pass.

## P1 · Streaming RTL · W08

Build an unsigned streaming multiply-add core with two inputs selected by fair arbitration. Each item contains three 8-bit operands and a tag. Return a 16-bit product plus addend and the same tag. Preserve grant order and hold all payload fields on a stall. Reset discards outstanding work.

**Acceptance** — Show a simultaneous swap, a prolonged stall, fair service and a randomized scoreboard with five seeds. Demonstrate one output per edge after filling with no stalls. Compare two FIFO depths.

## P2 · Clocks, resets and timing · W16

Move ordered 16-bit events across two unrelated clocks through a depth-8 asynchronous FIFO. Honor backpressure and use coordinated reset with domain-local release. Count transfers locally. Do not assume independent mid-traffic resets are safe.

**Acceptance** — Test ratios 1:5, 1:1 and 5:1 with phase offsets and at least 1,000 accepted words per ratio. Show flag timing at wrap, a constrained timing example, a CDC audit and a bounded property check. State physical limitations.

## P3 · AXI4 DMA · W24

Build an APB-controlled, single-channel 64-bit memory copy engine. One ID, INCR only, up to 16 full-width beats. Reject zero, unaligned, overlapping and overflowing spans before access. Use separate 4 KiB limits on read and write. Keep AXI4-Lite as a separate exercise.

**Acceptance** — Check 100 legal copies plus directed rejections, independently delayed channels and read/write faults. Compare every destination byte and guards. Show B response handling and an exact-boundary split.

## P4 · Tang Nano 20K · W30

Reuse the stream arithmetic core with UART, a bounded frame and one command in flight. Provide host script, board-revision-specific constraints and a reproducible build recipe. Keep programmer and serial connection steps local.

**Acceptance** — Compare 1,000 replies on real hardware against an independent host model. Show a reset or timeout recovery, post-route report and a short demo. Mark simulation-only work incomplete if the board is unavailable.

## P5 · RV32I and memory · W38

Finish a multicycle teaching core with at least ADD, SUB, ADDI, LW, SW, BEQ and JAL. State the reset PC, unsupported operation policy and aligned memory convention. Model hazards and caching separately.

**Acceptance** — Show retirement traces for three short programs at two memory latencies, correct x0, branch and store behavior, and a CPI table. Compare two cache sizes. Label implemented subset and model-only features.

## P6 · I/O translation · W46

Prototype a device-tagged TLB in RTL with 4 KiB pages, a 32-bit address model, permissions, first-fault state and invalidation. Use a software walker and a trace-driven DMA adapter if needed. Exclude compliance, virtualization and production isolation claims.

**Acceptance** — Run 1,000 requests for each of two workloads at 4 and 16 entries. Demonstrate isolation, denial, refill race handling and cross-page behavior. Attribute latency and area values to the right model or report.
