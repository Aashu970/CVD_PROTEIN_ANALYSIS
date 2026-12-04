# Integrated Structural Analysis of OLR1 in Cardiovascular Disease

## Overview

This project investigates the molecular mechanisms underlying cardiovascular disease (CVD) through structural and computational analysis of the Oxidized Low-Density Lipoprotein Receptor 1 (OLR1). The study combines biological interpretation, structural bioinformatics, and molecular docking to explore the interaction between OLR1 and Phosphorylcholine (PC), a biologically relevant phospholipid component associated with inflammation and vascular pathology.

---

## Research Objective

To characterize the molecular interaction between Phosphorylcholine (PC) and the human OLR1 receptor and evaluate its potential role in cardiovascular disease pathogenesis.

---

## Biological Background

### OLR1 Gene

The OLR1 gene encodes the Oxidized Low-Density Lipoprotein Receptor 1 (LOX-1), a member of the C-type lectin superfamily involved in:

- Binding and internalization of oxidized LDL (oxLDL)
- Regulation of vascular inflammation
- Endothelial dysfunction
- Atherosclerosis progression
- Cardiovascular disease susceptibility

Mutations and dysregulation of OLR1 have been associated with:

- Atherosclerosis
- Coronary artery disease
- Myocardial infarction
- Neurodegenerative disorders including Alzheimer's disease

### Phosphorylcholine (PC)

Phosphorylcholine is a biologically important molecule that:

- Exists in both prokaryotic and eukaryotic systems
- Contributes to membrane structure and signaling
- Plays roles in host-pathogen interactions
- Is widely used in biomaterial engineering due to its biocompatibility

**Molecular Formula:** C₅H₁₄NO₄P  
**Molecular Weight:** 183.14 g/mol  
**PubChem CID:** 135437

---

## Research Question

Can Phosphorylcholine interact with the OLR1 receptor in a manner that may influence receptor-mediated lipid uptake and vascular inflammatory processes?

---

## Workflow

```text
Literature Review
        ↓
Target Protein Selection (OLR1)
        ↓
Protein Structure Preparation
        ↓
Ligand Preparation
        ↓
Grid Box Optimization
        ↓
Molecular Docking (AutoDock Vina)
        ↓
Binding Affinity Evaluation
        ↓
Structural Interpretation
        ↓
Biological Significance Assessment
```

---

## Dataset and Resources

### Protein

| Parameter | Value |
|------------|---------|
| Protein | OLR1 |
| PDB ID | 1YPQ |
| Target Residue | PHE158 |
| Source | Protein Data Bank |

### Ligand

| Parameter | Value |
|------------|---------|
| Compound | Phosphorylcholine |
| PubChem CID | 135437 |
| Formula | C5H14NO4P |
| Molecular Weight | 183.14 g/mol |

---

## Methodology

### Protein Preparation

- Removed crystallographic water molecules
- Added polar hydrogens
- Assigned Kollman charges
- Converted structure into PDBQT format

### Ligand Preparation

- Retrieved ligand structure from PubChem
- Geometry optimization
- PDBQT conversion

### Docking Configuration

| Parameter | Value |
|------------|---------|
| Grid Spacing | 0.375 Å |
| Grid Dimensions | 58 × 56 × 56 |
| Center X | 11.434 |
| Center Y | 3.915 |
| Center Z | 19.020 |
| Energy Range | 4 |
| Exhaustiveness | 8 |

### Docking Tool

- AutoDock Vina

---

## Results

### Predicted Binding Modes

| Mode | Affinity (kcal/mol) | RMSD L.B. | RMSD U.B. |
|--------|--------|--------|--------|
| 1 | -4.2 | 0.000 | 0.000 |
| 2 | -3.9 | 1.196 | 2.294 |
| 3 | -3.8 | 3.485 | 5.006 |
| 4 | -3.5 | 45.353 | 46.289 |
| 5 | -3.5 | 1.725 | 2.540 |

### Key Findings

- Best predicted binding affinity: **-4.2 kcal/mol**
- Lowest-energy binding pose demonstrated stable interaction geometry
- Multiple alternative conformations were identified
- RMSD values indicate consistent binding orientations among top-ranked poses

---

## Biological Interpretation

The docking results suggest that Phosphorylcholine can interact with OLR1 with moderate affinity.

Potential biological implications include:

- Modulation of OLR1 receptor activity
- Influence on oxidized LDL uptake
- Alteration of vascular inflammatory responses
- Contribution to atherosclerotic progression

These findings support the hypothesis that lipid-associated molecules such as PC may participate in receptor-mediated mechanisms relevant to cardiovascular disease.

---

## Software and Tools

- AutoDock Vina
- PyMOL
- UCSF Chimera
- Open Babel
- Protein Data Bank (PDB)
- PubChem

---

## Skills Demonstrated

- Computational Biology
- Structural Bioinformatics
- Molecular Docking
- Protein-Ligand Interaction Analysis
- Biomedical Data Interpretation
- Cardiovascular Disease Research
- Scientific Visualization
- Reproducible Research Workflows

---

## Repository Structure

```text
CVD_PROTEIN_ANALYSIS/
│
├── Protein_Structures/
├── Ligand_Files/
├── Docking_Config/
├── Docking_Results/
├── Figures/
├── Analysis/
└── README.md
```

---

## Future Directions

- Molecular dynamics simulations of the PC–OLR1 complex
- Free-energy calculations for improved affinity estimation
- Comparative docking with alternative ligands
- Investigation of downstream signaling implications
- Experimental validation through biochemical binding assays

---

## Author

**Muskan Ray**

Bioinformatics | Computational Biology | Machine Learning | Structural Bioinformatics

GitHub: https://github.com/Aashu970

---

## Disclaimer

This project was conducted for research and educational purposes to explore computational approaches for studying biomolecular interactions relevant to cardiovascular disease.
