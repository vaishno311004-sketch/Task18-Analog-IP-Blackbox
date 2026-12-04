# Task 18 — Analog IP as Black Boxes

**VSDBabySoC | RTL synthesis | SKY130 | Analog IP integration**

## Objective

Investigate the limitations of synthesizing analog behavioural models, perform baseline simulation, and synthesize the digital portion of VSDBabySoC while preserving the PLL and DAC as black boxes.

## Tools and environment

| Tool | Version |
|---|---|
| Yosys | 0.52 |
| Icarus Verilog | 12.0 |
| GTKWave | 3.3.126 |
| GNU Make | 4.4.1 |
| Python | 3.14.4 |
| SandPiper | TL-Verilog compiler |
| Technology | SKY130 |

```bash
mkdir -p ~/Task18
cd ~/Task18
git clone https://github.com/manili/VSDBabySoC.git
cd VSDBabySoC
python3 -m venv .venv
source .venv/bin/activate
pip install sandpiper-saas
```

## 1. Architecture and predictions

![Handwritten architecture](handwritten/handwritten_architecture.webp)

*Figure 1 — Handwritten architecture and predictions.*

The PLL generates the processor clock from REF. RVMYTH receives the clock and reset and produces a 10-bit digital signal, RV_TO_DAC. The DAC converts this signal to a real-valued behavioural output. Digital synthesis maps the processor to standard cells while retaining the analog macro interfaces.

| Construct | Predicted limitation |
|---|---|
| `real` declarations | Not ordinary synthesizable digital signals |
| Variable `#delay` | Models simulation timing rather than physical hardware |
| `$itor` | Integer-to-real conversion |
| `$realtime` | Simulation-time measurement |
| Analog behavioural arithmetic | Cannot directly implement the analog circuit through digital synthesis |

## 2. Pre-synthesis simulation

```bash
make pre_synth_sim
gtkwave output/pre_synth_sim/pre_synth_sim.vcd
```

![Pre-synthesis waveform](screenshots/pre_synthesis_waveform.webp)

*Figure 2 — Baseline behavioural simulation.*

REF is the reference clock, CLK is the PLL-generated clock, reset initializes the processor, and RV_TO_DAC[9:0] carries digital data. The internal real-valued DAC OUT is displayed in analog step format. The changing digital values correspond to a staircase-shaped analog output. For normalized reference values of 1 and 0, the DAC equation is OUT = D/1023. For example, hexadecimal 276 is decimal 630, giving an output of approximately 0.615836. This demonstrates behavioural conversion, not physical analog performance.

## 3. Reset waveform

![Reset waveform](screenshots/reset_waveform.webp)

*Figure 3 — Initial simulation and processor reset.*

The active-high reset pulse initializes the processor. The waveform shows the transition from initially unknown digital data to defined values after initialization, with the DAC responding to the processor output. The reset assertion and deassertion were estimated from the waveform at approximately 20 ns and 120 ns respectively.

## 4. Direct synthesis experiments

```bash
mkdir -p logs
yosys -p "read_verilog src/module/avsddac.v; synth -top avsddac" 2>&1 | tee logs/dac_direct_synthesis.log
yosys -p "read_verilog src/module/avsdpll.v; synth -top avsdpll" 2>&1 | tee logs/pll_direct_synthesis.log
```

![Direct synthesis failure](screenshots/analog_direct_synthesis_failure.webp)

*Figure 4 — Yosys errors when reading the analog behavioural models.*

Both experiments failed during Verilog parsing with `unexpected TOK_REAL`: the DAC at line 14 and the PLL at line 8. This confirms the predicted limitation of the encountered real-valued declarations in Yosys 0.52.

## 5. Source-code analysis

```bash
nl -ba src/module/avsddac.v | head -40
nl -ba src/module/avsdpll.v | head -40
```

![Analog source constructs](screenshots/analog_source_constructs.webp)

