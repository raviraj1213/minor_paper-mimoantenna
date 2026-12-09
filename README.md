# minor_paper-mimoantenna

# Compact Four-Port Wideband MIMO Antenna for Sub-6 GHz Applications

A compact four-port MIMO antenna designed and simulated in **ANSYS HFSS** for sub-6 GHz wideband applications. Each radiating element is a square patch with four diagonal corner slots, fed by a 50 Ω microstrip line. The four elements are placed near the board corners, rotated 90° from each other (pinwheel layout), over a **strip ground** made of four small rectangular strips instead of a full ground plane. The design is single-layer and needs **no vias and no extra decoupling structures**.

## Design

![Design – 3D HFSS model of the proposed four-port MIMO antenna](images/design.png)

3-D model of the proposed four-port MIMO antenna as built in ANSYS HFSS: the four slot-cut square patches and their microstrip feeds sit on the top face, the four ground strips are visible on the back face, and the whole structure is enclosed by the air box (`Box2`) that carries the radiation boundary used for the simulations. The X, Y and Z axes and the 100 mm scale bar confirm the compact 56 × 56 mm board.

![Front view of the proposed MIMO antenna](images/fig1.png)

## Key Results

| Parameter | Value |
|---|---|
| Impedance bandwidth (\|S11\| < −10 dB) | 3.04 – 5.37 GHz (2.33 GHz) |
| Fractional bandwidth | ~55.4 % (centre frequency 4.205 GHz) |
| Port isolation | Better than ~17 dB over the whole band |
| ECC | < 0.012 over the band |
| DG | ≈ 10 dB |
| MEG difference between ports | < 0.5 dB |
| TARC | Below −10 dB across the band (see Fig. 11 note) |
| Substrate thickness | 1.6 mm, copper on both sides |
| Board size | m × n (m = n = 56 mm) |

**Covered services:** 5G NR n77, n78, n79, the lower 5 GHz WLAN band and the C-band satellite downlink.

## Design Highlights

- **Slotted radiator:** four diagonal corner slots lengthen the current path, lower the resonant frequency and create several closely spaced resonances that merge into one wide band.
- **Pinwheel placement:** adjacent elements are rotated by 90° and fed from perpendicular directions, so their dominant currents are orthogonal and coupling is low.
- **Strip ground:** the back face has only four p × q strips under the feed lines, removing a large metal sheet that would carry current between elements.
- **Simple fabrication:** ordinary etching on a single-layer board, with direct microstrip feeding (no probes or vias).

## Dimensions

| Symbol | Meaning | Value |
|---|---|---|
| a = b | Patch size | 16 mm |
| c | Feed line width (≈ 50 Ω) | 2 mm |
| e | Slot width | 2 mm |
| d | Slot length | 4.8 mm |
| f | Corner cut length | 3.8 mm |
| g | Feed line length | 2 mm |
| m = n | Board size | 56 mm |
| p | Ground strip length | 20 mm |
| q | Ground strip width | 4 mm |
| h | Copper layer thickness | — |
| d (substrate) | Dielectric thickness | 1.6 mm |

---

# Figures Explained

All figures below are extracted directly from the paper (`paper/final_paper.docx`) and were produced in ANSYS HFSS.

---

### Fig. 1 – Front view of the proposed MIMO antenna

![Fig 1 - Front view](images/fig1.png)

**What it shows:** The top (radiator) face of the antenna. The pink area is the dielectric substrate, the yellow areas are the copper: four square patches, one near each corner, each with its own microstrip feed line.

**How to read it:**

- **The four slotted patches:** each 16 × 16 mm (a = b) square patch has four diagonal slots cut at its corners, which turns the square into the cross-like outline you see. Each slot is 4.8 mm long (d) and 2 mm wide (e), and the remaining corner cuts at the patch edges are 3.8 mm (f).
- **The pinwheel arrangement:** the four elements are identical but rotated 90° from one another, so the feed lines enter the patches from the bottom, left, top and right edges in turn. This is what makes the neighbouring currents orthogonal and keeps coupling low without any decoupling structure.
- **The feeds:** each patch is driven by a 2 mm wide (c), 2 mm long (g) microstrip line that reaches the board edge, sized for ≈ 50 Ω.
- **Overall size:** the board is m × n = 56 × 56 mm.

