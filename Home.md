# riscv3-core — Wiki

A 3-stage in-order RV32I pipeline written from scratch in Verilog.

This page goes deeper than the README: it covers *why* the design is
shaped the way it is, what the alternatives were, and what broke while
building it.

---

## 1. Overview

| | |
|---|---|
| ISA | RV32I base integer, minus `FENCE`, `ECALL`, `EBREAK`, CSRs |
| Pipeline | 3 stages: IF/ID, EX, WB |
| Data hazards | resolved with **no stalls at all** |
| Control hazards | 1-cycle bubble on a taken branch or jump |
| Language | Verilog (plain, not SystemVerilog) |
| Verification | cocotb, 5 self-checking test groups |
| Lint | clean under `verilator --lint-only -Wall` |

---

## 2. Why three stages instead of five

The textbook RISC pipeline is IF → ID → EX → MEM → WB. Splitting fetch
and decode into separate stages makes each stage shorter, but it also
means an instruction reads its registers a full cycle after it was
fetched, which widens the window in which a previous instruction can
still be in flight holding the value it needs.

Here **fetch and decode share one stage**: the instruction is fetched,
decoded, and its register operands read, all in the same cycle. That has
three consequences worth being able to explain:

1. **Fewer hazard cases.** The only RAW hazard that needs real
   forwarding hardware is "the instruction immediately ahead of me is
   about to write the register I need."
2. **Longer critical path in stage 1.** Instruction memory read +
   decode + register file read all happen back to back. In a real
   implementation this stage would likely limit the clock.
3. **Cheaper control.** No hazard-detection unit, no stall logic, no
   pipeline-freeze plumbing.

That is the trade: stage-1 timing paid for control simplicity.

---

## 3. Hazard handling in detail

### 3.1 RAW, one instruction apart

```
add x3, x1, x2      ← in EX
sub x4, x3, x1      ← in IF/ID, needs x3
```

The `add` has not written back yet. A **single forwarding mux at the
EX-stage ALU inputs**, sourced from whatever is currently in WB, supplies
the value. This is the only forwarding path in the design.

```verilog
wire fwd_rs1 = wb_reg_write && (wb_rd_addr != 5'd0)
                            && (wb_rd_addr == id_ex_rs1_addr);
```

### 3.2 RAW, two instructions apart

```
add x3, x1, x2      ← in WB, writing x3 this cycle
nop
sub x4, x3, x1      ← in IF/ID, reading x3 this cycle
```

The write and the read happen on the same clock edge. Rather than adding
a second forwarding path, the register file itself resolves it with a
**write-first bypass**: if this cycle's write address matches a read
address, the read port returns the value being written instead of the
stored value.

```verilog
assign rs1_data = (rs1_addr == 5'd0) ? 32'd0 :
                  (we && (rd_addr == rs1_addr)) ? rd_data : regs[rs1_addr];
```

This is one mux inside the register file instead of extra hardware in the
datapath, and it is a real technique, not a simulation trick — it maps to
a bypass on a synchronous-write register file.

### 3.3 Load-use — the interesting one

In a 5-stage pipeline this hazard is unavoidable:

```
lw  x3, 0(x1)
add x4, x3, x2      ← needs x3 before MEM has produced it
```

The classic answer is a 1-cycle stall. **Here it needs no stall**,
because data memory is modelled with a combinational (asynchronous)
read, so the loaded value is available in the same cycle the address is
computed, and the existing forwarding mux carries it.

**Be honest about this in an interview:** it works because of the memory
model. A real SRAM has a registered read, and that would reintroduce the
load-use stall. Knowing *why* your design avoids it — and under what
assumption — is more valuable than the fact that it does.

### 3.4 Control hazards

Branches and jumps resolve in EX. By then the next instruction has
already been fetched speculatively (the design always predicts
not-taken). When the branch is taken, the core:

1. redirects the PC to the computed target, and
2. flushes the ID/EX register, turning the wrong-path instruction into a
   bubble.

