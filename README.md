# Adjustable DC Power Supply (LM317)

A small bench supply built around the LM317: 15 V DC in, adjustable output, on a 40 × 40 mm board. Designed and verified in LTspice, PCB layout in KiCad.

**Status:** simulation, thermal design and PCB layout done. A test version with locally available parts ([Build variant](#build-variant)) is ready to order; parts are bought.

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

## Next steps

- [ ] Re-run the output range simulation for the build variant (R1 = 150 Ω, 1 kΩ pot)
- [ ] Order the build variant boards (parts are bought), build and test against the simulation
- [ ] If built: measure the heatsink's real thermal resistance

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

</details>