*Figure 5 — Source inspection of analog behavioural constructs.*

| Module | Line | Construct | Purpose |
|---|---:|---|---|
| DAC | 14 | `reg real OUT` | Real-valued output |
| DAC | 15–16 | `wire real` | Reference values |
| DAC | 18 | `real NaN` | Real variable |
| DAC | 38 | `$itor(Dext)` | Integer-to-real conversion |
| PLL | 8 | `real period, lastedge, refpd` | Timing variables |
| PLL | 19 | `#(period / 2.0)` | Behavioural clock delay |
| PLL | 33 | `$realtime` | Simulation time |
| PLL | 36 | `refpd / 8.0` | Clock period adjustment |

Only the first real declaration in each module was directly rejected in these experiments. The other limitations were identified by inspecting the source, not by separate synthesis failures.

## 6. Liberty-based black-box synthesis

```tcl
read_liberty -lib ./lib/avsdpll.lib
read_liberty -lib ./lib/avsddac.lib
read_liberty -lib ./lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

![Liberty import](screenshots/liberty_import.webp)

*Figure 6 — Successful Liberty library import.*

Yosys imported one PLL cell type, one DAC cell type and 428 SKY130 standard-cell types. The `-lib` option creates black-box cell definitions, so Yosys can recognize the analog interfaces without reading their behavioural implementation. The standard-cell library enables digital technology mapping.

## 7. Full SoC synthesis

```bash
mkdir -p output/synth logs
cd src
yosys -s script/yosys.ys 2>&1 | tee ../logs/blackbox_synthesis.log
cd ..
ls -lh output/synth/
```

![Synthesized netlist](screenshots/synthesized_netlist.webp)

*Figure 7 — Generated gate-level Verilog netlist.*

The existing synthesis script reads the SoC and processor RTL, imports the libraries, synthesizes and maps digital logic, flattens the design and writes `output/synth/vsdbabysoc.synth.v`. The generated file is approximately 741 KB, confirming successful netlist generation.

## 8. Black-box verification

```bash
grep -n -A 5 'avsddac dac' output/synth/vsdbabysoc.synth.v
grep -n -A 6 'avsdpll pll' output/synth/vsdbabysoc.synth.v
```

![Black-box verification](screenshots/blackbox_verification.webp)

*Figure 8 — Preserved analog macro instances.*

The netlist retains one `avsddac dac` instance connected to RV_TO_DAC, OUT and VREFH, and one `avsdpll pll` instance connected to CLK, ENb_CP, ENb_VCO, REF and VCO_IN. This confirms that neither analog block was replaced by ordinary digital gates. The omitted DAC VREFL and additional supply pins require further connectivity verification before functional or physical sign-off.

## 9. Synthesis statistics

```bash
tail -60 logs/blackbox_synthesis.log
```

![Synthesis statistics](screenshots/synthesis_statistics.webp)

*Figure 9 — Final cell counts and synthesis completion.*

| Metric | Result |
|---|---:|
| Total reported cells | 5893 |
| SKY130 standard cells | 5883 |
| Scope metadata cells | 8 |
| DAC instances | 1 |
| PLL instances | 1 |
| Flip-flops | 1144 |
| Remaining processes | 0 |
| Remaining memories | 0 |
| Warnings | 3 |
| Peak memory | 59.73 MB |
| CPU user time | 4.38 s |

The three warnings concern memory arrays being converted into registers. Synthesis completed successfully. The eight scope-information cells are metadata, not physical standard cells.

## 10. Physical abstraction and library analysis

![PLL LEF details](screenshots/pll_lef_details.webp)

*Figure 10 — PLL LEF physical abstraction.*

The PLL LEF describes a BLOCK macro with dimensions 36.180 × 13.710 µm and origin (0, 0). The ground pin geometry includes layer and rectangle definitions. Such information enables physical placement and routing without exposing the entire internal layout.

```bash
grep -E 'MACRO |CLASS |ORIGIN |SIZE ' src/lef/avsddac.lef src/lef/avsdpll.lef
grep -nE 'timing[[:space:]]*\(|related_pin|cell_rise|cell_fall|function' src/lib/avsddac.lib src/lib/avsdpll.lib
```

![Liberty and LEF analysis](screenshots/lib_lef_analysis.webp)

*Figure 11 — Macro dimensions and timing-arc inspection.*

Both LEF macros are classified as BLOCK. The timing-arc search returned no matches. The analog Liberty files provide interface information, listed pin capacitances of 0.001 pF and input transition limits of 2.5 ns, but lack detailed timing arcs. They are suitable for the demonstrated black-box synthesis, not complete analog timing characterization.

| Macro | Width (µm) | Height (µm) | Origin (µm) |
|---|---:|---:|---|
| DAC | 1193.570 | 562.310 | (-136.770, -613.050) |
| PLL | 36.180 | 13.710 | (0, 0) |

## 11. Handwritten calculations

![Handwritten calculations](handwritten/handwritten_calculations.webp)

*Figure 12 — Macro footprint calculations and library comparison.*

The rectangular footprint is width × height. The following values are recalculated from the actual LEF dimensions and take precedence over any earlier handwritten arithmetic:

| Macro | Calculation | Area (µm²) |
|---|---|---:|
| DAC | 1193.570 × 562.310 | 671156.3467 |
| PLL | 36.180 × 13.710 | 496.0278 |
| Total | Sum of footprints | 671652.3745 |

This is the combined rectangular analog macro footprint, not the entire chip area.

## 12. Theoretical questions

![Handwritten answers](handwritten/handwritten_answers.webp)

*Figure 13 — Handwritten answers on synthesis, STA and placement and routing.*

### What do Liberty and LEF files provide?

| Feature | Liberty (.lib) | LEF (.lef) |
|---|---|---|
| Pin names and directions | Yes | Yes |
| Timing and power characterization | If characterized | No |
| Pin capacitance | If provided | No |
| Physical dimensions | May provide area | Yes |
| Pin geometry and routing layers | No | Yes |
| Routing obstructions | No | If defined |

Synthesis uses Liberty interfaces and standard-cell descriptions. STA uses available characterized timing arcs, capacitance and constraints. Placement and routing uses LEF geometry, dimensions and obstructions.

### What is lost without a Liberty file?

An empty Verilog black-box declaration can retain module ports, but pin capacitance, propagation delays, timing arcs, transition limits and power characterization are unavailable unless supplied separately. Timing-driven optimization and accurate timing or power analysis are consequently limited. A separate LEF can still describe the physical macro.

## 13. Predictions versus observations

| Experiment | Result |
|---|---|
| Baseline simulation | Successful |
| Direct DAC synthesis | Failed: TOK_REAL at line 14 |
| Direct PLL synthesis | Failed: TOK_REAL at line 8 |
| Liberty import | 430 cell types imported |
| Full SoC synthesis | Successful: 5893 reported cells |
| Analog macro preservation | Both instances retained |
| Detailed analog timing arcs | Not found |
| Post-synthesis gate-level simulation | Not performed |

## Conclusion

The behavioural simulation demonstrated PLL clock generation and DAC conversion. Direct analog synthesis failed at real-valued declarations. Liberty-based black-boxing enabled successful SKY130 synthesis while retaining both analog macros. LEF provides physical abstractions, while the supplied analog Liberty files lack detailed timing arcs. Gate-level functional equivalence and physical implementation remain unverified.

## References and attribution

- [Original VSDBabySoC project](https://github.com/manili/VSDBabySoC)
- [Yosys](https://github.com/YosysHQ/yosys)
- [GTKWave](https://gtkwave.github.io/gtkwave/)

Original source and libraries are attributed to their respective contributors. See the repository LICENSE for applicable terms. This report documents the Task 18 experiments and observations.
