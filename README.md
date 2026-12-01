# bixverse-data

Example data sets for the bixverse vignettes and examples, served as GitHub
release assets. Mirrors what used to sit on Zenodo, which was slow and
intermittently unreachable.

The `download_*()` helpers in bixverse (R) and bixverse-rs (Python) resolve
against a pinned tag, currently `v1.0.0`. Do not move or retag a release, add a
new one.

## Data sources

| File(s) | Contents | Format | Original source | PMID | Helper |
|---|---|---|---|---|---|
| `pbmc3k_filtered_gene_bc_matrices.tar.gz` | PBMC 3k, filtered | 10x mtx trio (tar.gz) | 10x Genomics | - | `download_pbmc3k()` |
| `pmbc-8k.tar.gz` | PBMC 8k | 10x mtx trio (tar.gz) | 10x Genomics | - | `download_pbmc8k()` |
| `pbmc_batches.tar.gz` | PBMC 3k and PBMC 4k as two batches | h5ad x2 (tar.gz) | 10x Genomics | - | `download_pbmc_batches()` |
| `10k_Human_PBMC_TotalSeqB.h5` | PBMC 10k, RNA plus TotalSeq-B ADT | 10x h5 | 10x Genomics | - | `download_pbmc_totalseq_data()` |
| `sc5p_v2_hs_PBMC_1k_raw_feature_bc_matrix.h5` | PBMC 1k 5' v2, unfiltered (empty droplets included) | 10x h5 | 10x Genomics | - | `download_pbmc_1k_5p()` |
| `demuxlet_PBMCs.tar.gz` | Lupus PBMCs with demuxlet singlet/doublet calls | 10x mtx trio + TSV (tar.gz) | Kang et al., Nat Biotechnol, 2018; packaged by Wolock et al., Cell Syst, 2019 for the [Scrublet demuxlet example](https://github.com/swolock/scrublet/blob/master/examples/demuxlet_example.ipynb) | [29227470](https://pubmed.ncbi.nlm.nih.gov/29227470/), [30954476](https://pubmed.ncbi.nlm.nih.gov/30954476/) | `download_demuxlet_pbmc()` |
| `kang18_8vs8.qs2`, `kang18_8vs8.h5ad.gz` | Lupus PBMCs, control vs IFN-beta, 8 donors | SingleCellExperiment (qs2), h5ad (gz) | Kang et al., Nat Biotechnol, 2018 (GSE96583, via `muscData`) | [29227470](https://pubmed.ncbi.nlm.nih.gov/29227470/) | `download_kang_pbmc()` |
| `cd34_multiome_rna.h5ad.gz` | CD34+ multiome, RNA part | h5ad (gz) | Persad et al., Nat Biotechnol, 2023 (SEACells) | [36973557](https://pubmed.ncbi.nlm.nih.gov/36973557/) | `download_cd34_data()` |
| `marrow_sample_scseq_counts.h5ad.gz` | Bone marrow CD34+ | h5ad (gz) | Setty et al., Nat Biotechnol, 2019 (Palantir) | [30899105](https://pubmed.ncbi.nlm.nih.gov/30899105/) | `download_marrow_cd34()` |
| `dialogue_uc.h5ad.gz` | Ulcerative colitis subset, 5,374 cells, 30 donors, TPM/10 linearised | h5ad (gz) | Smillie et al., Cell, 2019; Jerby-Arnon and Regev, Nat Biotechnol, 2022 (DIALOGUE) | [31348891](https://pubmed.ncbi.nlm.nih.gov/31348891/), [35513526](https://pubmed.ncbi.nlm.nih.gov/35513526/) | `download_dialogue_uc()` |
| `thymus_ageing_droplet.qs2`, `thymus_ageing_droplet.h5ad.gz` | Mouse ageing thymus, droplet, ~69k TECs, three ages | SingleCellExperiment (qs2), h5ad (gz) | Baran-Gale et al., eLife, 2020 (via `MouseThymusAgeing`) | [32840480](https://pubmed.ncbi.nlm.nih.gov/32840480/) | `download_thymus_ageing()` |
| `pbmc_unsorted_3k_filtered_feature_bc_matrix.h5`, `pbmc_unsorted_3k_atac_fragments.tsv.gz`, `pbmc_unsorted_3k_atac_fragments.tsv.gz.tbi`, `pbmc_unsorted_3k_atac_peaks.bed`, `pbmc_unsorted_3k_cells.txt` | PBMC 3k multiome (unsorted), GEX + ATAC | 10x h5, fragments TSV (bgzip + tabix), BED, TXT | 10x Genomics | - | - |
| `gencode.v32.primary_assembly.annotation.gtf.gz` | Human gene annotation, GENCODE v32 | GTF (gz) | GENCODE | [30357393](https://pubmed.ncbi.nlm.nih.gov/30357393/) | - |

The `.h5ad.gz` twins of the qs2 files are for the Python side. Preparation
scripts live in `data-raw/` of the bixverse repo.
