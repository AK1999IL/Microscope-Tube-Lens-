# Microscope Tube Lens — Optomechanical Design

Optomechanical engineering project for **Technion Course 035051 (*Optomechanical Design*)**, designing, tolerancing, and mechanically packaging an infinity-corrected microscope tube lens for dual viewing paths (flat-field camera and curved-field visual eyepiece).

> 📄 **Full Technical Report:** [`Tube Lens Project 2026.pdf`](./Tube%20Lens%20Project%202026.pdf)

---

## System Specifications & Optical Architecture

* **Configuration:** 5-element refractive system (3 singlets + 1 cemented doublet) with spherical surfaces only
* **Effective Focal Length (EFL) & Stop:** 180 mm EFL; 18 mm aperture stop (F/10, 0.05 NA) located 150 mm ahead of the first lens vertex, evaluated across 6 mm (F/30), 9 mm (F/20), and 18 mm (F/10) stops
* **Fields of View (with refocus between paths):**
  * **18 mm flat FOV** (camera path, ±2.86°)
  * **26 mm curved FOV** (visual/eyepiece path, ±4.13°)
* **Spectral Band:** 420–700 nm (chromatic focal shift range: 41.67 µm vs. 210.17 µm diffraction-limited depth of focus)
* **Envelope & Distortion:** < 60 mm vertex-to-vertex length, ≥ 60 mm BFL, 0% vignetting, and < 2% distortion (0.16% max flat / 0.34% max curved)

### Glass Selection (Ohara S-Series)

All glasses satisfy the budget (< 10× S-BSL7) and melt frequency (medium or higher) constraints:

| Element | Glass Type | Melt Frequency | Relative Price (vs. S-BSL7) |
| :--- | :--- | :--- | :---: |
| Lens 1 (Singlet) | **S-BAL3** | High | 2.0 |
| Lens 2 (Singlet) | **S-NPH1W** | Highest | 8.5 |
| Lens 3 (Singlet) | **S-LAH66** | Highest | 6.0 |
| Lens 4 (Doublet) | **S-FPM4** | High | 8.0 |
| Lens 5 (Doublet) | **S-NBM51** | Highest | 4.5 |

---

## Nominal & Tolerance Analysis Results

Using the image plane as an axial focus compensator and element-specific tolerances (5 fringes power, 1–2 fringes irregularity, ±0.025–0.050 mm thickness/airspace, ±0.025–0.045 mm decenter, 2–5 arcmin element tilt), the system meets all image-quality requirements across every aperture diameter:

| Criterion / Metric | Requirement (18 mm) | 18 mm Stop (F/10) | 9 mm Stop (F/20) | 6 mm Stop (F/30) |
| :--- | :---: | :---: | :---: | :---: |
| **Nominal RMS WFE** | Diffraction-limited | **0.0402 waves** | — | — |
| **RSS Tolerancing (18 mm Flat FOV)** | **< 0.0700 waves** | **0.0699 waves** | **0.0296 waves** | **0.0194 waves** |
| **Monte Carlo 90th Percentile (26 mm Curved FOV, 200 trials)** | **< 0.1000 waves** | **0.0947 waves** | **0.0419 waves** | **0.0285 waves** |

---

## Optomechanical Packaging & Drawings

* **Drop-In Barrel Assembly:** Single cylindrical housing with an internal front shoulder, precision tangent ring spacers maintaining axial airspaces independently, and a rear threaded retaining ring.
* **Manufacturing Drawings:** Full optical fabrication drawings for the cemented doublet (`S-FPM4` / `S-NBM51`, Ø53 mm, 40–20 scratch-dig) and singlet elements (`S-BAL3`, Ø53 mm, 40–20 scratch-dig).

*(Tip: Export Figures 1, 15/16, 17, and the doublet drawing from the PDF into an `images/` folder and embed them right here so visitors see your optical layout, Monte Carlo yield curve, and CAD cross-section at a glance.)*

---

## Tools Used

* **Ansys Zemax OpticStudio** — Sequential optical design, multi-configuration optimization, MTF/OPD evaluation, RSS sensitivity, and Monte Carlo tolerancing
* **SOLIDWORKS / PTC Creo** — Optomechanical barrel, tangent spacer, and retaining ring CAD assembly + ISO/ANSI optical element drawings
