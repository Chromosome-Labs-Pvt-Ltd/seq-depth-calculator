# Sequencing Depth Calculator

A single-file, dependency-free web app that estimates how many **million reads** (and how much data in **Gb**) you need for a standard NGS analysis, based on the sequencing technology, analysis type, read chemistry, and organism/genome size.

## Features

- **Platforms:** Illumina (short-read), Oxford Nanopore, PacBio HiFi
- **Analyses:** WGS (germline / somatic / low-pass), WES, de novo genome assembly, bulk RNA-seq (DGE & isoform), de novo transcriptome assembly, scRNA/snRNA-seq, small RNA, ChIP-seq (TF & broad), ATAC-seq, CUT&RUN/CUT&Tag, 16S/ITS amplicon, shotgun metagenomics (profiling & assembly)
- **Organism presets** with editable genome size + custom entry (exome capture target auto-fills for WES)
- **Library-prep-aware RNA-seq depth:** bulk RNA-seq lets you pick mRNA/poly(A)-selected (coding only), total RNA/rRNA-depleted (includes lncRNA & pre-mRNA, needs ~1.5–2× more reads), or 3′/QuantSeq tag counting
- **Organism/transcriptome-complexity scaling for RNA-seq:** a class selector (bacteria/archaea, simple eukaryote, invertebrate, vertebrate/mammalian, plant/polyploid, non-model/de novo) scales the recommended reads by a multiplier — built for service labs handling many organism types. Flags the poly(A)-selection mismatch for prokaryotes.
- **Niche-aware microbiome depth:** for 16S/ITS and shotgun metagenomics, a sample-environment selector (gut, oral, skin, vaginal, respiratory, host-dominated tissue, soil, rhizosphere, freshwater, marine, wastewater, etc.) sets the recommended depth, since diversity and host-DNA load vary hugely between niches
- Coverage-driven, read-count, and per-cell calculation modes with sensible **editable defaults**
- Outputs per-sample and whole-project reads and Gb; long-read platforms are reported in Gb
- Recommended ranges shown for every analysis (Illumina guidelines, ENCODE, 10x Genomics, GATK best practices)

## Hosting on GitHub Pages

1. Create a new GitHub repo (e.g. `seq-depth-calculator`).
2. Add `index.html` to the repo root and push.
3. Repo **Settings → Pages → Build and deployment**: set **Source = Deploy from a branch**, **Branch = main**, folder `/ (root)`, then Save.
4. Your app goes live at `https://<username>.github.io/seq-depth-calculator/` within a minute or two.

No build step, no dependencies — it's pure HTML/CSS/JS in one file.

## Disclaimer

Estimates use community-standard recommendations and should be treated as starting points. Always confirm against your core facility's guidance and your specific study design (multiplexing, expected duplication, on-target rate, etc.).
