# Tumor Phylogenetics: CRUK0070

Reconstructing the evolutionary history of one tumor from 182 somatic SNVs sampled across five regions (R1, R2, R4, R6, R7).

## Methods

| Question | Tool |
|---|---|
| Maximum likelihood tree with ultrafast bootstrap | IQ-TREE |
| Bayesian tree without a clock (JC2) and time-calibrated tree (strict clock, birth-death) | RevBayes |
| Ancestral presence of selected variants (AFDN, CNOT3) | Ancestral state reconstruction |
| Mutation clusters and cancer cell fractions | PyClone-VI |
| Clone tree | Pairtree |

## Key results

- R6 and R7 group together in the ML tree (UFBoot 90), the unclocked Bayesian tree (PP 0.98) and the chronogram (PP 1.00).
- The CNOT3 variant is inferred at the R6/R7 ancestor (P = 0.97), and the AFDN variant at the R1/R2/R4 ancestor (P = 0.98).
- TP53 falls in the truncal clone. Separate subclones are shared by R6/R7 and by R1/R2/R4, with a further subclone private to R2.

## Limitations

- The placement of R4 differs between analyses. The chronogram groups R1, R2 and R4 (PP 1.00), but the ML and unclocked trees do not recover that group.
- Some ML nodes are weakly supported (UFBoot 20 and 63).
- The IQ-TREE estimate for the Normal branch hit its upper bound and is truncated in Figure 1.
- The clone tree shown is one of four equally likely Pairtree trees (posterior 0.24).
- Chronogram time is in arbitrary units.

## Figures

### Maximum likelihood phylogram
![ML phylogram](figures/Fig1_ML_Phylogram_IQTREE.png)

### Bayesian phylogram
![Bayesian phylogram](figures/Fig2_Bayesian_Phylogram_RevBayes.png)

### Chronogram
![Chronogram](figures/Fig3_Chronogram_RevBayes.png)

### Ancestral states
![AFDN](figures/Fig4_AncStates_AFDN.png)
![CNOT3](figures/Fig4_AncStates_CNOT3.png)

### Clonal structure
![Clonal structure](figures/Fig5_PyClone_Pairtree.png)

## Pairtree reports

- [pairtree_tree_all.html](pairtree/pairtree_tree_all.html)
- [pairtree_tree_190.html](pairtree/pairtree_tree_190.html)

GitHub shows HTML files as source code. Download a report and open it in a browser to view it.
