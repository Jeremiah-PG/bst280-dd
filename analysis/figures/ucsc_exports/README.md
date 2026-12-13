# Live UCSC Genome Browser exports (hg38)

Exported by hand from genome.ucsc.edu after uploading `analysis/results/06_sox2_ucsc_custom_tracks.txt`
under My Data > Custom Tracks. UCSC answers automated requests with a Cloudflare human check, so these
could not be captured from a script; the same underlying data is drawn in R in
`../06_sox2_locus_50kb.png` and `../06_sox2_locus_promoter.png`.

The custom tracks are this project's own (LUSC and LUAD log2FC from limma, JASPAR motif hits for the
predicted regulators) plus UniBind Robust ChIP-seq sites; the rest are UCSC's own tracks (GENCODE,
ENCODE cCREs, Layered H3K27Ac, Conservation, RepeatMasker).

| File | Window | State |
|---|---|---|
| `09_ucsc_overview_2Mb_no_custom_tracks.pdf` | gene +-2 Mb | superseded: custom tracks were hidden; too dense to read at slide size (674 GENCODE items filtered) |
| `09_ucsc_promoter_no_custom_tracks.pdf` | promoter, -1 kb/+500 bp | superseded: custom tracks hidden. Still shows the sharp phyloP rise at the TSS and H3K27Ac in H1 embryonic stem cells |
| `09_ucsc_gene_50kb_no_LUSC_track.pdf` | gene +-50 kb | superseded: custom tracks visible but the LUSC log2FC track was hidden, so only `SOX2_+1.93` (LUAD) is labelled |
| `09_ucsc_gene_50kb_draft1.jpg` | gene +-50 kb | all 7 custom tracks visible, `SOX2_+5.26` present. Every track is in `full`, so each of the 111 motif hits and 39 UniBind sites carries its own label: unreadable at slide size |

Still to export for the presentation: the gene +-50 kb and promoter windows with
motifs CORE, UniBind SOX2 and UniBind partners set to `dense`, motifs UNVALIDATED and RepeatMasker
hidden, one of the two cCRE registries hidden, and Multiz Alignments hidden inside the Conservation
composite.
