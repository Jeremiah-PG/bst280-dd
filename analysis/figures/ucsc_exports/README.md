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

## Final export and its annotated sections (14 Dec 2026)

`10_ucsc_gene_50kb_final.pdf` is the finished view: all 7 custom tracks visible, `SOX2_+5.26` present,
UNVALIDATED motifs and RepeatMasker left on but the view readable. From it,
`scripts/08_ucsc_sections.py` cuts six annotated section images, `10_ucsc_section_A..F_*.png`:

| Section | Tracks it covers | What it shows |
|---|---|---|
| A Your expression data | BST280 LUSC and LUAD log2FC | SOX2 the only coloured gene: +5.26 LUSC, +1.93 LUAD; neighbours n.t. |
| B Predicted-regulator motifs | motifs CORE, motifs UNVALIDATED | 111 CORE hits (IRF1 46, FOXD2 44, ZNF418 21); 674 UNVALIDATED (ZNF182 518, ZNF879 156); only 2 promoter hits, both UNVALIDATED |
| C Real ChIP-seq binding | UniBind SOX2, UniBind partners | SOX2's 39 self-binding sites, 13 within 5 kb of the TSS; partners ELF3 13, GRHL2 7, KLF5 6, TP63 6 |
| D Windows and genes | BST280 windows, GENCODE V50 | the promoter and +-50 kb boxes; SOX2 inside a SOX2-OT intron |
| E Regulatory elements | ENCODE4 and ENCODE3 cCREs, Layered H3K27Ac | 99 cCREs (63 enhD, 30 enhP, 5 prom, 1 CTCF); prom elements at -12.7, -12.3, -10.7 kb, -267 bp, +3.2 kb |
| F Conservation and repeats | Conservation, Multiz, RepeatMasker | repeats cover 26.5% of the window, which is why B's UNVALIDATED hits are discounted |

Section boundaries are UCSC's own track-title positions read from the PDF's text layer, and the genomic
axis is fitted on the PDF's tick labels then anchored to the drawn promoter box, so the SOX2 TSS marker
lands within a pixel of where UCSC drew it. The browser image itself is never redrawn or recoloured;
every annotation sits in the left margin. All counts come from the committed result files.

Still to export for the presentation: the gene +-50 kb and promoter windows with
motifs CORE, UniBind SOX2 and UniBind partners set to `dense`, motifs UNVALIDATED and RepeatMasker
hidden, one of the two cCRE registries hidden, and Multiz Alignments hidden inside the Conservation
composite.
