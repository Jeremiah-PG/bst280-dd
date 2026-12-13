# Public data used by the SOX2 deep dive (section IV of the proposal)

Every file in this folder was fetched on 2026-12-13 by the Claude Science plugin's service calls
(JASPAR, UCSC Genome Browser, Ensembl, Human Protein Atlas, InterPro, cBioPortal, GTEx Portal, Europe PMC).
`analysis/scripts/06_sox2_deep_dive.R` reads them; it fetches nothing itself, so the script re-runs offline.
Coordinates are GRCh38 / hg38. UCSC tables keep UCSC's 0-based, half-open `chromStart`; Ensembl files are 1-based.

| File | Source | What it holds |
|---|---|---|
| `ensembl_SOX2_record.json` | Ensembl REST (GRCh38) | SOX2 gene record: ENSG00000181449, chr3:181,711,925-181,714,436, + strand, 1 transcript ENST00000325404.3 |
| `SOX2_gene+-50kb_GRCh38.fa` | Ensembl REST | 102,512 bp of chr3 (the gene ±50 kb), the sequence the motif scan runs on |
| `windows_hg38.csv` | computed from the record | the three windows: promoter (TSS −1 kb/+500 bp), gene ±50 kb, gene ±2 Mb, in 1-based and UCSC coordinates |
| `ensembl_genes_gene+-2Mb.csv` | Ensembl REST | 109 genes overlapping the ±2 Mb overview window, with biotype and coordinates |
| `ensembl_regulatory_build_gene+-50kb.csv` | Ensembl Regulatory Build | 33 features in the ±50 kb window: 18 enhancers, 10 CTCF binding sites, 5 promoters |
| `ucsc_encodeCcreCombined_gene+-50kb.csv` | UCSC `encodeCcreCombined` | 99 ENCODE cCREs (63 distal and 30 proximal enhancer-like, 5 promoter-like, 1 CTCF-only) |
| `ucsc_geneHancerRegElementsDoubleElite_gene+-50kb.csv` | UCSC GeneHancer (double elite) | 3 regulatory elements in the ±50 kb window |
| `ucsc_geneHancerInteractionsDoubleElite_gene+-2Mb.csv` | UCSC GeneHancer (double elite) | 87 element-gene interactions in ±2 Mb; 3 name SOX2 as the target gene |
| `ucsc_phastConsElements100way_gene+-50kb.csv` | UCSC phastCons (100 vertebrates) | 901 conserved elements |
| `ucsc_phyloP100way_promoter.csv` | UCSC phyloP (100 vertebrates) | per-base conservation over the promoter window (1,501 bases, mean 1.28) |
| `ucsc_cpgIslandExt_gene+-50kb.csv` | UCSC CpG islands | 4 islands; one covers the SOX2 TSS |
| `ucsc_knownGene_gene+-50kb.csv` | UCSC knownGene | 124 transcript models in the ±50 kb window |
| `ucsc_rmsk_gene+-50kb.csv` | UCSC RepeatMasker | 148 repeats covering 26.6% of the window (54 SINE, 41 simple, 29 LINE, 11 DNA, 10 low-complexity, 3 LTR) |
| `ucsc_encRegTfbsClustered_gene+-50kb.csv` | UCSC ENCODE TF ChIP-seq clusters | 356 clusters of 105 factors; 43 clusters of 34 factors over the promoter. SOX2 itself is not among them |
| `ucsc_jaspar2024_promoter.csv` | UCSC `jaspar2024` track | 6,674 predicted sites in the promoter window, for the comparison with this scan |
| `jaspar_matrices_for_regulators.csv` | JASPAR (release 11, 2026 API) | which of the 10 predicted regulators has a matrix: 3 CORE (IRF1 MA0050.4, FOXD2 MA0847.4, ZNF418 MA1980.1) and 2 UNVALIDATED (ZNF879 UN1262.1, ZNF182 UN0597.1); the other 5 have none |
| `jaspar_pfms_for_regulators.csv` | JASPAR | the position frequency matrices behind those 5, as the counts the scan uses |
| `hpa_SOX2_full_record.json` | Human Protein Atlas (release 25 or later) | SOX2's Atlas record: nucleoplasm (reliability Enhanced), cancer-enhanced with LUSC among its two highest cancers, unprognostic in both TCGA LUAD and LUSC |
| `interpro_SOX2_P48431_domains.csv` | InterPro (+ Pfam, CDD) | domains on UniProt P48431 (317 aa): HMG box 40–110 (IPR009071, PF00505) and SOX TF region 110–200 (IPR022097, PF12336) |
| `cbioportal_SOX2_summary.csv` | cBioPortal | per-study counts for TCGA PanCancer Atlas LUSC and LUAD (Cell 2018) |
| `cbioportal_SOX2_cna_mrna_per_sample.csv` | cBioPortal | per-tumour GISTIC copy-number call and RNA-seq V2 RSEM for SOX2 |
| `cbioportal_SOX2_mutations.csv` | cBioPortal | the 4 SOX2 missense mutations across both cohorts (M45L, R53S, K124R in LUSC; G144R in LUAD) |
| `gtex_v8_SOX2_tissue_summary.csv`, `gtex_v8_SOX2_per_sample_tpm.csv.gz` | GTEx Portal, release v8 | SOX2 TPM in each of 54 normal tissues, 17,382 samples |

## Attribution and terms

- JASPAR is CC BY 4.0 and asks for attribution; matrices are cited by their versioned IDs above.
- UCSC Genome Browser tracks carry the terms of the source each track's long label names (ENCODE, GeneHancer, RepeatMasker, phastCons/phyloP).
  GeneHancer is licensed for academic use through the UCSC browser.
- The Human Protein Atlas licenses the copyrightable parts of its database under CC BY 4.0; third-party data within it may add terms.
- InterPro and Pfam data are CC0; the CDD entry keeps NCBI's terms.
- cBioPortal data are ODbL-1.0, except where a study's own metadata adds terms. Both studies are TCGA, Cell 2018.
- GTEx's licence, on its portal, prescribes an attribution statement wherever GTEx results are shown; take the current wording from the portal.
- Europe PMC abstracts (used only to verify the papers in `06_sox2_literature.md`) keep their publishers' copyright.

## Not fetched

The NCBI Gene record (Gene ID 6657) was read in the browser rather than saved here; `06_sox2_literature.md` records its contents.
No clinical variable (stage, sex, age, survival) was used anywhere in this deep dive.
