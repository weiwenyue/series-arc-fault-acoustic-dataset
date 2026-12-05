# Series Arc Fault Acoustic Dataset

DOI: 10.5281/zenodo.24859381

This is a **representative subset** of series arc‑fault acoustic dataset for low‑voltage AC systems, focusing on the wire cross‑section of **1.5 mm²**.

> 
> Full dataset covering all 50 working conditions can be obtained from the corresponding author upon reasonable request.

#### 1. Experimental conditions & sampling parameters

- AC power supply: 220 V, 50 Hz
- Conductor: BVVB‑type PVC‑insulated sheathed parallel wire (JB/T 8734.2‑2016), cross‑section: **1.5 mm²**
- Load types: resistive (R), inductive (L)
- Current levels: 1 A, 3 A, 5 A, 7 A, 9 A
- Microphone: Samson GT1 condenser microphone; Sound card: Topping E1x2 OTG
- Sampling rate: **48 kHz**
- Microphone‑to‑electrode distance: 5 cm
- Sample format: `.wav` audio clips, **each clip is 1‑second long**
- Number of samples: Each working condition contains ~300 one‑second segments.

#### 2. Folder structure

```
Series Arc Fault Acoustic Dataset/
├─ ARC/
│   └─ 1.5F/        # Arc fault samples under 1.5 mm² wire
└─ Nor/
    └─ 1.5F/        # Normal‑operation samples under 1.5 mm² wire
```

- `ARC/1.5F/`: Fault samples, including inductive‑load arc (ARC‑L) and resistive‑load arc (ARC‑R), covering 5 currents × 2 loads.
- `Nor/1.5F/`: Normal‑operation samples under the corresponding 5 currents × 2 loads.

#### 3. Naming rule & label definition

File naming convention:
`1.5F‑{Current}A‑{Load}‑{State}‑chunk{XXXX}.wav`

Example:
`1.5F‑1A‑L‑ARC‑chunk0001.wav`

表格

| Field | Explanation |
| --- | --- |
| `1.5F` | Conductor cross‑section: 1.5 mm² |
| `{Current}A` | Operating current: 1 / 3 / 5 / 7 / 9 A |
| `L` | Inductive load |
| `R` | Resistive load |
| `ARC` | Series arc‑fault state |
| `chunkXXXX` | Segment index for this working condition, range from chunk0001 to chunk0300 (~300 clips per condition) |

Label mapping:

- `Nor`: Normal operation (no arc fault)
- `ARC‑L`: Series arc fault under inductive load
- `ARC‑R`: Series arc fault under resistive load

#### 4. Additional notes

1. All audio segments are directly cropped from original experimental recordings, no extra pre‑processing or denoising is applied.
2. This subset only contains samples of **1.5 mm²** cross‑section for demonstration purpose.
3. Working‑condition information and category labels can be parsed directly from each filename.
4. Train / validation / test partition strategy is described in the original manuscript. Users need to implement the condition‑level dataset split according to the paper.