**Why it matters:** this single picture contains the whole idea of the paper — the slots that create the wideband response, the pinwheel rotation that creates isolation, and the direct microstrip feeds that keep the structure simple and planar.

---

### Fig. 2 – Back view of the proposed MIMO antenna

![Fig 2 - Back view](images/fig2.png)

**What it shows:** The bottom face of the board. The purple rectangles are the four ground strips; there is **no full ground plane**.

**How to read it:**

- Four copper strips, each p = 20 mm long and q = 4 mm wide, sit along the four board edges — one directly underneath each feed line on the front face.
- The strips follow the same 90° rotational symmetry as the patches: a horizontal strip at the top-right, a vertical strip on the left, a horizontal strip at the bottom-left and a vertical strip on the right.
- Everything else on the back face is bare substrate (pink).
- The board is again marked m × n.

**Why it matters:** a continuous ground sheet is the usual path for surface currents to travel from one element to another. By restricting the ground to four short strips, that current path is broken, which is the second reason (after the pinwheel rotation) the antenna isolates its ports well — and it keeps the design single-layer, via-free and cheap to etch.

---

### Fig. 3 – Lateral (side) view of the proposed MIMO antenna

![Fig 3 - Lateral view](images/fig3.png)

**What it shows:** A 3-D side view of the layer stack-up.

**How to read it:**

- **Upper layer (cu):** the top copper — the four slotted patches and their feed lines.
- **Substrate (FR4), thickness d:** the dielectric core, 1.6 mm thick. FR4 is the standard low-cost PCB material, so the antenna can be made on an ordinary board.
- **Ground (cu), thickness h:** the bottom copper, which on this design is patterned into the four strips of Fig. 2 rather than being a solid sheet.

**Why it matters:** it confirms the antenna is a simple three-layer, single-substrate structure — no vias, no shorting pins, no additional layers or defected-ground etching. Ordinary PCB fabrication is enough.

---

### Fig. 4 – Radiation boundary of the proposed 4-port MIMO antenna

![Fig 4 - Radiation boundary](images/fig4.png)

**What it shows:** The HFSS simulation setup: the antenna enclosed in an air box whose faces carry a **radiation boundary** (labelled `Rad1`, drawn with the checkerboard pattern).

**How to read it:**

- The inner rectangle is the antenna itself; the surrounding patterned region is the air box that absorbs outgoing waves and mimics free space.
- The air box was placed at least **λ/4 away from the antenna at the lowest operating frequency (3.04 GHz)**, so the boundary does not artificially load the radiating structure.
- Simulation settings: driven-modal solution, 1 – 7 GHz frequency sweep, each feed excited through a 50 Ω port. For the far-field results one port is excited at a time while the other three are terminated in 50 Ω.

**Why it matters:** the accuracy of every result that follows (S-parameters, gain, ECC, DG, MEG, TARC) depends on this boundary being far enough away. It documents how the simulated numbers were obtained so the study can be reproduced.

---

### Fig. 5 – Simulated S11 of the proposed MIMO antenna

![Fig 5 - Reflection coefficient S11](images/fig5.png)

**What it shows:** The reflection coefficient dB(S(1,1)) of port 1 from 1 to 7 GHz, with the −10 dB criterion drawn as a dashed line.

**How to read it:**

- The curve crosses the −10 dB line at **3.04 GHz** and **5.37 GHz** (the two yellow markers), so the impedance bandwidth is **2.33 GHz**, i.e. ~55.4 % fractional bandwidth centred at 4.205 GHz.
- Inside the band it sits at about **−11 dB from roughly 3.4 to 3.9 GHz**, then deepens smoothly to its minimum of about **−15.5 dB near 4.9 GHz**, and climbs back above −10 dB past 5.37 GHz.
- Outside the band it is well above −10 dB (near 0 dB at 1 GHz and about −3.5 dB at 6.8 GHz), so the antenna is mismatched there and does not radiate.
- The curve is **smooth, with no sharp isolated dips** — evidence that the resonances created by the four corner slots are close together and have merged into one continuous wide band instead of several narrow ones.

