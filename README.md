# ATLAS Z-Boson Reconstruction

<div align="center">

### Reproducible Dimuon Resonance Analysis with ATLAS Open Data

![ATLAS Open Data](https://img.shields.io/badge/Data-ATLAS%20Open%20Data-6930c3?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Scientific%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Uproot](https://img.shields.io/badge/ROOT-Uproot-8A2BE2?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Notebook-Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**An educational particle-physics data analysis project**

Reconstructing the Z-boson resonance through muon selection, dimuon invariant-mass calculation, statistical fitting, and fit validation using ATLAS Open Data.

</div>

---

## 🚀 Live Demo

Explore the interactive analysis dashboard:

**[Launch the ATLAS Z-Boson Reconstruction App](https://atlas-z-boson-reconstruction.streamlit.app/)**

## 🔭 Project Overview

The Z boson is an electrically neutral elementary particle that mediates the weak nuclear interaction. One of its important decay channels is:

\[
Z \rightarrow \mu^+ + \mu^-
\]

This project reconstructs the dimuon invariant-mass distribution using an educational ATLAS 2-lepton Open Data sample and investigates the Z-boson resonance.

The analysis follows a reproducible scientific-computing workflow:

- ROOT dataset inspection and data extraction.
- Muon trigger and object selection.
- Opposite-charge dimuon candidate construction.
- Four-momentum reconstruction and invariant-mass calculation.
- Resonance modelling using a Gaussian signal and quadratic background.
- Fit diagnostics and selection-robustness studies.

> **Scope:** This is an independent educational analysis using ATLAS Open Data. It is not an official ATLAS result or a precision measurement of the Z-boson mass.

## 📊 Final Dimuon Invariant-Mass Spectrum

The reconstructed dimuon invariant-mass distribution exhibits a resonance around the Z-boson mass region.

<p align="center">
  <img src="figures/atlas_z_dimuon_mass_spectrum.png" alt="Dimuon invariant-mass spectrum with Gaussian signal and quadratic background fit" width="850">
</p>

## 🧪 Fit Diagnostics

Residuals and pull distributions are used to examine the agreement between the fitted model and the observed histogram.

<p align="center">
  <img src="figures/atlas_z_fit_residuals_pulls.png" alt="Residual and pull distributions for the nominal resonance fit" width="850">
</p>

## ✨ Key Results

The following values summarise the nominal analysis configuration.

| Quantity | Result |
|---|---:|
| Muon transverse-momentum threshold | 25 GeV |
| Opposite-charge dimuon pair entries | 226,483 |
| Fitted resonance peak | **90.828 GeV** |
| Fit covariance uncertainty | **0.011 GeV** |
| Gaussian width | 1.933 GeV |
| Reduced chi-square | 1.004 |

### Physical Interpretation

The fitted Gaussian peak position identifies the location of the resonance in the selected dimuon invariant-mass distribution.

The Gaussian width describes the observed spread of the fitted signal component. It is not a direct measurement of the intrinsic Z-boson decay width. Detector resolution, event selection, momentum reconstruction, and other experimental effects contribute to the observed distribution.

The quoted uncertainty of 0.011 GeV is the covariance uncertainty returned by the fit. It does not represent a complete statistical and systematic uncertainty evaluation.

In particular, detector calibration, momentum-scale effects, selection biases, and background-model dependence have not been fully evaluated.

Consequently, the fitted peak should be interpreted as a result of this particular educational dataset and analysis configuration, rather than a precision determination of the Z-boson mass.

## 🧭 Analysis Workflow

### 1. ROOT Data Inspection

- Access the ATLAS ROOT dataset.
- Identify the `mini` TTree.
- Inspect available branches and event-level information.
- Extract relevant muon kinematic and identification variables.

### 2. Muon Selection

Apply the trigger, identification, transverse-momentum, and pseudorapidity requirements implemented in the analysis notebook.

### 3. Dimuon Candidate Construction

- Construct candidate pairs from selected muons.
- Retain opposite-charge combinations.
- Prepare the four-momentum information for invariant-mass reconstruction.

### 4. Invariant-Mass Reconstruction

Calculate the dimuon invariant mass from the combined four-momentum of each selected muon pair.

### 5. Resonance Fitting

Fit the reconstructed invariant-mass distribution using a Gaussian signal component and a quadratic background model in the 85–97 GeV region.

### 6. Fit Validation

- Examine residuals and pull distributions.
- Evaluate the fit quality.
- Compare fit configurations.
- Investigate the stability of the fitted peak under variations in the muon transverse-momentum threshold.

## 📐 Reconstruction and Fit Model

### Dimuon Invariant-Mass Reconstruction

The Z-boson candidate is reconstructed from pairs of selected, oppositely charged muons.

The invariant mass is calculated using the relativistic four-momentum relation:

\[
m_{\mu\mu}^2 =
(E_1+E_2)^2 -
\left|\vec{p}_1+\vec{p}_2\right|^2
\]

where:

- \(E_1\) and \(E_2\) are the energies of the two muons.
- \(\vec{p}_1\) and \(\vec{p}_2\) are their three-momentum vectors.

The resulting dimuon invariant-mass distribution is used to investigate the Z-boson resonance.

### Resonance Fit Model

The resonance region is modelled using a Gaussian signal component over a quadratic background:

\[
f(m)=
A\exp\left[-\frac{(m-\mu)^2}{2\sigma^2}\right]
+a(m-91)^2+b(m-91)+c
\]

where:

- \(A\) is the Gaussian amplitude.
- \(\mu\) is the fitted resonance peak position.
- \(\sigma\) is the Gaussian standard deviation.
- \(a\), \(b\), and \(c\) are the quadratic background coefficients.
- \(m\) is the dimuon invariant mass in GeV.

The background polynomial is centred around 91 GeV to improve numerical convenience in the resonance region.

### Histogram and Fit Configuration

| Parameter | Configuration |
|---|---:|
| Histogram range | 70–110 GeV |
| Number of bins | 80 |
| Bin width | 0.5 GeV |
| Fit range | 85–97 GeV |
| Signal model | Gaussian |
| Background model | Quadratic polynomial |

The dimuon invariant-mass distribution is displayed using 80 uniform bins across the 70–110 GeV range. The resonance fit is restricted to the 85–97 GeV interval, using the corresponding bins from the same histogram.

The fitted Gaussian width characterises the observed signal distribution. It should not be interpreted directly as the intrinsic decay width of the Z boson, since detector resolution, event selection, and other experimental effects contribute to the observed distribution.

## 🔎 Selection Robustness Study

The muon transverse-momentum threshold was varied to investigate the stability of the fitted resonance peak under increasingly restrictive selection conditions.

| Muon \(p_T\) Threshold | Pair Entries | Fitted Peak (GeV) | Reduced \(\chi^2\) |
|---:|---:|---:|---:|
| 25 GeV | 226,483 | 90.829 | 1.127 |
| 27 GeV | 211,512 | 90.842 | 1.110 |
| 30 GeV | 186,627 | 90.870 | 0.992 |

The fitted peak shifts by approximately **41 MeV** between the 25 GeV and 30 GeV selection thresholds.

The number of selected dimuon pair entries decreases as the transverse-momentum requirement becomes stricter.

These values belong to the reported robustness-study fit configuration. The nominal result in the Key Results section is reported separately from this scan.

This comparison illustrates why selection requirements should be considered when interpreting reconstructed resonance distributions.

## 🛠️ Tools and Libraries

| Category | Technologies |
|---|---|
| Programming language | Python |
| ROOT data handling | Uproot |
| Event data structures | Awkward Array |
| Numerical computing | NumPy |
| Data manipulation | Pandas |
| Statistical fitting | SciPy |
| Visualisation | Matplotlib |
| Interactive analysis | Jupyter Notebook, Google Colab |
| Dashboard | Streamlit |

## 📁 Repository Structure

```text
Atlas-Z-Boson-Reconstruction/
│
├── README.md
│
├── notebooks/
│   └── ATLAS_Z_Boson_Reconstruction.ipynb
│
└── figures/
    ├── atlas_z_dimuon_mass_spectrum.png
    └── atlas_z_fit_residuals_pulls.png
```

## ▶️ Reproduce the Analysis

### 1. Obtain the Dataset

Download the educational ROOT dataset from the official CERN Open Data record:

[ATLAS Open Data — Record 15003](https://opendata.cern.ch/record/15003)

The analysed input file is:

```text
data_A.2lep.root
```

### 2. Open the Notebook

Open the analysis notebook:

[`ATLAS_Z_Boson_Reconstruction.ipynb`](notebooks/ATLAS_Z_Boson_Reconstruction.ipynb)

It can be viewed on GitHub or downloaded and executed using Google Colab or Jupyter Notebook.

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install uproot awkward numpy pandas matplotlib scipy
```

### 4. Configure the Input Path

Update the ROOT file path in the notebook to point to the downloaded dataset.

### 5. Execute the Analysis

Run the notebook cells sequentially to reproduce the data inspection, event selection, dimuon reconstruction, resonance fitting, and validation workflow.

**Note:** The ROOT dataset is not stored in this repository because of its size. It must be downloaded separately from the official CERN Open Data record.

## 📚 Dataset and Citation

This project uses the ATLAS 13 TeV, 2-lepton educational Open Data release from the 2016 data-taking period.

| Property | Description |
|---|---|
| Experiment | ATLAS |
| Collision system | Proton–proton (pp) |
| Centre-of-mass energy | 13 TeV |
| Data-taking period | 2016 |
| Integrated luminosity of the overall release | 10 fb⁻¹ |
| Open Data record | [15003 — ATLAS 2-lepton sample collection](https://opendata.cern.ch/record/15003) |
| DOI | `10.7483/OPENDATA.ATLAS.GQ1W.I9VI` |
| ROOT tree | `mini` |
| Analysed file | `data_A.2lep.root` |

**Dataset citation**

ATLAS Collaboration (2020). *ATLAS 13 TeV samples collection with at least two leptons (electron or muon), for 2020 Open Data release*. CERN Open Data Portal. DOI: [10.7483/OPENDATA.ATLAS.GQ1W.I9VI](https://doi.org/10.7483/OPENDATA.ATLAS.GQ1W.I9VI).

The integrated luminosity above describes the overall release and should not be interpreted as a separately measured luminosity for the individual input file analysed here.

The dataset is provided for educational purposes. This project is an independent analysis and is not an official ATLAS scientific result.

## ⚠️ Limitations and Future Work

### Current Limitations

- The analysis uses an educational ATLAS Open Data sample.
- It is not intended as a precision Z-boson mass measurement.
- The fit covariance uncertainty is not a complete uncertainty evaluation.
- Systematic uncertainties associated with detector calibration, momentum scale, selection, and background modelling have not been fully evaluated.
- A matched Monte Carlo comparison was not completed because the large educational MC file could not be reliably accessed during this workflow.

### Potential Extensions

- Data–simulation comparison using a compatible Monte Carlo sample.
- Investigation of detector resolution and momentum calibration.
- Systematic uncertainty evaluation.
- Alternative signal and background parameterisations.
- Further validation of selection and fit stability.

## 👩‍💻 Author

**Kavya Nair**  
MCA Student · MANIT Bhopal

This project was developed as an independent learning and portfolio project focused on particle-physics data analysis and reproducible scientific computing.

<div align="center">

*Learning to extract physics from data, one event at a time.*

</div>
