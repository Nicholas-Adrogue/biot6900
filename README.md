# BIOT 6900 coursework
## Nicholas Adrogue

### Environment setup
All notebooks run in one conda environment, `biot6900` (Python 3.11).

```bash
conda create -n biot6900 python=3.11
conda activate biot6900

# Core + Jupyter (all modules)
pip install jupyter notebook ipykernel numpy pandas scipy scikit-learn matplotlib requests
pip install --force-reinstall charset_normalizer   # only if importing requests warns about charset_normalizer

# Module 1-5: sequences, structures, variant scoring
pip install biopython alphagenome
conda install -c conda-forge -c bioconda fpocket   # Module 4 pocket detection

# Module 7: knowledge graph
pip install neo4j networkx anthropic

# Module 8: single-cell and spatial
pip install anndata scanpy squidpy cellxgene-census scvi-tools harmonypy
pip install "pynndescent==0.6.0"   # 0.7.0 breaks scanpy 1.11.5 neighbors/UMAP

# Module 9: clinical NLP
pip install spacy scispacy negspacy
pip install "numpy>=2"   # scispacy pins numpy<2, which breaks Module 8; it works fine on numpy 2
python -m spacy download en_core_web_sm
pip install --no-deps https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
pip install --no-deps "https://huggingface.co/kormilitzin/en_core_med7_lg/resolve/main/en_core_med7_lg-any-py3-none-any.whl"   # optional

# Module 10: medical imaging
pip install torch torchvision "monai[pillow]" "medmnist>=3.0"
```

| Package | Version tested | Used in |
|---|---|---|
| numpy / pandas / scipy | 2.4.6 / 2.3.3 / 1.17.1 | all modules |
| scikit-learn / matplotlib | 1.9.1 / 3.11.2 | Modules 3, 5, 6, 9 / all modules |
| requests | 2.34.2 | Modules 1, 5, 7 |
| biopython | 1.88 | Module 1 |
| fpocket (conda) | | Module 4 |
| alphagenome | 0.10.0 | Module 5 |
| neo4j / networkx / anthropic | 6.4.1 / 3.6.1 / 2.1.0 | Module 7 |
| anndata / scanpy / squidpy | 0.12.19 / 1.11.5 / 1.8.2 | Module 8 |
| cellxgene-census / scvi-tools / harmonypy | 1.18.0 / 1.4.2 / 2.1.0 | Module 8 |
| pynndescent | 0.6.0 | Module 8 (pinned) |
| spacy / scispacy / negspacy | 3.8.18 / 0.6.2 / 1.1.0 | Module 9 |
| en_core_web_sm / en_core_sci_sm | 3.8.0 / 0.5.4 | Module 9 (spaCy models) |
| en_core_med7_lg | not installed | Module 9 (optional Med7 preview) |
| torch / torchvision / monai / medmnist | 2.15.0 / 0.29.2 / 1.6.1 / 3.0.2 | Module 10 |

Setup notes:
- `en_core_sci_sm` 0.5.4 is the newest scispaCy model and was built for spaCy 3.7. To load it on spaCy 3.8, open its `config.cfg` (in `site-packages/en_core_sci_sm/en_core_sci_sm-0.5.4/`) and change the three quoted booleans `= "False"` to `= false`.
- Module 7 reads Neo4j credentials from a git-ignored `.env` file (`NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`).
- Module 8 needs `pynndescent` 0.6.0. Version 0.7.0 returns a sparse-matrix type that scanpy 1.11.5 can't read, so `sc.pp.neighbors` fails with `'csr_array' object has no attribute 'getnnz'`.
- My `charset_normalizer` install was broken, so importing `requests` warned about it. Reinstalling it fixed the warning.

### Module 1
My only issue was with deleting old Conda environments from my computer since 
they had been corrupted. After that, everything worked as expected.

### Module 2
#### I chose to do Alzheimers.  
#### Proteomic:  
    Global quantitative analysis of the human brain proteome in AD and PD for Nature
    Scientific Data  
    https://www.synapse.org/Synapse:syn12269876  
    Application  
    Renamed to: ad_proteomics.tsv    

#### Transcriptomic:  
    GE104704  
    https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE104704  
    Open  
    Renamed to: ad_transcriptomics.tsv    