**Why it matters:** this is the primary result. It shows the antenna covers 5G NR n77/n78/n79, the lower 5 GHz WLAN band and C-band satellite downlink with a single radiator. Since all four elements are identical and merely rotated, the other three ports behave the same way.

---

### Fig. 6 – Simulated S-parameters: S11, S21, S31, S41

![Fig 6 - S-parameters](images/fig6.png)

**What it shows:** Port 1's reflection and all three of its transmission (coupling) coefficients on one plot: `dB(S(1,1))` red, `dB(S(2,1))` green, `dB(S(3,1))` blue, `dB(S(4,1))` orange.

**How to read it:**

- The **red curve (S11)** is the same reflection curve as Fig. 5 — about −11 dB in the lower band and near −15.5 dB at 4.9 GHz.
- The **three transmission curves** are the power leaking from port 1 into ports 2, 3 and 4. They start very low (≈ −48 dB at 1 GHz), rise to about −27 dB near 3 GHz and reach roughly **−20 to −22 dB across the middle of the band**, then fall again with deep notches (down to −45…−62 dB) between 6 and 6.7 GHz.
- Within the operating band of interest (3.04 – 5.37 GHz) all three transmission curves stay at or below about **−17 to −20 dB**, which is the isolation figure quoted in the paper.
- The three coupling curves nearly overlap, which reflects the symmetry of the layout: port 1 is coupled almost equally to its three neighbours.

**Why it matters:** it shows matching (S11) and isolation (S21/S31/S41) in one view, confirming that the ports are well matched *and* weakly coupled over the same band — the two conditions a MIMO antenna must satisfy simultaneously.

---

### Fig. 7 – Simulated mutual coupling of the proposed MIMO antenna

![Fig 7 - Mutual coupling](images/fig7.png)

**What it shows:** The mutual coupling of **all port pairs** — the forward terms (S21, S31, S41) and the reverse/reciprocal terms (S12, S32, S42, S13, S23, S43 …), as listed in the curve legend.

**How to read it:**

- Every curve follows the same general shape: about **−37 dB at 2 GHz**, rising through **−28 to −30 dB in the lower part of the band**, flattening around **−21 to −20 dB between 4 and 5 GHz**, and peaking near **−16 dB around 5.4 – 5.5 GHz** — just above the upper band edge — before dropping sharply into deep notches (−45 to −62 dB) near 6 – 6.8 GHz.
- Over the operating band 3.04 – 5.37 GHz the coupling therefore stays **below about −17 dB**, i.e. isolation is better than 17 dB everywhere.
- The forward and reverse curves coincide exactly (e.g. S21 = S12), and pairs in equivalent positions overlap — both direct consequences of reciprocity and the 90° rotational symmetry of the layout.

**Why it matters:** this is the proof that the isolation comes from the geometry itself. Neighbours are fed from perpendicular directions so their dominant currents are orthogonal, the elements sit in the board corners away from each other, and the strip ground leaves no large metal sheet to carry current across the board — all without a single decoupling structure.

---

### Fig. 8 – Simulated Envelope Correlation Coefficient (ECC) vs frequency

![Fig 8 - ECC](images/fig8.png)

**What it shows:** ECC between ports 1 and 2 (`ECC12`) from 1 to 7 GHz. Note the vertical scale: **0 to 0.012**, i.e. two orders of magnitude smaller than the usual 0.5 limit.

**How to read it:**

- The curve stays **below 0.0112 across the whole band** — well under the paper's own target of 0.012 and enormously below the commonly accepted ECC < 0.5 limit.
- It is near zero (~0.0003) around 3.3 GHz and ~0.0002 near 4.6 GHz, with small humps of about 0.004 at 1.8 GHz and 0.0008 at 4.1 GHz.
- The single sharp peak of ≈ 0.0111 occurs at **5.5 GHz**, just past the upper band edge, exactly where Fig. 7 shows the weakest isolation. That is the expected physical link: higher coupling → slightly higher correlation.
- Outside the band the value is irrelevant, since the antenna is not matched there.

