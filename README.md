# Project Title: ProtAlign-C: Alignment-Embedding Fusion for Remote-Homolog Retrieval under ESM-2 Embedding Compression

## Group Members

- Mahmudul Islam Bhuiyan (2026-1-96-003)
- Samanta Ghosh (2025-3-96-007)
- Mayisha Hossain Bhuiyan (2026-2-96-020)
- Fahim Shahriar (2026-1-96-022)

## Project Resources

- [Overleaf Project](https://www.overleaf.com/project/6b27a16f935f0bdad3af6f9a/share#ae041a30dd7c7229f67c0395b7848ebe35e39d1355ab184a)
- [GitHub Repository](https://github.com/YildirimMahmud/CSE526-Mini-project)
- **Dataset:** [UniProtKB/Swiss-Prot](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/) (release 2026_04; reviewed entries, single-Pfam subset of 11,993 proteins from 300 families)
- [Google Drive Project Folder](https://drive.google.com/drive/folders/106I6rXWJozlZWjKOclj7sdZ-FRL7u5jv?usp=drive_link)
- [Related Research Papers Folder](https://drive.google.com/drive/folders/1rhUhQKQQHZ7V-tTj-01ieBYo9pUI_uyB?usp=drive_link)

## Individual Contributions

- **Mahmudul Islam Bhuiyan:** Conceptualization, Methodology, Data Collection, Data Preprocessing, Algorithm Implementation, Experimentation, and folder organization
- **Samanta Ghosh:** Literature Review, Methodology, Visualization, Validation, Writing - Original Draft, and Project Coordination
- **Mayisha Hossain Bhuiyan:** Visualization (presentation), Formal Analysis, Validation, Writing - Review and Editing, and Project Coordination
- **Fahim Shahriar:** Software Development, Formal Analysis, and Project Coordination

## Reproducibility

### Required Software and Libraries

- **Platform used for all reported results:** Kaggle notebook, Python 3.13, NVIDIA Tesla T4 GPU, Internet enabled
- **Pre-installed on Kaggle:** NumPy, pandas, scikit-learn, SciPy, Matplotlib, Requests, tqdm, PyTorch 2.11.0+cu130, Transformers
- **Installed by the notebook (Cell 0):** Biopython and FAISS-CPU
- **DIAMOND v2.2.9:** Downloaded automatically from the official GitHub release as `diamond-linux64.tar.gz`
- **Pretrained models downloaded from Hugging Face:**
  - `facebook/esm2_t12_35M_UR50D` (480 dimensions)
  - `facebook/esm2_t6_8M_UR50D` (320 dimensions)
- Exact package versions for every run are saved in `outputs/manifest.json`

### Installation Instructions

#### Kaggle

1. Open a new Kaggle Notebook.
2. Select **File > Import Notebook** and upload `protalign_c_full.ipynb`.
3. Enable **Internet** and select the **T4 GPU** accelerator.
4. No manual installation is required.

#### Local Linux x86-64

This setup is optional; it is CPU-only and slower than the Kaggle setup. Outside Kaggle, files are written to `./work`:

```bash
pip install numpy pandas scikit-learn scipy matplotlib requests tqdm torch transformers biopython faiss-cpu
```

### Instructions to Execute the Code

1. Open `protalign_c_full.ipynb` and run Cells 0-12 in order, or use **Run All**. The reported run took approximately 67 minutes on a Kaggle T4.
2. No manual data download is required.
   - Cell 1 streams reviewed Swiss-Prot entries with sequence lengths from 100-600 and Pfam cross-references from the UniProt REST API.
   - It keeps proteins with exactly one Pfam family, only the 20 standard amino acids, and unique sequences.
   - It samples 300 families with at most 50 proteins per family using seed 42.
   - Cell 2 creates family-aware train/validation/test splits of 40/20/40.
3. Notebook cell map:
   - **0:** Setup and manifest
   - **1:** Data
   - **2:** Family-aware splits
   - **3:** Smith-Waterman alignment and unit tests
   - **4:** DIAMOND all-vs-all search on validation and test sets
   - **5:** ESM-2 35M embeddings
   - **6:** Evaluation engine
   - **7:** Baselines on validation
   - **8:** Compression grid (PCA, RP, SQ8, and PQ)
   - **9:** Fusion
   - **10:** Design ablations and ESM-2 8M embeddings
   - **11:** Five seeds, bootstrap confidence intervals, and frozen configuration
   - **12:** Final test run
4. Cell 12 appears twice: once as a plain version and once as a progress-bar version. Run only one version. The test split is evaluated once, and `TEST_RUN_DONE.json` prevents a second run. To rerun the test, delete the lock file.

### Instructions to Reproduce the Results

- **Seeds:** 42 for sampling, splitting, and tie-breaking; 42-46 for random projection and product quantization
- **Confidence intervals:** Family-level bootstrap with 2,000 resamples
- All design choices and fusion weights are selected on the validation split in Cell 11 and saved to `outputs/frozen_config.json`. Its SHA-256 digest is recorded in `manifest.json`.
- The test run in Cell 12 reads only `outputs/frozen_config.json`.

### Reproduction Outputs

The following files are written to `/kaggle/working/outputs/`:

- `test_final.csv`: Main test results
- `test_rules.csv`: Fusion-rule comparison
- `test_model_comparison.csv`: ESM-2 8M versus 35M comparison
- `fig_test_final.png`: Final test result figure
- `val_final.csv`: Main validation results
- `val_rules.csv`: Validation fusion-rule comparison
- `val_model_comparison.csv`: Validation ESM-2 8M versus 35M comparison

### Expected Results

- 11,993 proteins from 300 families
- Train: 120 families / 4,727 proteins
- Validation: 60 families / 2,530 proteins
- Test: 120 families / 4,736 proteins
- DIAMOND-only test MAP: 0.872
- Best fused test MAP: 0.951 (ESM-2 8M, uncompressed)
- ESM-2 8M with 40-byte PQ fusion: test MAP 0.942
- ESM-2 35M with 40-byte PQ fusion: test MAP 0.929

The reported results use UniProt release 2026_04 (4 November 2026). The REST endpoint serves the current release, so later runs may produce different counts and slightly different metrics. Compare `proteins_fasta_sha256` in `manifest.json` with the original run.