#### Genomic:  
    MONDO_0004975  
    https://www.ebi.ac.uk/gwas/efotraits/MONDO_0004975  
    Open  
    Renamed to: ad_gwas.tsv

### Module 3
Everything worked well

### Module 4
Doing AD, with targets APOE and HCN1

The provided global_align forces end-to-end pairing. That paired APOE's last 3 experimental residues with AlphaFold 302–306 instead of 181–183. One pair deviated by 84 Å and inflated the RMSD to 7.36 Å. For HCN1, AlphaFold 584–631 were paired even though 8Y60 resolves nothing past 579. I fixed this by keeping only pairs on the dominant numbering offset (18 for APOE, 0 for HCN1). That dropped 1 APOE pair and 5 HCN1 pairs and gave 0.77 Å and 1.35 Å. The fix assumes the PDB numbering is a constant shift of UniProt numbering.

### Module 5
I used CYP2C19, and I did run Atlas.

For the assignment I used my assigned pharmacogene, CYP2C19, but for Portfolio Deliverable 2 I reran it on Alzheimer's disease in `BIOT6900_Module5_Part3_Assignment_AD_version.ipynb` (HCN1 variants plus APOE and CYP2C19 pharmacogenomics for AD drugs), with every change from the original marked by an `# AD VERSION —` comment.

Note on the Atlas cell (Step 7). The top_feature tally in Step 7 sums to 169 although the cell reports scoring 70 variants, which indicates rows were duplicated when the Atlas scores were merged onto the variant table. The Step 8 flag counts are computed over that enlarged table and are therefore overstated. Every variant discussed in my report has an rsID and a distinct score, and pgx_classified_CYP2C19.csv is written before this cell runs.

### Module 6
Graded notebook: `BIOT6900_Module6_Part3_Graded_Starter.ipynb`. I ran it on real data (`USE_DEMO = False`): 1000 Genomes genotypes (2,336 people; 500 AFR, 500 EAS, 500 EUR, 489 SAS, 347 AMR) with the Alzheimer's score PGS000334. The `data/` folder is gitignored; the file checksums printed in Section 2 are the proof of real data.

Pipeline: harmonized the score alleles against REF/ALT (22 score variants, 0 not found in the panel; 22 used, 13 flipped, 0 dropped for allele mismatch), computed the PRS as `G @ w` and standardized it, then evaluated the distribution shift, discrimination, and calibration by ancestry, and whether the PRS adds to age alone.

Key results:
- One whole-cohort top-10% cutoff puts 28.0% of AFR above it versus 7.8% of EUR and 2.2% of EAS. AFR also has the highest mean PRS (0.74).
- AUC is highest in EUR (0.672) and near chance in AFR (0.493). Overall AUC is 0.599.
- Cross-validated AUC goes from 0.562 (age only) to 0.618 (age + PRS).

Figures and key result tables (CSV) from the graded notebooks are saved in `images/`, with files named by module, part, and content (for Module 6, `module6_part3_*`).

Caveat: the phenotype is simulated (1000 Genomes has no disease labels), so AUC and calibration are illustrative. The weak AFR performance partly reflects the simulation's missing LD proxy for APOE ε4 in that group, not real biology.

### Module 7
Disease: Alzheimer's disease. Notebook: `BIOT6900_Module7_Starter.ipynb`. Outputs are saved in `images/` (like my earlier modules' figures): `images/my_knowledge_graph.png`, `images/nodes.csv`, `images/edges.csv`.

The graph has 82 nodes and 85 relationships. Genes are my Module 3 top 15, carrying my Module 2 GWAS, RNA and protein evidence and my Module 3 druggability scores. Patients are 20 people from my Module 6 cohort. Phenotypes come from HPO, pathways from Reactome, and drugs from Open Targets. Sources are cited in comments in section 1 of the notebook. Neo4j credentials are read from the git-ignored `.env`.

What didn't work or needed changing:
- My original AuraDB instance had been paused, so I resumed it.
- The provided node-count query in section 2 listed every node under the shared `Entity` label, because `labels(n)[0]` returns that label. I changed it to skip `Entity`, so it now reports counts per node type, and added a per-relationship count.
- My Module 5 gene was CYP2C19, which isn't an Alzheimer's gene, so the variant layer uses lead SNPs from my Module 2 GWAS file plus the APOE ε4/ε2 SNPs instead of Module 5 calls.
- Open Targets lists no drug for HCN1. I added ivabradine → HCN1 from the primary literature (cited in the notebook).
- I changed the starter's build code in five commented places:
  - it allows more than one related disease
  - related-disease edges cite their real evidence instead of reusing the Alzheimer's GWAS p-value
  - patients store their ancestry
  - patients link to their APOE variants
  - every node and edge carries a `source` citation, plus an `xref` ID (HPO, Reactome, ChEMBL, OMIM/Orphanet/Mondo, rsID) where one exists
