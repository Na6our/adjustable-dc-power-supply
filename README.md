# Adjustable DC Power Supply (LM317)

A small bench supply built around the LM317: 15 V DC in, adjustable output, on a 40 × 40 mm board. Designed and verified in LTspice, PCB layout in KiCad.

**Status:** v1 simulation, thermal design and PCB layout done; a test version with locally available parts ([Build variant](#build-variant)) is ready to order and its parts are bought. **v2** adds an adjustable current limit built from BJTs, op-amps and Zener diodes ([Version 2](#version-2-adjustable-current-limit)). Parts are bought, and the LTspice simulation is complete (all three stages, load sweep, short circuit, temperature and ripple); next is the perfboard layout.

## Spec

| | |
|---|---|
| Input | 15 V DC wall adapter |
| Output | 1.25 V to 11.8 V |
| Max current | 1 A above 9.3 V out, derated below that (see Thermal) |
| Board | 40 × 40 mm |

## Repository

```
simulation/            LTspice files (.asc)
images/                plots and measurement logs
kicad/original/        original design: schematic, PCB, footprints, Gerbers
kicad/build_variant/   test build with locally available parts
```

## Circuit

The LM317 keeps 1.25 V between OUT and ADJ, so R1 carries a fixed 5.2 mA and the pot (RV1) sets the output:

```
Vout = 1.25 V × (1 + RV1/R1) + I_ADJ × RV1
```

| Part | Value | Why |
|---|---|---|
| R1 | 240 Ω | Sets 5.2 mA through the divider, which also covers the LM317's minimum load current |
| RV1 | 2 kΩ pot (Alps RK09K) | Sets the output. Limited to 2 kΩ because of dropout (see below) |
| C1 | 0.1 µF | Input decoupling |
| C2 | 10 µF, 105 °C | Output. 0.1 µF oscillated at 1 A in simulation |
| C3 | 10 µF, 105 °C | ADJ bypass, improves ripple rejection |
| D1, D2 | 1N4002 | Give the capacitors a safe discharge path if the input or output is shorted (1N4148 in simulation) |

![Schematic](images/schematic.png)

*Figure 1: KiCad schematic.*

In the simulations the pot is called R2. All measurements were taken with LTspice `.meas` statements (screenshots of the logs are collapsed at the bottom).

## Results

### Compared with a discrete regulator

Before the LM317 I simulated a Zener + emitter-follower regulator (4.7 V Zener, 2N2222, 240 Ω feed resistor) to see what a regulator without feedback does. Both were set to about 4 V out.

| | Zener + transistor | LM317 |
|---|---|---|
| Load regulation, 4 to 80 mA | 2.51 % | 0.0033 % |
| Line regulation, 12 to 18 V in | 5.88 mV/V | 0.079 mV/V |
| Drift, −20 to 85 °C | 152.9 mV | 0.40 mV |

The Zener circuit sags under load because V_BE rises with current and the base current is taken from the Zener. Nothing corrects it. The LM317 compares its output against an internal reference and is two to three orders of magnitude better on every test.

The simulated LM317 also beats its own datasheet (typically 0.1 % load and 0.01 %/V line regulation). The SPICE model leaves out self-heating, lead resistance and part-to-part spread, so a real board will be worse.

![Zener regulator load sweep](images/load_regulation.png)

*Figure 2: Zener regulator output for loads from 50 Ω to 1 kΩ. The output drops about 100 mV as the load increases.*

![Zener regulator line sweep](images/line_regulation.png)

*Figure 3: Zener regulator output for 12, 15 and 18 V input.*

![Zener regulator temperature sweep](images/temperature_drift.png)

*Figure 4: Zener regulator output at −20 °C and 25 °C. The 85 °C trace (4.066 V) is above the plotted window.*

### Output range

Sweeping R2 from 10 Ω to 2.2 kΩ gave 1.3 V to 12.9 V, matching the formula. The model ran about 0.5 % high: measuring it directly gave a reference of 1.2569 V and an ADJ current of 47.5 µA, and with those values the formula matches the simulation exactly. A real LM317's reference can be anywhere from 1.20 to 1.30 V, so the pot takes care of this.

![LM317 output range](images/lm317_output_range.png)

*Figure 5: LM317 output for R2 from 10 Ω to 2.2 kΩ (15 V in, 100 Ω load).*

### Load step

Load stepped from 10 mA to 1 A and back.

| C2 | Dip at 1 A step | Overshoot on release |
|---|---|---|
| 0.1 µF | oscillates continuously | |
| 1 µF | −256 mV | +177 mV |
| 10 µF | −148 mV | +108 mV |

The steady output changed by only 0.33 mV between 10 mA and 1 A. With 0.1 µF the regulator oscillated between 3.6 and 4.4 V for the whole time the load was on, which matches the datasheet's warning about small output capacitors. I went with 10 µF.

![Load step with 1 µF](images/lm317_load_step.png)

*Figure 6: Load step with C2 = 1 µF. Short dip when 1 A is applied at 10 ms, overshoot when it is released at 15 ms.*

![Load step with three output capacitors](images/lm317_cout_sweep.png)

*Figure 7: The same step with C2 = 0.1 µF (green, oscillating), 1 µF (blue) and 10 µF (red).*

### Ripple rejection

2 V p-p of 100 Hz ripple on the input.

| C3 | Output ripple | Rejection |
|---|---|---|
| none | 168.8 µV | 81.5 dB |
| 10 µF | 69.1 µV | 89.2 dB |

Without C3, ripple at ADJ is amplified by the divider gain (1 + R2/R1 = 3.2, or 10 dB). C3 removes that, so 10 dB is the most it can help at this output, and it gave 7.8 dB. The gain is higher at higher output voltages, so C3 matters more there.

![Ripple rejection](images/lm317_ripple.png)

*Figure 8: Output ripple without C3 (green) and with C3 = 10 µF (blue).*

### Dropout

Input ramped down from 18 V with the output set to 12.88 V.

| Load | Dropout |
|---|---|
| 0.1 A | 1.88 V |
| 0.5 A | 2.05 V |
| 1 A | 2.23 V |

At 1 A the top setting needs 15.01 V in, and a real LM317 needs up to about 2.5 V. A 15 V adapter can't hold 12.9 V, so R2 is capped at 2 kΩ, giving 11.8 V max. That needs about 14.3 V at 1 A with real-world dropout, which still works if the adapter is 5 % low.

![Dropout](images/lm317_dropout.png)

*Figure 9: Output (green) and input-output difference (blue) as the input ramps from 18 V down to 10 V, for 0.1, 0.5 and 1 A. Time runs left to right, so the input falls left to right.*

### Thermal

The LM317 dissipates (Vin − Vout) × I. Worst case is 13.75 W (1.25 V out at 1 A), which would need a heatsink much bigger than the board.

Heatsink: Assmann WSW V6560W (DigiKey AE10901-ND), 10 K/W, stands upright with a 30 × 12 mm footprint. TI gives RθJC = 0.1 °C/W for the tab. I designed with a more conservative 4 °C/W plus 1 °C/W for the thermal pad, which limits dissipation to 5.7 W at 40 °C ambient. With TI's figure the junction would sit around 103 °C at that limit, leaving margin below 125 °C.

| Output | Max current |
|---|---|
| 1.25 V | 0.41 A |
| 5 V | 0.57 A |
| 9 V | 0.94 A |
| 9.3 V and up | 1 A |

Above these limits the LM317's thermal shutdown kicks in.

The TO-220 tab is connected to OUT, so the heatsink sits at the output voltage. Its pins can't go to ground on the PCB, and it shouldn't touch anything grounded, like a metal case or a scope ground clip.

## PCB

Two-layer, 40 × 40 mm, all through-hole so it can be hand-soldered. Layout choices:

- The heatsink sits along the top edge with the LM317 standing against its flat face. Everything else is arranged around that pair.
- Input comes in on the right (J1), straight into C1 and the LM317's IN pin. Output leaves on the left (J2) on a direct track from the OUT pin.
- R1 sits right under the LM317 with its own track to the OUT pin, so load current doesn't flow through the feedback path. The datasheet asks for this.
- IN, OUT and GND use 1.0 mm tracks (about 0.3 mm would do for 1 A on 1 oz copper). ADJ uses 0.5 mm.
- The bottom layer is a solid GND pour, so ground needs no tracks.
- The heatsink's pins are on the OUT net, since the LM317's tab is connected to OUT. That keeps the ground pour clear of them.
- Two M3 mounting holes along the bottom edge.

The heatsink footprint (Assmann V6560W) isn't in KiCad's library, so I drew it from the datasheet drawing (ASS 0595 HS): pins 25.4 mm apart, Ø 2.7 mm holes, 30 × 12 mm outline.

Changes from the simulation: the protection diodes are 1N4002 instead of 1N4148, because on a real board they have to carry the capacitors' discharge current, and the datasheet suggests 1N4002-type parts. C2 and C3 should be 105 °C electrolytics, since they sit close to the regulator.

![3D render, top](images/pcb_3d_top.png)

*Figure 10: 3D render, top. The heatsink has no 3D model, so only its outline shows.*

![3D render, bottom](images/pcb_3d_bottom.png)

*Figure 11: 3D render, bottom, with the ground pour and board label.*

## Build variant

The heatsink and the pot above aren't available in Jordan, so for a test build I swapped them for parts I could buy locally and made a second version of the board.

| | Original design | Build variant |
|---|---|---|
| Heatsink | Assmann V6560W, 10 K/W, soldered to the PCB | TO-220 heatsink, 15 × 10 × 20 mm (Mikroelectron ME-13388), screwed to the LM317's tab only, no PCB pads |
| Pot | 2 kΩ, Alps RK09K panel-style | 1 kΩ 25-turn top-adjust trimmer (Baoter 3296W, ±10 %). Clockwise raises the output |
| Diodes | 1N4002 | 1N4007 (same DO-41 package, higher voltage rating) |
| Screw terminals | Phoenix MKDS 1,5/2-5,08 | KF301-2P (5.0 mm pitch, fits the 5.08 mm footprint) |
| R1 | 240 Ω | 150 Ω |
| Output range | 1.25 to 11.8 V | 1.25 to 9.6 V |
| Max dissipation | 5.7 W | about 2.8 W |
| Max current | 0.41 A at 1.25 V, 1 A from 9.3 V | 0.21 A at 1.25 V, 0.52 A at 9.6 V |

The cost is power handling. The clip-on heatsink has no published rating, and heatsinks that size are typically around 20 to 25 °C/W. Assuming 25 °C/W, the regulator can only get rid of about half as much heat, so the current it can deliver drops by about half at every output voltage, and 1 A is no longer reachable. Regulation itself is unaffected.

R1 had to change to suit the 1 kΩ pot. The ideal value, 120 Ω, wasn't available locally, so I used 150 Ω. That lowers the maximum output to about 9.6 V, but the whole pot range stays regulated: at 9.6 V out there is 5.4 V across the regulator, well above the ≈ 2.2 V dropout. A smaller R1 (75 or 100 Ω) would reach higher voltages, but the top of the pot's range would then go past what a 15 V input can regulate. The divider current is 8.3 mA, below the datasheet's worst-case 10 mA minimum load but well above the typical 3.5 mA, and higher than the original design's 5.2 mA.

The heatsink attaches only to the LM317, with an M3 screw and thermal paste, so the board just has an outline behind the regulator to keep that space clear. It is still at output voltage through the tab. I used paste rather than a silicone pad: the pad I found was 1.5 mm thick, which adds thermal resistance, and it wouldn't isolate the heatsink anyway because the screw goes through the tab.

Before ordering, I checked the footprints by printing the layout at 1:1 and pushing the real parts through the paper.

![Build variant layout](images/build_pcb_layout.png)

*Figure 12: Build variant layout. The top-adjust trimmer sits in the bottom-left corner, and the heatsink outline sits behind the LM317's tab.*

![Build variant 3D render](images/build_pcb_3d_top.png)

*Figure 13: Build variant, 3D render.*

## Version 2: adjustable current limit

My professor approved the project for the Electronics 1 final, but said it was light on the course's core topics: transistors and amplifiers. v2 keeps the LM317 exactly as in the build variant and adds a second control loop that limits the **current**. The supply now has two knobs, like a lab bench supply:

| Knob | Sets | Range |
|---|---|---|
| RV1 (1 kΩ trimmer, unchanged) | Output voltage | 1.25 – 9.6 V |
| RV2 (10 kΩ pot, new) | Current limit | 0 – 0.25 A |

Below the limit the LM317 regulates the voltage as before (constant-voltage, CV). If the load tries to draw more, the current is held at the limit and the output voltage drops instead (constant-current, CC). A short circuit just gets the limit current.

### How it works

| Block | Parts | What it does | Course topic |
|---|---|---|---|
| Input | GBP210 bridge, C4 4400 µF | Accepts either polarity (or AC) and smooths it | Diodes, full-wave rectification, ripple |
| Current sense | RS 0.5 Ω, U2A (LM358) | Turns load current into a voltage and amplifies it ×11 | Non-inverting amplifier |
| Setpoint | DZ1 5.1 V, RTOP 27 kΩ, RV2 | Stable reference for the current-limit knob | Zener regulation |
| Error amplifier | U2B (LM358), R10, R11, C7 | Compares measured current with the setpoint and drives DRV | Op-amp, feedback |
| Pass stage | Q2 2N2222, RE2 270 Ω, Q3 TIP42C | Q2 turns DRV into a current; Q3 is the "tap" in front of the LM317 | BJT biasing, R_E feedback, cutoff / active / saturation |
| CC indicator | DZ2 6.8 V, Q5 2N2222, LED | Lights the LED when the limit is active | BJT switch, Zener level shift |

The divider (RV1), C2 and C3 return to **OUT−**, the top of RS, instead of ground. The drop across RS then isn't added to the output, and load regulation stays the same as v1.

![v2 power path](images/v2_schematic_power.png)

*Figure 14: v2 power path. Bridge → C4 → Q3 → LM317 (unchanged) → output; the load current returns through RS to the star ground.*

![v2 control](images/v2_schematic_control.png)

*Figure 15: v2 control circuit. Zener reference and current-set pot, U2A sense amplifier, U2B error amplifier, Q2 driver and the Q5 CC indicator.*

### Parts (bought, 15.003 JOD)

Everything was bought from two shops in Jordan: Waslleh Electronics and Mikroelectron. Where the exact part wasn't available I used combinations that give the same value and rating:

| Needed | Bought |
|---|---|
| RS 0.47 Ω 1 W | 2 × 1 Ω 2 W in parallel = **0.5 Ω** |
| RE2 270 Ω 1 W | 4 × 270 Ω ¼ W, 2 × 2 series-parallel = 270 Ω, ≈ 0.11 W each |
| C4 3300 µF | 2 × 2200 µF 25 V in parallel = **4400 µF** |
| C2, C3 10 µF | 22 µF 25 V |
| Bridge | S-GBP210 (2 A, 1000 V) |
| Zeners | 1N4733A (5.1 V) and 1N4736A (6.8 V), 1 W |

The rest are the listed parts: LM317, TIP42C, 2 × 2N2222, LM358 with socket, 2 × 1N4007, 1N5819, the resistors, the B10K pot, the capacitors, a 5 mm red LED, 2 × screw terminals, 2 × TO-220 heatsinks (19 × 15 × 10 mm), 22 AWG solid wire and thermal paste. v2 goes on an 8 × 12 cm perfboard and v1 on a 4 × 6 cm one.

### Design calculations

**Bridge.** Two diodes always conduct, so with 15 V in, V_B = 15 − 2(0.775) = 13.45 V. The bridge also makes the input polarity-proof.

**Ripple** (if fed from a 12 VAC transformer instead): ΔV = I / (2fC) = 0.25 / (2 × 50 × 4400 µF) = 0.57 V p-p.

**Zener reference.** RZ = 1.5 kΩ from V_B:

| | |
|---|---|
| I_R(min) = (12.4 − 5.1) / 1.5 kΩ | 4.87 mA |
| Load (RTOP + RV2) = 5.1 / 37 kΩ | 0.14 mA, so I_Z ≈ 4.7 mA ≫ I_ZK = 1 mA |
| R_L(min) = V_Z / (I_R(min) − I_ZK) | 1.32 kΩ (actual load 37 kΩ) |
| P_Z(max) = 5.1 × (14.2 − 5.1) / 1.5 kΩ | 31 mW (part is rated 1 W) |

I chose 5.1 V because it's close to the voltage where a Zener's temperature coefficient changes sign, so the drift is small. The LTspice model still shows +1.3 mV/°C (see the temperature sweep).

**Current limit.** U2A has a gain of 1 + R9/R8 = 1 + 100k/10k = 11. U2B forces V_AMP = V_SET, so:

```
I_lim = V_SET / (11 × RS) − I_div
V_SET(max) = 5.1 V × 10k / (27k + 10k) = 1.38 V
I_lim(max) = 1.38 / (11 × 0.5) − 0.002 = 0.248 A
```

I_div is the LM317 divider current, which also flows through RS.

**Q2 (emitter-stabilised).** With DRV high (≈ 11.8 V), I_C2 ≈ (V_DRV − 0.72) / 270 Ω ≈ 40 mA, set by RE2 rather than by V_BE. If V_BE drifts by −2 mV/°C, I_C2 only changes by 2 mV / 270 Ω = 7.4 µA/°C (0.02 %/°C).

**Q3 regions.**
* **CV mode:** Q2 supplies far more base current than Q3 needs, so Q3 is **saturated** (forced β ≪ h_FE).
* **CC mode:** DRV drops, Q3 moves into the **active region** and drops the extra voltage.
* **DRV ≈ 0:** Q3 is **cut off**.

**Q3 heat.** The worst case is a dead short at the maximum limit: P = (13.45 − 1.9) × 0.25 ≈ 2.9 W. With an assumed 25 °C/W heatsink (unmeasured, as in v1), T_J = 25 + 2.9 × (1.92 + 0.5 + 25) ≈ 105 °C in a 25 °C lab. That's why RTOP is 27 kΩ: it caps the limit at 0.25 A.

### Simulation

I'm building the LTspice model in three stages so that each part works before the next one goes on. I'm using the LT317A as in v1, the built-in 1N4007 and 2N2222, the LT1013 in place of the LM358, and this TIP42C model:

```
.model TIP42C PNP(IS=1e-12 BF=90 VAF=100 IKF=1.2 ISE=1e-11 NE=2 BR=5 RB=2 RC=0.08 RE=0.05 CJE=190p CJC=90p TF=10n XTB=1.5 Vceo=100 Icrating=6)
```

#### Stage 1: power path, Q3 driven by hand

A voltage source (Vdrv) stands in for the op-amp, so I can set Q3's drive directly.

![LTspice power path](images/v2_ltspice_power.png)

*Figure 16: LTspice power path. In stage 1, a voltage source (Vdrv) drove the DRV net; in stage 2, DRV comes from U2B (Figure 18).*

**Operating point** (Vdrv = 11.8 V, R_L = 50 Ω):

| | Hand calc | LTspice |
|---|---|---|
| V_B | ≈ 13.3 V | 13.45 V |
| V_EC3 = V_B − V_LIN | ≈ 0.05 V | 0.034 V, **Q3 saturated** |
| Forced β₃ = I_C3 / I_B3 | ≪ 90 | 0.109 / 0.039 = 2.8 |
| V_E2, I_E2 | 10.8 V, 40 mA | 10.81 V, 40.05 mA |
| V_CE2 | ≈ 1.7 V | 1.86 V, **Q2 active** |
| V_OUT | 1.2569 × 4 + 47.5 µA × 450 = 5.049 V | 5.049 V |
| I(RS) = I_load + I_div | 0.101 + 0.0084 = 0.109 A | 0.1094 A |

About 40 mA of the supply current is Q3's base drive. That's the cost of keeping it fully saturated.

**Region sweep** (Vdrv 0 → 12 V, R_L = 10 Ω):

![Q3 region sweep](images/v2_stage1_region_sweep.png)

*Figure 17: Load current (top), V_EC of Q3 (middle) and I_C of Q2 (bottom) as Vdrv rises. Q3 is cut off below 0.8 V, active from 0.8 to 3.0 V, and saturated above 3.0 V.*

| | Hand calc | LTspice |
|---|---|---|
| Q3 starts conducting | ≈ 0.9 V | ≈ 0.8 V |
| Q3 saturates (β = 90) | 2.5 V | 3.0 V |
| Q3 saturates (β = 67) | 3.05 V | 3.0 V |
| Active-region slope β₃ / RE2 | 0.25 A/V | 0.23 A/V |
| I_C2 at 12 V = (12 − 0.72) / 270 | 41.8 mA | ≈ 40.5 mA |

With the datasheet-style β of 90, my first estimate was 2.5 V. The simulation said 3.0 V because a transistor's gain falls at high current (the model's `IKF`). At the 3.0 V corner, I_B3 = 8.4 − 0.75 = 7.7 mA for 0.513 A, so β ≈ 67. Redoing the calculation with that value matches. I_C2 rises in a straight line over the whole sweep, so Q2 stays active the whole time; only Q3 changes region.

#### Stage 2: closing the current loop

Vdrv is replaced by the Zener reference and the two op-amps.

![LTspice control circuit](images/v2_ltspice_control.png)

*Figure 18: LTspice control circuit added in stage 2. U2B's output drives DRV. RV3 is the current-set pot (wiper = 1 is the maximum limit), and D3 is the 5.1 V Zener.*

`.op` couldn't find a DC solution: in DC, C7 is an open circuit, so U2B has no feedback. I used a transient run with `startup` instead and averaged the last 20 ms with `.meas`.

**Current-limit mode** (R_L = 5 Ω, which would want 1 A):

| | Hand calc | LTspice |
|---|---|---|
| V_Z | 5.1 V | 5.092 V |
| V_SET = V_Z × 10/37 | 1.376 V | 1.376 V |
| V_AMP | = V_SET | 1.376 V (within 0.1 mV) |
| I_load = V_SET / 5.5 − V_OUT / 600 | 0.2481 A | 0.2483 A |
| V_OUT = I × 5 Ω | 1.242 V | 1.242 V |
| V_EC3 | ≈ 10 V | 10.08 V, **Q3 active** |
| V_DRV | ≈ 1.7 V | 1.72 V |

The op-amp pulled DRV down from ≈ 12 V to 1.72 V. That moved Q3 from saturation into the active region and held the current at 0.248 A. Q3 now dissipates 10.08 V × 0.25 A ≈ 2.5 W.

**Voltage mode** (R_L = 50 Ω, 0.1 A, below the limit):

| | Hand calc | LTspice |
|---|---|---|
| V_OUT | 5.049 V | 5.048 V |
| I_load | 0.101 A | 0.101 A |
| V_AMP = 11 × 0.5 × 0.109 A | 0.600 V | 0.600 V (< V_SET = 1.376 V) |
| V_DRV | high | 12.85 V |
| V_EC3 | ≈ 0.05 V | 0.034 V, **Q3 saturated** |

With the current below the limit, V_AMP < V_SET, so U2B's output goes to its positive rail and Q3 is fully on. The LM317 sets the voltage exactly as in stage 1. The LT1013 swings to about V_B − 0.6 V; a real LM358 only reaches about V_B − 1.5 V (≈ 11.9 V), which still drives Q2 to about 41 mA.

![CC start-up](images/v2_stage2_cc_startup.png)

*Figure 19: Load current after switch-on with a 5 Ω load.*

The current doesn't jump to the limit. It follows C6 charging. The time constant τ = (RTOP ∥ RV2) × C6 = (27k ∥ 10k) × 1 µF = 7.3 ms. After one τ the current should be 0.63 × 248 = 156 mA, and the plot shows that at about 7 ms. So C6 filters the setpoint and also gives the current limit a soft start.

#### Stage 3: CC indicator LED

![LTspice LED driver](images/v2_ltspice_led.png)

*Figure 20: LTspice CC indicator. DZ2 shifts the DRV level down, Q5 switches, and LED1 lights when Q5 is off.*

A 6.8 V Zener (DZ2) between DRV and Q5's base works as a level shifter. Q5 only switches on when DRV is above about V_Z2 + V_BE + R12 × (V_BE / R13) = 6.8 + 0.65 + 0.65 = 8.1 V. DRV is ≈ 12.8 V in voltage mode and ≈ 1.7 V in current-limit mode, so it is always well clear of that threshold.

| | Voltage mode (R_L = 50 Ω) | Current-limit mode (R_L = 5 Ω) |
|---|---|---|
| V_DRV | 12.80 V | 1.72 V |
| DZ2 | Conducts | Blocks |
| Q5 | **Saturated**: V_CE = 0.051 V | **Cut off** |
| LED current | 7 pA, **off** | 5.28 mA, **on** |
| Hand calc | I_B5 ≈ (12.8 − 6.8 − 0.65)/10k − 0.65/10k = 0.47 mA, against 6.1 mA / 150 = 0.04 mA needed | I_LED = (13.4 − 1.79) / 2.2k = 5.27 mA |

In voltage mode Q5 gets about 10× the base current it needs, which is the saturation proof. Adding the LED stage pulled V_DRV down by only 0.05 V, and every other value stayed the same as in stage 2.

#### Load sweep: CV → CC

R_L was stepped from 100 Ω down to 0.1 Ω (`.step param R list ...`), with a 100 ms transient at each step averaged over the last 20 ms.

![Load sweep](images/v2_load_sweep.png)

*Figure 21: LED current (top), load current (middle) and output voltage (bottom) against load resistance (log scale). Above about 21 Ω the supply holds 5.05 V (CV); below it, the current is held near 0.248 A (CC) and the LED switches on.*

The corner should be where the CV current reaches the limit:

```
R_corner = V_OUT / (I_RS − I_div) = 5.05 / (0.2502 − 0.0084) = 20.9 Ω
```

In the simulation it falls between the 20 Ω and 22 Ω steps. The CC current isn't perfectly flat: RS carries the load current *plus* the LM317 divider current I_div = V_OUT / (R1 + R2), and the loop holds that total constant. Near a short I_div ≈ 0 and I_load ≈ 0.250 A. At 20 Ω, V_OUT = 4.85 V, so I_div = 8.1 mA and I_load = 0.242 A. The limit therefore depends on V_OUT by up to about 3 %.

**Power in Q3:**

| R_L | Mode | P_Q3 |
|---|---|---|
| 100 – 22 Ω | CV | 1 – 15 mW (saturated) |
| 20 Ω | CC | 1.62 W |
| 10 Ω | CC | 2.22 W |
| 5 Ω | CC | 2.53 W |
| 0.1 Ω (short) | CC | **2.83 W** |

The worst case is a short, as predicted. The hand estimate was (13.45 − 1.9) × 0.25 ≈ 2.9 W. At 2.83 W with the assumed 25 °C/W heatsink, T_J = 25 + 2.83 × (1.92 + 0.5 + 25) ≈ 103 °C in a 25 °C lab, which is under the 150 °C rating. In CC mode, Q3 takes the heat that the LM317 would otherwise take; the LM317 only drops its ≈ 1.8 V dropout.

#### Short-circuit step

With a 50 Ω load (CV mode), a voltage-controlled switch (S1, model `SC`, R_on = 0.01 Ω) shorts OUT to ON from 40 ms to 70 ms.

![LTspice short-circuit switch](images/v2_ltspice_short_switch.png)

*Figure 22: The short-circuit switch. Vsc closes S1 from 40 ms to 70 ms.*

![Short-circuit step](images/v2_short_circuit.png)

*Figure 23: Current through R5 (top), output voltage (middle) and LED current (bottom). The output is shorted at 40 ms and released at 70 ms.*

| | Hand calc | LTspice |
|---|---|---|
| Peak current when shorted | LM317 internal limit, ≈ 2.2 A typical | 2.56 A, lasting < 1 ms |
| Time for the loop to take control | ≈ 1 ms | 0.76 ms |
| Current during the short = V_SET / (11 × 0.5) | 0.250 A | 0.2504 A |
| V_OUT after the short is removed | 5.049 V | 5.006 V after 40 ms, still rising |
| Overshoot | none (C3 soft start) | none: V_max = 5.024 V |

* **At the short:** for the first 0.76 ms the op-amp loop hasn't reacted yet, so the only limit is the LM317's internal one. That spike lasts far too briefly to heat anything; the TIP42C is rated for 6 A.
* **During the short:** the loop holds 0.250 A with V_OUT = 0, and the LED is on.
* **After the short:** the LED goes off straight away. V_OUT climbs back slowly because C3 (22 µF on ADJ) has to recharge, which acts as a soft start with no overshoot.
* **At power-on:** the LED lights briefly for the first ≈ 5 ms. C6 starts empty, so the current limit starts at 0 A and the supply is briefly in CC mode. On the real board the LED will blink once at switch-on.

#### Temperature sweep

In CC mode (R_L = 5 Ω), I stepped the temperature through −20, 0, 25, 50 and 85 °C (`.step temp list ...`).

![Temperature sweep](images/v2_temp_sweep.png)

*Figure 24: Current limit (top) and V_DRV (bottom) from −20 to 85 °C. The current axis only spans 245–252 mA, so the slope looks steeper than it is: the total change is 2.6 %. V_DRV falls by 0.67 V to compensate for the transistors' temperature drift.*

| T (°C) | I_load (mA) | V_Z (V) | I_load / V_Z | V_DRV (V) |
|---|---|---|---|---|
| −20 | 245.40 | 5.0317 | 0.048772 | 2.062 |
| 0 | 246.65 | 5.0572 | 0.048772 | 1.903 |
| 25 | 248.20 | 5.0891 | 0.048771 | 1.730 |
| 50 | 249.76 | 5.1210 | 0.048771 | 1.579 |
| 85 | 251.94 | 5.1657 | 0.048771 | 1.394 |

* **The current limit drifts +2.6 % over 105 °C (+0.025 %/°C).** That drift comes entirely from the Zener: I_load / V_Z stays the same to 5 significant figures, because I_lim = V_Z × 10/37 / 5.5. The model's Zener has a temperature coefficient of +1.28 mV/°C. Nothing in the transistors adds any drift.
* **V_DRV falls by 6.4 mV/°C** (0.67 V over the range). As the transistors warm up, Q2's V_BE drops by about 2 mV/°C and Q3's β rises, so Q3 needs less base current. The op-amp lowers DRV to exactly compensate. That's the feedback loop cancelling V_BE drift.
* **Compared with a V_BE-based limiter:** a classic "transistor across the sense resistor" current limit trips at V_BE ≈ 0.65 V, which drifts by −2 mV/°C (−0.3 %/°C). Over the same range that would be about −30 %, compared with +2.6 % here.

The real 1N4733A's coefficient may differ from the model's. I'll measure it in the lab (V_Z at room temperature and warmed).

#### Ripple (12 VAC input)

V1 was changed to a 12 V RMS, 50 Hz sine (16.97 V peak) with 0.4 Ω in series to stand in for a transformer winding. R_L = 25 Ω (≈ 0.2 A, CV mode).

![Ripple](images/v2_ripple.png)

*Figure 25: Bulk capacitor voltage V_B (top) with its 100 Hz sawtooth ripple, and the regulated output (bottom). The output ramps up over ≈ 40 ms (C3 soft start), then stays flat.*

| | Hand calc | LTspice |
|---|---|---|
| ΔV_r = I / (2fC), load current only (0.20 A) | 0.46 V p-p | 0.478 V p-p |
| V_B peak | 16.97 − 2 diode drops − I·R_winding ≈ 14.6 V | 14.58 V |
| V_B min | must stay > 5.05 + 0.1 + 2 + 0.1 ≈ 7.3 V | 14.11 V |
| Output ripple | — | 15.9 µV p-p |
| Ripple rejection | v1 measured 89.2 dB with C3 | 20 log(0.478 / 15.9 µ) = **89.6 dB** |

The ripple is a little higher than the load-only estimate because C4 also supplies the circuit's own standby current: Q3's base drive, the Zener, the op-amps and the LED stage, about 50 mA in total. Counting that (≈ 0.26 A) gives 0.59 V. That's an upper bound, since the formula assumes C4 discharges for the whole half-cycle. The simulated 0.478 V sits between the two estimates. V_B never falls anywhere near the LM317's dropout, so a 12 VAC transformer would also support the full 9.6 V output. The LM317 removes 89.6 dB of ripple, the same as in v1, so adding the current loop didn't affect ripple rejection.

## What I learned

**Circuit**

- Feedback is what makes a regulator good. The Zener circuit had no way to see its own output, so it drifted with load, input and temperature. The LM317 compares its output to a reference and corrects it, and was hundreds of times better on every test.
- Any error in the reference gets multiplied by the divider gain (1 + R2/R1). The model's reference was only 7 mV high, but that became 22 mV at the output.
- The same gain applies to ripple at the ADJ pin, which is why C3 helps and why it helps more at higher output voltages.
- A regulator can be unstable. With 0.1 µF on the output, the LM317 oscillated under load. The datasheet's capacitor recommendations are there for a reason.
- Dropout sets the real maximum output, not the resistor values. I lowered my spec after measuring it rather than trusting the 1.25 × (1 + R2/R1) formula all the way up.
- If the pot's wiper ever goes open circuit, ADJ loses its path to ground and the output rises towards the input. That's the classic LM317 failure mode.
- Protection diodes that never conduct in simulation still need to be sized for the fault current they'll carry on a real board.

**Simulation**

- Predict the result before running the simulation. That's how I spotted that the first LM317 run was wrong: a regulator can't produce a negative output. The cause was a missing ground.
- Reading values off a plot isn't precise enough for regulation tests. `.meas` statements give exact numbers, and they also showed that one of my earlier plot readings was wrong because a trace was off screen.
- SPICE models are idealised. The simulated LM317 beat its own datasheet, because the model leaves out self-heating, lead resistance and part-to-part spread.
- When one analysis type misbehaves, there's often another route. My `.dc` measurements never evaluated, so I ramped the input slowly in a transient run instead.

**Thermal**

- A linear regulator turns (Vin − Vout) × I into heat, so the worst case is the lowest output at full current, not the highest.
- Thermal resistances add up in series like resistors: Tj = Ta + P × (θJC + θCS + θSA). Pick the θJC for the surface the heat actually leaves through (the metal tab, not the plastic top).
- I kept a conservative thermal limit instead of using the datasheet's best-case number, because real mounting is never as good as a test fixture.
- The TO-220 tab is connected to OUT, so the heatsink is live at the output voltage.
- Electrolytic capacitor life roughly halves for every 10 °C hotter they run, so the ones near the regulator should be 105 °C parts.
- Power handling and efficiency are different things. A smaller heatsink lowers how much current the regulator can deliver, but its efficiency is still Vout / Vin.

**PCB layout**

- Place the biggest and most constrained parts first (here the heatsink and regulator), then arrange everything else around them.
- Decoupling capacitors only work properly when they're right next to the IC pins: C1 at the LM317's IN pin, C2 at its OUT pin.
- R1 gets its own track straight to the LM317's OUT pin, so the load current's voltage drop doesn't end up in the feedback path.
- Arrange connectors so current flows in one direction across the board: input on one edge, output on the other, with openings facing outwards.
- Get placement right before routing. Routing is easy once placement is good.
- Size tracks for the current they carry, and use a ground pour so ground needs no tracks.
- A clean ERC or DRC doesn't prove the circuit is what you meant. Two wires that look joined but aren't can still pass, so I highlighted each net to check it.
- Easy mistakes: drawing the board outline on a copper layer instead of Edge.Cuts, and forgetting PWR_FLAG symbols for nets powered from a connector.
- A footprint drawn from a datasheet needs its orientation checked carefully, for example which face of the heatsink the regulator bolts to.
- Silkscreen should be readable on the real board: polarity marks at the connectors, and no labels piled on top of each other.

**Sourcing**

- Design around parts you can actually buy. When parts change, keep the resistor ratio, recheck the thermal limits, and update the footprints.
- Check pot and resistor tolerances. A ±20 % pot can push the maximum output past dropout.
- Print the PCB at 1:1 and test-fit the real parts before ordering boards.

**Version 2**

- A current limit doesn't cut the current off; it holds it at the set value and lets the voltage drop. That's what makes a short circuit harmless.
- The same transistor can be a switch or an amplifier depending on how hard it's driven. Q3 is saturated in normal use and active when limiting current.
- An emitter resistor makes a transistor's current depend on a resistor instead of on V_BE, which drifts with temperature.
- h_FE isn't one number. The TIP42C's β fell from 90 to about 67 at 0.5 A, which moved the saturation point from 2.5 V to 3.0 V.
- Limiting at the LM317's input instead of pulling its ADJ pin down avoids the LM317's 1.25 V floor, so the limit still works into a short.
- A capacitor I added for filtering (C6) also gave the current limit a soft start, with τ = 7.3 ms.

**LTspice**

- On LTspice's PNP symbol the emitter (the lead with the arrow) is at the bottom. I first had Q3 upside down, which would have made it run with a gain of about 5.
- A bridge with two diodes reversed shorts the source: the simulation showed 162 A per diode.
- A part's name and its model value are separate fields. I had them swapped (name "TIP42C", model "Q3") and got "undefined model".
- LTspice already has a 1N4007 model, so defining my own caused a "multiple definitions" error.
- Wires that cross without a dot aren't connected. A dot appears whenever a wire *ends* on another, and one of these shorted VAMP to VSET until I redrew it.
- With an integrator in the loop, `.op` can fail to converge because capacitors are open in DC. A transient run with `startup` and `.meas` averages worked instead.

**Sourcing (v2)**

- When an exact value isn't sold, combine standard parts: two 1 Ω resistors in parallel for 0.5 Ω, a 2×2 array of ¼ W resistors for 1 W, two capacitors in parallel for 4400 µF. Then redo the calculations with the values you actually have.

## Next steps

- [ ] Re-run the output range simulation for the build variant (R1 = 150 Ω, 1 kΩ pot)
- [ ] Order the build variant boards (parts are bought), build and test against the simulation
- [ ] If built: measure the heatsink's real thermal resistance

**Version 2**

- [x] Design, hand calculations and parts (bought)
- [x] LTspice stage 1: power path, Q3 regions
- [x] LTspice stage 2: current loop, CC mode at 5 Ω
- [x] Stage 2: CV mode check (R_L = 50 Ω)
- [x] Stage 3: add the Q5 CC LED driver
- [x] Load sweep (CV → CC)
- [x] Short-circuit step
- [x] Temperature sweep
- [x] Ripple (12 VAC)
- [ ] Perfboard layout (8 × 12 cm for v2, 4 × 6 cm for v1)
- [ ] Build and compare lab measurements with hand calcs and simulation

<details>
<summary>Measurement logs</summary>

![LM317 load](images/lm317_load_meas.png)
![LM317 line](images/lm317_line_meas.png)
![LM317 temperature](images/lm317_temp_meas.png)
![LM317 reference and ADJ current](images/lm317_vref_iadj_meas.png)
![LM317 load step](images/lm317_load_step_meas.png)
![Output capacitor sweep](images/lm317_cout_sweep_meas.png)
![Ripple](images/lm317_ripple_meas.png)
![Dropout](images/lm317_dropout_meas.png)
![Zener load](images/zener_load_meas.png)
![Zener line](images/zener_line_meas.png)
![Zener temperature](images/zener_temp_meas.png)
![v2 stage 1 operating point](images/v2_stage1_op_meas.png)
![v2 stage 2 current-limit mode](images/v2_stage2_cc_meas.png)
![v2 stage 2 voltage mode](images/v2_stage2_cv_meas.png)
![v2 stage 3 voltage mode, LED off](images/v2_stage3_cv_meas.png)
![v2 stage 3 current-limit mode, LED on](images/v2_stage3_cc_meas.png)
![v2 load sweep, Q3 power](images/v2_load_sweep_pq3_meas.png)
![v2 short-circuit step](images/v2_short_circuit_meas.png)
![v2 temperature sweep](images/v2_temp_sweep_meas.png)
![v2 ripple](images/v2_ripple_meas.png)

</details>
