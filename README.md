# Hi, I'm Anastasia 

Master's student in Applied Genomics at ITMO University. Passionate about structural bioinformatics, molecular modeling, and biological data analysis.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## About Me
- Master's student in **Applied Genomics** at ITMO University
- Bachelor's degree in **Bioengineering and Biotechnology** (ITMO) and **Chemical Technology** (SPCPU)
- Winner of the ITMO Megaschool in Applied Genomics

## Tools & Methods
- **Structural Modeling & Docking:** PyMOL, PyRosetta, FoldX, AutoDock Vina, Gromacs, Chimera, SwissModel, Avogadro
- **Amyloid & Mutation Prediction:** PASTA 2.0, TANGO, WALTZ, DUET, DynaMut2, mCSM, SDM, mCSM-PPI2
- **Chemoinformatics & NGS:** RDKit, OpenFF Toolkit, ParmEd, FastQC, SPAdes, Prokka
- **Data Analysis & Databases:** Python (pandas, numpy), R, OriginLab, SQL
- **Biological Databases:** PDB, UniProt, NCBI, ClinVar, EMBL-EBI

## Featured Projects

- **[MDM2–PMI Interface Analysis & Alanine Scanning](https://colab.research.google.com/drive/1xlllFkiCsvG_ZLAwtfd8yjXIsCcmMDAd)**  
  Structural bioinformatics project analyzing the MDM2–PMI peptide complex (PDB: 3LNZ). Performed structure preparation, relaxation, and protonation using PyRosetta. Calculated interface descriptors (dSASA, RSA, H-bonds, hydrophobic contacts) and estimated binding energy changes (ΔΔG) via alanine scanning. Results were validated against experimental literature data.  
  *Stack: Python, PyRosetta, PDBFixer, Jupyter Notebook*

- **[OpenFF Ligand Parametrization Pipeline](https://github.com/Antyushova/ligand-parametrization-openff)**  
  Developed a modular Python CLI pipeline for automated preparation of small-molecule ligands (ChEMBL) for molecular dynamics in GROMACS using the OpenFF (`openff-2.1.0`) force field. Implemented batch processing with error isolation and logging, atom-by-atom partial charge benchmarking (**Gasteiger** vs **AM1-BCC**), potential energy validation between OpenMM** and GROMACS topologies, and automated generation of interactive HTML reports with 2D structures and charge distribution plots.
*Stack:* Python, RDKit, OpenFF Toolkit/Interchange, OpenMM, ParmEd, GROMACS, Jinja2, Chart.js

- **Bacterial Genome Assembly (ITMO Megaschool Project)**  
  Assembled and annotated a bacterial genome as part of the ITMO Megaschool in Applied Genomics. Worked with NGS pipelines to process raw reads and produce a complete genome assembly.  
  *Stack: Linux (bash), FastQC, Trimmomatic, SPAdes, QUAST, Prokka*

- **[ETL Pipeline for Enzyme Substrate Multi-label Classification](https://github.com/Antyushova/Data-engineering.git)**  
  Developed a full-cycle ETL pipeline for preparing chemical descriptors for a multi-label classification task (EC1-EC6). The solution includes automated data extraction, data cleaning (handling sentinel values, log1p transformation for extreme outliers, removing duplicate/constant features), and data validation. The processed data is loaded into a PostgreSQL database. The project features a modular CLI-based architecture built with modern Python tooling.
  *Stack: Python (pandas, numpy), PostgreSQL, uv, Git*

- **CST3 Amyloidogenicity Assessment (Bachelor's Thesis)**  
  In silico study of the L68Q mutation in cystatin C (CST3), which causes hereditary cystatin C amyloid angiopathy. The analysis combined sequence-based amyloid prediction (PASTA 2.0, TANGO, WALTZ) with stability assessment of the monomer (3GAX) and dimer (1G96) using DUET, DynaMut2, mCSM, SDM, and FoldX.  
  *Stack: PyMOL, PyRosetta, FoldX, R, Python*

## What I'm growing into
- Deepening my skills in **R, Python, and Linux (bash)** for biological data analysis
- Focusing on reproducible research and clean Git workflows