**Why it matters:** ECC measures how similar the signals received by two ports are. Values near 0 mean the ports see independent signals, so the diversity advantage of MIMO is preserved. This plot shows the pinwheel rotation gives each port a different current direction and pattern orientation, keeping correlation essentially zero across the entire operating band.

---

### Fig. 9 – Simulated Diversity Gain (DG) vs frequency

![Fig 9 - Diversity gain](images/fig9.png)

**What it shows:** Diversity gain between ports 1 and 2 (`DG12`), computed from the ECC of Fig. 8. The vertical axis is **extremely zoomed: 9.9994 to 10.0000 dB**.

**How to read it:**

- The curve sits essentially on **10 dB — the ideal, maximum value** — over the whole band.
- The only visible deviation is a tiny dip to about **9.9994 dB near 5.5 GHz**, which is exactly the ECC peak of Fig. 8 (DG = 10 − 10·log₁₀[e⁻² + 1 − √(…)] style relation, so a rise in ECC produces a fall in DG).
- Even the worst point deviates from ideal by less than 0.001 dB — in practice, perfect.

**Why it matters:** DG quantifies how much the diversity combination improves the signal-to-noise ratio compared with a single antenna. A flat 10 dB line means the four-port array delivers the full theoretical diversity benefit at every frequency in the band.

---

### Fig. 10 – Simulated Mean Effective Gain (MEG) vs frequency

![Fig 10 - MEG](images/fig10.png)

**What it shows:** The mean effective gain of port 1 (`MEG1`) from 1 to 7 GHz, on a linear scale of 0 to 0.5.

**How to read it:**

- The curve rises from about 0.045 at 1 GHz to a **plateau of ≈ 0.46 – 0.47 across roughly 3.2 – 5.2 GHz**, i.e. the operating band.
- In dB that plateau is 10·log₁₀(0.47) ≈ **−3.3 dB**, very close to the ideal −3 dB (0.5) for an antenna in the reference environment.
- Above the band it falls away to about 0.31 at 5.9 GHz and ~0.27 near 6.8 GHz, where the antenna is no longer matched.
- The paper reports that the four ports agree with each other to **better than 0.5 dB**, far inside the 3 dB balance requirement, because the four elements are identical and only rotated.

**Why it matters:** MEG is the average power a port actually captures in the intended propagation environment. If one port's MEG were more than 3 dB away from the others, that port would dominate the link and the MIMO advantage would be lost. The flat, balanced response here shows all four ports contribute equally.

---

### Fig. 11 – Simulated Total Active Reflection Coefficient (TARC) vs frequency

![Fig 11 - TARC](images/fig11.png)

**What it shows:** TARC — the total reflected power relative to the total applied power when **all four ports are excited simultaneously**, so it includes the coupling effects that single-port S11 cannot. The vertical axis is a **linear scale from 0 to 0.5**.

**How to read it:**

- TARC falls from about 0.475 at 1 GHz to a **minimum of ≈ 0.017 near 4.0 GHz**, then rises to a local maximum of about 0.36 near 5.6 GHz and levels off around 0.33 – 0.35 towards 7 GHz.
- The −10 dB criterion corresponds to a linear TARC of **0.10**. On this plot the curve is below 0.10 over roughly **3.3 – 4.5 GHz**, with the best matching around the centre of the band.
- A TARC close to zero at 4 GHz means that with all four ports driven together, almost no power is reflected — the array radiates efficiently even in the multi-port operating mode.

**Why it matters:** S11 only describes one port at a time. TARC is the honest figure of merit for a MIMO antenna in real use, because simultaneous excitation combines reflection and coupling. The deep minimum confirms the design holds up when all four elements operate together.

> **Note on Fig. 11:** the paper text states TARC stays below −10 dB across the band, while the plotted linear curve crosses the 0.10 (= −10 dB) level at about 3.3 and 4.5 GHz. When reading this figure, keep in mind the axis is linear (0 – 0.5), not dB.

---

## Diversity Metrics Summary

