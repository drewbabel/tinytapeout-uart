# tinytapeout-uart

[![gds](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/gds.yaml/badge.svg)](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/gds.yaml) [![test](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/test.yaml/badge.svg)](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/test.yaml) [![formal](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/formal.yaml/badge.svg)](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/formal.yaml) [![docs](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/docs.yaml/badge.svg)](https://github.com/drewbabel/tinytapeout-uart/actions/workflows/docs.yaml)

A configurable FIFO-buffered UART with an AMBA APB register block in SystemVerilog, hardened on SkyWater SKY130 for the [Tiny Tapeout](https://tinytapeout.com) TTSKY26c shuttle, with:

- A transmitter serializing each byte behind start and stop bits, with optional even or odd parity.
- A receiver with 16x oversampling, mid-bit sampling, and framing and parity error detection.
- A 16-deep `sync_fifo` on each path, decoupling the host interface from the serial timing.
- Synchronized, edge-detected push and pop strobes that transfer 1 byte per pulse.
- A 3-pin serial input to the APB configuration registers for baud rate, parity, and loopback.

![Tile block diagram](docs/uart_tile_block.svg)

## Verification

| Suite | Method |
|-------|--------|
| `test/test.py` | Self-checking cocotb suite through the tile pins, run at RTL and gate level |
| `test/csr` | APB registers and serial adapter |
| `test/uart` | Parity and runtime baud through a `uart` core loopback |
| `test/harness` | Bring-up harness, run at RTL and gate level |
| `formal/` | Unbounded SymbiYosys proofs of `uart_tx` and `uart_rx` |

The cocotb suite covers randomized loopback, framing and parity errors, a 4% baud mismatch, FIFO overflow, and every APB register. The proofs use k-induction to show that `tx_ready` stays low in the start and data states and that the receiver's valid and error pulses last 1 cycle.

## Implementation

The LibreLane signoff run closes the hardened netlist at the 50 MHz tile clock across every corner.

| Metric | Value |
|--------|-------|
| Clock | 50 MHz |
| Worst setup slack | 1.47 ns |
| Worst hold slack | 0.11 ns |
| Die area | 36347 µm² |
| Standard cell utilization | 86% |
| Sequential cells | 476 |

## Building and running

```
make                                   # top-level cocotb suite, run from test/
make GATES=yes                         # gate-level simulation against the hardened netlist
make -C csr                            # CSR register block in isolation
make -C csr -f Makefile.adapter        # CSR serial adapter plus register block
make -C uart                           # parity and runtime baud

sby -f formal/uart_tx.sby              # transmitter proofs, run from the repo root
sby -f formal/uart_rx.sby              # receiver proofs

pip install pyserial                   # bring-up harness dependency
python3 demo/harness.py                # full bring-up ladder
python3 demo/harness.py --ft232 none   # no adapter, link stages skipped
python3 demo/harness.py --terminal     # end in a live echo terminal
```

`demo/harness.py` is the bring-up test for the tile. The [datasheet](docs/info.md) covers the pins, the register protocol, and the baud divisor.

### Tool versions

Icarus Verilog 13.0, cocotb 2.0.1, SymbiYosys 0.66 with Z3, and Verilator for lint. The GDS flow runs LibreLane 3.0.3 on the SKY130A PDK.

## The die

The design occupies a 1x2 tile, shown in the [interactive 3D viewer](https://drewbabel.github.io/tinytapeout-uart/).

![Die render](https://drewbabel.github.io/tinytapeout-uart/gds_render.png)