- Patient age and case status are simulated, as in Module 6.

### Module 8
Target gene: ERBB2 (HER2). Notebook: `BIOT6900_Module8_Assignment_Starter.ipynb`. Report: `Nicholas Adrogue — BIOT 6900 Module 8.pdf`. Figures and tables are in `images/` (`module8_assignment_*`).

For the assignment I used the course's breast-cancer data with ERBB2, but for Portfolio Deliverable 2 I reran it on Alzheimer's disease in `BIOT6900_Module8_Assignment_AD_version.ipynb` (CELLxGENE AD brain cells with HCN1 and APOE, plus a Visium section from an AD patient's middle temporal gyrus, donor T4857 from GEO GSE220442, committed in `data/GSE220442_T4857/`), with every change from the original marked by an `# AD VERSION —` comment.

The kernel kept dying in section 1.2, and fixing that turned up two more errors. I made these changes to get it running:
- **Kernel crash (segmentation fault) in `sc.pp.calculate_qc_metrics`.** The import cell loads PyTorch, and PyTorch and numba (which scanpy uses) each load their own copy of the OpenMP threading library, which conflict. I added these lines at the very top of the import cell, before `import scanpy`, so numba uses its own threading layer instead:
  ```python
  import os
  os.environ["NUMBA_THREADING_LAYER"] = "workqueue"
  ```
- **`ValueError: reciprocal condition number` in `sc.pp.highly_variable_genes`.** Two donors (`pal_Patient 0056` and `pal_Patient 0178`) are very sparse (median about 330 genes per cell), and the curve fit in `flavor="seurat_v3"` fails on them. I added `span=0.5` to that call to smooth the fit, which keeps all 10 donors.
- **`'csr_array' object has no attribute 'getnnz'` in `sc.pp.neighbors`.** pynndescent 0.7.0 returns a sparse-matrix type that scanpy 1.11.5 can't read, so I downgraded it to 0.6.0 (see Environment setup).

I also fixed a labelling bug in the provided `broad_type()` function (section 1.1). It labels a cell "T" if its Census label contains the text `"t cell"`, and "malignan**t cell**" contains that text, so all ~9,600 malignant (tumour) cells were labelled as T cells. The 1.7 marker plots showed it: CD3D (the T-cell marker) lit up only a small cluster, while EPCAM (an epithelial marker) lit up the large "T" region. I added a check for `"malignant"` before the T-cell check, so those cells are now labelled Epithelial/Tumor (about 9,768 cells, with T cells down to about 2,505). After the fix the markers matched their labels. This matters for my target, ERBB2, which would otherwise have looked like it was expressed by T cells.

I ran Part 1 on my Mac instead of Explorer. The import cell only checked for an NVIDIA GPU (`torch.cuda.is_available()`), so on a Mac scVI fell back to the CPU and trained for only 60 epochs. I changed the check to `torch.cuda.is_available() or torch.backends.mps.is_available()`, so scVI uses the Apple-silicon GPU (MPS) and trains the full 200 epochs. The scVI cell itself is unchanged.


### Module 9
Disease: Alzheimer's disease (hospitalized patients, outcome = in-hospital death). Notebook: `BIOT6900_Module9_Notebook3_Graded.ipynb`. It needs only pandas and scikit-learn, and all data is synthetic, generated inside the notebook (`SEED = 1386377`).

Signals (seizure, gait disturbance, APOE ε4) and consequences (anti-amyloid therapy stopped, feeding tube, comfort care) come from my Module 2, 6 and 7 findings. Sources and DOIs are in the comments of the Part A cell.

Results: AUROC 0.912 with everything, 0.780 with my declared leakage removed, and 0.680 with all leakage removed (`renal_replacement` caught as the hidden leak).

What didn't fit:
- The provided engine is built for sepsis, so every note includes ICU lactate and creatinine values and the two injected features (`lactate_not_clearing`, `renal_replacement`) are sepsis concepts. I left the engine unedited, as instructed.
- My three AD signals add little to the model on top of age. With 400 patients, their effects are too small to show clearly.

### Module 10
The notebooks only checked for an NVIDIA GPU (CUDA), so on my Mac they always ran on the CPU. I changed the `device =` line in `BIOT6900_Module10_Toy_MedNIST.ipynb` and `BIOT6900_Module10_Real_Pathology_executed.ipynb` to fall back to Apple's GPU (MPS) when CUDA isn't available:

```python
device = torch.device("cuda" if torch.cuda.is_available()
                      else "mps" if torch.backends.mps.is_available()
                      else "cpu")
```

Graded notebook: `BIOT6900_Module10_Assignment.ipynb`, built from the Notebook 2 template (`NEW:`/`CHANGED:` comments mark my edits). Confounder: a Gaussian blur patch on tumour tiles. The data subset (`data/pathmnist_tumour_vs_normal_subset.npz`) is committed so the notebook re-runs as-is.

### Module 11
Target: tumor stage (early, stage 1–2, vs. late, stage 3–4). Notebook: `BIOT6900_Module11_Assignment.ipynb`. It needs only numpy, pandas, scikit-learn and matplotlib.

I couldn't find the real TCGA-BRCA data, so the notebook ran on the synthetic stand-in:
- The loader looks for `data/brca_multimodal.npz`, the instructor-prepared cohort (expression, slide-image embeddings and clinical data, already joined). I couldn't find this file, so the loader fell back to its synthetic stand-in. The notebook prints `DATA SOURCE: SYNTHETIC STAND-IN (not real data)`.
- The image embeddings are made from the diagnostic slides by a CNN and can't be downloaded, so I couldn't build the file myself. Notebook 2 has a live UCSC Xena option for expression and clinical data, but the assignment starter doesn't include it, and it still needs the embeddings file (`data/brca_image_embeddings.csv`), which I also don't have.
- The stand-in has 950 patients with 800 genes, a 128-feature image embedding and 4 clinical fields (age, stage, subtype, node status). 616 patients have imaging, so the matched cohort is 616.
- The numbers are illustrative, not real TCGA results. For staging in particular, the stand-in assigns stage at random and doesn't link it to the expression or imaging data, so I expected the models to score near chance (AUC around 0.5).

Report: `Nicholas Adrogue — BIOT 6900 Module 11.pdf`. The scoreboard figure and result tables are in `images/` (`module11_scoreboard.png`, `module11_scoreboard.csv`, `module11_subgroups.csv`, `module11_missing_modality.csv`).

Pipeline: built the matched cohort (patients with all three modalities), split it 70/30 (431 train, 185 test), reduced expression to 40 PCs and imaging to 24 PCs with scaling and PCA fit on the training split only, then compared each modality alone with late, early and joint fusion.

Key results:
- As expected, every strategy scored near chance: genomics 0.563, imaging 0.495, clinical 0.550, late 0.558, early 0.438, joint 0.469. With 185 test patients, all of these are within normal random variation around 0.5, which is also consistent with no leakage.
- By PAM50 subtype, LumB was the weakest group (AUC 0.302, n=44). Basal (n=35) and Her2 (n=30) were too small to trust.
- When imaging was removed, late fusion went from 0.558 to 0.568 and early fusion (imaging filled with the training mean) from 0.438 to 0.520. Imaging carried no stage signal here, so removing it removed noise.

### Module 12
Disease: Alzheimer's disease (MCI → dementia conversion). Notebook: `BIOT6900_Module12_Graded_ClinicalTrials.ipynb`. It needs `pip install lifelines requests` and a network connection for the registry pull (it falls back to `ctgov_cache.csv`).

- The patient cohort (Parts A–D) is SYNTHETIC, generated in the notebook (seed 1386377), because no AD time-to-event cohort was available. The ClinicalTrials.gov landscape (Parts E–F) is REAL, pulled for "Alzheimer Disease".
- Everything ran. The only step not tested is the treatment-by-marker interaction (Part C), because the synthetic cohort has no treatment arm, so I argued prognostic vs predictive from the biology.

Report: `Nicholas Adrogue — BIOT 6900 Module 12.pdf`. Figures and tables are in `images/` (`module12_*`).
