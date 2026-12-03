# minor_paper-mimoantenna
# Compact Four-Port Wideband MIMO Antenna for Sub-6 GHz Applications

A compact four-port MIMO antenna designed and simulated in **ANSYS HFSS** for sub-6 GHz wideband applications. Each radiating element is a square patch with four diagonal corner slots, fed by a 50 Ω microstrip line. The four elements are placed near the board corners, rotated 90° from each other (pinwheel layout), over a **strip ground** made of four small rectangular strips instead of a full ground plane. The design is single-layer and needs **no vias and no extra decoupling structures**.

![Front view](images/fig1.png)

## Key Results

| Parameter | Value |
|---|---|
| Impedance bandwidth (\|S11\| < −10 dB) | 3.04 – 5.37 GHz (2.33 GHz) |
| Fractional bandwidth | ~55.4 % (centre frequency 4.205 GHz) |
| Port isolation | Better than ~17 dB over the whole band |
| ECC | < 0.012 over the band |
| DG | ≈ 10 dB |
| MEG difference between ports | < 0.5 dB |
| TARC | Below −10 dB across the band |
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

## Figures Explained

### Fig. 1 – Front view
![Fig 1](images/fig1.png)

Top face of the antenna showing the four slotted square patches, their microstrip feed lines and the pinwheel arrangement. The feed lines reach the patches from the bottom, left, top and right edges in turn. Labelled dimensions: a = b = 16 mm, c = e = 2 mm, d = 4.8 mm, f = 3.8 mm, g = 2 mm, m = n = 56 mm.

### Fig. 2 – Back view
![Fig 2](images/fig2.png)

Bottom face showing the strip ground: four rectangular copper strips (p = 20 mm, q = 4 mm), each under one feed line and rotated 90° like the front elements. The rest of the back side has no ground plane, which helps isolation.

### Fig. 3 – Lateral (side) view
![Fig 3](images/fig3.png)

Layer stack-up of the antenna: patches and feed lines on top, a 1.6 mm dielectric substrate in the middle and the ground strips at the bottom.

### Fig. 4 – Radiation boundary / simulation setup
![Fig 4](images/fig4.png)

HFSS model enclosed in an air box with a radiation boundary placed at least a quarter wavelength (at the lowest frequency) away from the antenna. Simulation used the driven-modal solution with a 1–7 GHz sweep and 50 Ω ports; for far-field results one port is excited while the other three are terminated in 50 Ω.

### Fig. 5 – Reflection coefficient (S11)
![Fig 5](images/fig5.png)

Simulated |S11| versus frequency. The curve stays below −10 dB from **3.04 GHz to 5.37 GHz** (marked on the plot), giving 2.33 GHz bandwidth (~55.4 % fractional). It is about −11 dB between roughly 3.4 and 3.9 GHz and reaches a minimum of about −15.5 dB near 4.9 GHz. The smooth curve with no isolated sharp dips shows that the slot resonances have merged into one broad band. Because the four elements are identical and only rotated, the other ports behave similarly.

### Fig. 6 – S-parameters (S11, S12, S13, S14)
![Fig 6](images/fig6.png)

Simulated reflection and transmission coefficients between port 1 and the other ports. All transmission curves stay below about −17 dB across the operating band, so isolation between any two ports is better than 17 dB.

### Fig. 7 – Mutual coupling
![Fig 7](images/fig7.png)

Mutual coupling of the proposed antenna. Isolation is best in the lower part of the band (about −28 to −30 dB) and decreases gradually with frequency, with the weakest value of about −17 dB near 5.3 GHz at the upper band edge. Diagonally opposite elements couple slightly more than adjacent ones, which is consistent with the orthogonal feeding of neighbouring pairs.

### Fig. 8 – Envelope Correlation Coefficient (ECC)
![Fig 8](images/fig8.png)

ECC versus frequency. It stays **below 0.012** over the whole 3.04 – 5.37 GHz band, far below the usual acceptable limit of 0.5. It is lowest where isolation is best and rises slightly towards the upper band edge. The 90° rotation gives each port a different current direction and pattern orientation.

### Fig. 9 – Diversity Gain (DG)
![Fig 9](images/fig9.png)

DG versus frequency, calculated from ECC. It is approximately **10 dB** (the ideal value) across the band of interest.

### Fig. 10 – Mean Effective Gain (MEG)
![Fig 10](images/fig10.png)

MEG versus frequency for the four ports. The difference between any two ports is **below 0.5 dB** (the requirement is < 3 dB), so no port dominates. This balance follows from the four elements being identical and only rotated.

### Fig. 11 – Total Active Reflection Coefficient (TARC)
![Fig 11](images/fig11.png)

TARC versus frequency when all ports operate together, including coupling effects. It remains **below −10 dB** over the band, so matching holds with all four ports active.

## Repository Structure

```
.
├── README.md
├── images/
│   ├── fig1.png  ...  fig11.png     # Figures from the paper
├── paper/
│   └── final_paper.docx             # Full paper
└── hfss/                            # (add) HFSS project / simulation files
```

## How to Reproduce the Simulation

1. Open ANSYS HFSS and create the model using the dimensions in the table above (single-layer, 1.6 mm substrate, copper on both sides).
2. Draw the four slotted patches (a × b) with microstrip feed lines (c × g) and rotate each by 90° around the board.
3. Add the four p × q ground strips on the back face under the feed lines.
4. Enclose the model in an air box with a radiation boundary at least λ/4 from the antenna at 3.04 GHz.
5. Assign four 50 Ω ports and use the driven-modal solution with a 1 – 7 GHz sweep.
6. Plot S11, S12, S13 and S14, then compute ECC, DG, MEG and TARC from the S-parameters.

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