| Metric | Fig. | Target | Simulated | Status |
|---|---|---|---|---|
| Reflection coefficient | 5, 6 | \|S11\| < −10 dB | 3.04 – 5.37 GHz | ✅ 55.4 % BW |
| Isolation | 6, 7 | > 17 dB | ≥ ~17 dB (best −30 dB) | ✅ no decoupling structure |
| ECC | 8 | < 0.5 (goal < 0.1) | < 0.0112 | ✅ |
| DG | 9 | ≈ 10 dB | 9.9994 – 10 dB | ✅ |
| MEG balance | 10 | < 3 dB between ports | < 0.5 dB | ✅ |
| TARC | 11 | < −10 dB (linear 0.10) | minimum 0.017 at 4 GHz | ⚠️ see note above |

## Repository Structure

```
.
├── README.md
├── images/
│   ├── design.png   # 3-D HFSS model of the antenna
│   ├── fig1.png    # Front view (geometry + dimensions)
│   ├── fig2.png    # Back view (strip ground)
│   ├── fig3.png    # Lateral view (layer stack-up)
│   ├── fig4.png    # HFSS radiation boundary
│   ├── fig5.png    # S11 / impedance bandwidth
│   ├── fig6.png    # S11, S21, S31, S41
│   ├── fig7.png    # Mutual coupling, all port pairs
│   ├── fig8.png    # ECC
│   ├── fig9.png    # Diversity gain
│   ├── fig10.png   # MEG
│   └── fig11.png   # TARC
├── paper/
│   └── final_paper.docx   # Full paper
└── hfss/
    └── design.zip        # ANSYS HFSS project archive (mimo.aedt + results)
```

## HFSS Project Files

The full ANSYS HFSS simulation project is included in [`hfss/design.zip`](hfss/design.zip) (≈ 7.7 MB). It is an ANSYS Electronics Desktop archive containing:

- `mimo.aedt` — the Electronics Desktop project file
- `HFSSDesign1` — the HFSS design (geometry, ports, boundary and solution setup)
- `HFSSDesign1.asol` and `HFSSDesign1.results/` — the solved results, adaptive passes, meshes and field data used to produce Figs. 5 – 11

**To open it:**

1. Download and unzip `hfss/design.zip`.
2. In ANSYS Electronics Desktop (AEDT) 2024 R1 or newer, use **File → Open** and select `mimo.aedt` (or drag the `.aedt` file into AEDT).
   - Alternatively, rename `design.zip` back to `project_7_v1.aedtz` and double-click it — AEDT will unpack the project and results automatically.
3. Open the `HFSSDesign1` design; the model already contains the four slotted patches, the strip ground, the 50 Ω ports and the radiation boundary shown in Fig. 4.
4. Use **Results** to view the S-parameter and diversity plots corresponding to Figs. 5 – 11, or right-click the setup to re-run the analysis.

## How to Reproduce the Simulation

1. Open ANSYS HFSS and create the model using the dimensions in the table above (single-layer, 1.6 mm substrate, copper on both sides).
2. Draw the four slotted patches (a × b) with microstrip feed lines (c × g) and rotate each by 90° around the board.
3. Add the four p × q ground strips on the back face under the feed lines.
4. Enclose the model in an air box with a radiation boundary at least λ/4 from the antenna at 3.04 GHz.
5. Assign four 50 Ω ports and use the driven-modal solution with a 1 – 7 GHz sweep.
6. Plot S11, S21, S31 and S41 (Figs. 5 – 7), then compute ECC, DG, MEG and TARC from the S-parameters (Figs. 8 – 11).

## Applications

Compact sub-6 GHz MIMO systems such as 5G NR devices (n77/n78/n79), routers and customer premises equipment, lower 5 GHz WLAN and C-band satellite downlink receivers.

## Future Work

- Improve the matching margin in the middle of the band.
- Improve isolation near the upper band edge.
- Verify the design with a fabricated prototype.

## Citation

If you use this work, please cite:

```
<raviraj kumar>, "Compact Four-Port Wideband MIMO Antenna for Sub-6 GHz Applications," <Journal / Conference>, <Year>.
```

## License

Add your preferred license (e.g. MIT) here.
