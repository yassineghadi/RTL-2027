# Reading guide

Use one assigned section for 15–20 minutes. Close it and redraw the rule from memory. Record the revision used. References are linked, not redistributed.

**Stream** · [Arm • AMBA AXI-Stream IHI 0051B](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c?token=#page=18) — §2.2, handshake signaling. Sketch a stall and a transfer on adjacent edges.

**Harris** · [Harris & Harris • Digital Design and Computer Architecture, RISC-V Edition](https://pages.hmc.edu/harris/ddca/ddcarv.html) — Use the chapters on sequential logic, digital building blocks, microarchitecture and memory. The companion material is sufficient to begin.

**MIT** · [MIT OCW • 6.004 Computation Structures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/resources/pipelining/) — Work the pipelining example on paper first. Contrast contamination delay, propagation delay and throughput.

**Formal** · [YosysHQ • SymbiYosys quick start](https://github.com/YosysHQ/sby/blob/main/docs/source/quickstart.rst) — Reproduce a bounded run and a cover trace. Record tool and solver versions.

**Timing** · [AMD UG906 • Setup and recovery](https://docs.amd.com/r/2021.2-English/ug906-vivado-design-analysis/Setup/Recovery-Relationship) — Translate timing terms to the selected tool. This is a reference for equations, not a Gowin command guide.

**CDC** · [AMD • Single-bit synchronizer](https://docs.amd.com/r/en-US/ug953-vivado-7series-libraries/XPM_CDC_SINGLE) — Compare level sampling with the pulse contract below. Treat vendor macros as examples.

**Pulse** · [AMD • Pulse transfer](https://docs.amd.com/r/en-US/pg382-xpm-cdc-generator/XPM_CDC_PULSE) — Identify event spacing and reset assumptions before proposing an alternative.

**APB** · [Arm • AMBA APB protocol specification, IHI 0024](https://developer.arm.com/documentation/ihi0024/latest/) — Look up setup, access, wait states and error response. Use the edition supporting the signals you implement.

**AXI** · [Arm • AMBA AXI and ACE specification, IHI 0022H](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H_amba_axi_protocol_spec.pdf) — Read A3 on single-interface requirements and A6 on ordering. Restrict exercises to AXI4.

**Board** · [Sipeed • Tang Nano 20K](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html) — Use the board schematic and demos linked by Sipeed. Verify the physical revision and clock before choosing pins.

**Synth** · [YosysHQ • Yosys](https://github.com/YosysHQ/yosys) — Use generic synthesis for relative comparisons. Keep mapped FPGA implementation evidence separate.

**RV** · [RISC-V International • RV32I](https://docs.riscv.org/reference/isa/unpriv/rv32.html) — Check instruction format, arithmetic, control transfer and memory semantics for the supported set.

**Priv** · [RISC-V International • Privileged architecture](https://docs.riscv.org/reference/isa/v20250508/_attachments/riscv-privileged.pdf) — Look up medeleg, satp and Sv32. Draw the walk before coding.

**IO** · [RISC-V International • IOMMU architecture](https://docs.riscv.org/reference/iommu/v20260222/iommu_intro.html) — Start with the introduction. Follow the device-context and translation chapters. Contrast each simplification with the full architecture.

**Sim** · [Verilator • Example binary execution](https://verilator.org/guide/latest/example_binary.html) — Compile a timed SystemVerilog testbench with --binary. Save version, command, seed and exit result.

**Test** · [cocotb • Writing testbenches](https://docs.cocotb.org/en/stable/writing_testbenches.html) — Optional Python scoreboards. Choose sampling phases deliberately and compare pre-edge transfers consistently.

**Patt** · [Patterson & Hennessy • Computer Organization and Design, RISC-V Edition](https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6) — Optional second textbook for pipelined datapaths and caches. Use a library copy if available.