Cost: **1 cycle per taken branch**. Not-taken branches are free.

---

## 4. Module map

| File | Role |
|---|---|
| `rtl/riscv3_core.v` | the pipeline: PC, stage registers, forwarding, flush, memory alignment |
| `rtl/decoder.v` | instruction fields, immediates for all five formats, control signals, illegal-opcode flag |
| `rtl/regfile.v` | 32×32 register file, x0 hardwired to zero, write-first bypass |
| `rtl/alu.v` | add/sub, shifts (logical and arithmetic), comparisons, logic ops |
| `rtl/branch_unit.v` | the six branch conditions, kept out of the ALU |
| `sim/imem.v`, `sim/dmem.v` | behavioural memories, **simulation only** |
| `sim/soc_top.v` | wraps core + memories so the testbench has one DUT |

`riscv3_core.v` is the only file you would instantiate in a real SoC. It
exposes plain `imem`/`dmem` ports so the behavioural memories can be
swapped for real SRAM or a bus interface.

---

## 5. Load and store alignment

Loads and stores of all widths are supported: `LB LH LW LBU LHU` and
`SB SH SW`. Two pieces of logic make this work:

- **Stores** shift the write data into the correct byte lane and assert
  matching byte strobes (`dmem_wstrb`).
- **Loads** select the addressed byte or halfword out of the returned
  word and sign- or zero-extend it depending on the opcode.

The byte offset comes from the bottom two bits of the computed address.

---

## 6. Verification

The testbench builds small RV32I programs **in Python** (`tb/riscv_asm.py`
is a minimal instruction encoder, not a full assembler), pokes them into
instruction memory, runs the core, then checks the architectural
register file and data memory against hand-computed values.

| Test | What it proves |
|---|---|
| `test_alu_and_forwarding` | R-type ops plus back-to-back and 2-apart RAW hazards |
| `test_shifts_and_immediates` | shifts incl. arithmetic right, I-type variants, LUI/AUIPC |
| `test_store_load_and_load_use_forwarding` | all load/store widths, sign vs zero extension, and the load-use path |
| `test_branch_taken_and_not_taken` | taken branch skips the right instruction, not-taken falls through |
| `test_jal_and_jalr` | link values and register-computed targets |

Marker registers are used for control-flow tests: an instruction on the
wrong path writes a value that must **never** appear, so a broken flush
shows up as a failed assertion rather than by accident.

Run with:

```bash
cd tb && make
```

---

## 7. Bugs found while building this

Worth remembering — these are the kind of thing interviewers like to
hear about, because they show a debugging process rather than a lucky
first attempt.

1. **Register file had no reset.** Values from a previous test lingered
   into the next one. Correct behaviour is to zero all registers on
   reset; the missing reset made tests pass or fail depending on run
   order.
2. **A wrong branch offset in a test program.** Not an RTL bug — the
   *testbench* was wrong. Worth noting that a failing test does not
   automatically mean a broken design.

---

## 8. Known limitations

- No CSRs, no traps. Illegal instructions are *detected* and reported on
  `dbg_illegal`, but nothing happens as a result.
- No `FENCE`, `ECALL`, `EBREAK`.
- Combinational instruction and data memory. A real memory would change
  both the timing story and the load-use analysis (section 3.3).
- Always-not-taken branch prediction.
- No interrupts.

---

## 9. Possible next steps

- **Early branch resolution:** compute simple branch conditions in stage
  1 to remove the taken-branch bubble for the common case.
- **CSR file and trap vector:** turn the existing illegal-instruction
  detection into a real exception path.
- **Registered memory interface:** switch `dmem` to a synchronous read
  and add the load-use stall that then becomes necessary. This is a good
  exercise precisely because it forces a hazard-detection unit into the
  design.
- **Run the core through a synthesis flow** (Yosys → OpenLANE) to get
  real area and timing numbers.
