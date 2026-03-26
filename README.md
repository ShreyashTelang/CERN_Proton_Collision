# Proton Collision Data Analysis

This repository contains a Jupyter notebook (`Proton_Collision.ipynb`) that analyzes multi-jet proton collision data from the CMS experiment at CERN, specifically from Run 2010B. The analysis focuses on exploring the dataset, visualizing distributions, and applying selection criteria to identify potential signal events using razor variables (MR and R²).

## Overview

The notebook performs exploratory data analysis on particle collision events, including:
- Data loading and initial inspection
- Distribution plots of key kinematic variables
- Calculation of transverse momenta (pT) for leading and subleading jets
- Correlation analysis between variables
- Event selection based on energy thresholds to distinguish high-energy background-like events from potential signal-like events
- Identification of "pure signal" events with complex jet topologies and b-tagged jets

## Requirements

- Python 3.7+
- Jupyter Notebook or JupyterLab
- Required Python packages:
  - numpy
  - pandas
  - matplotlib
  - seaborn

## Installation

1. Clone or download this repository
2. Install the required packages:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```
3. Ensure the data file `MultiJetRun2010B.csv` is in the same directory as the notebook

## Data

The analysis uses the `MultiJetRun2010B.csv` file containing multi-jet events from proton-proton collisions. Key columns include:
- `E1`, `E2`: Energies of the two leading jets
- `Px1`, `Py1`, `Pz1`: Momentum components of the leading jet
- `Px2`, `Py2`, `Pz2`: Momentum components of the subleading jet
- `HT`: Hadronic transverse energy
- `MET`: Missing transverse energy
- `MR`: Razor variable M_R
- `Rsq`: Razor variable R²
- `nJets`: Number of jets
- `nBJets`: Number of b-tagged jets

## Usage

1. Open the `Proton_Collision.ipynb` notebook in Jupyter
2. Run the cells sequentially to reproduce the analysis
3. The notebook includes various plots and statistical summaries

## Key Findings

- The dataset contains [insert number from notebook] events
- Distribution plots show the characteristics of kinematic variables
- Correlation analysis reveals relationships between HT, MET, MR, and R²
- Event selection identifies high-energy events that could be background-like
- Pure signal candidates are selected based on multiple criteria including jet multiplicity and b-tagging
