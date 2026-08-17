---
type: source-summary
up: "[[CACNA1A]]"
created: "2026-08-17"
modified: "2026-08-17"
---

# Publications Corpus — CACNA1A

Summary of the raw literature corpus at `raw sources/publications_cacna1a.json`, the source material for the first wiki ingest.

## What it is

A collection of **2,556 publication records** matched to the CACNA1A disease code, assembled from three databases: PubMed (2,271 records), Web of Science (2,199), and Google Scholar (721), with substantial overlap (1,479 records matched in both WoS and PubMed; 541 matched across all sources considered "Matched"). Each record carries title, authors, year, journal, abstract, citation count, and a Claude-based enrichment pass (`claude_enrichment`) that classifies venue type and publication type. Records span publication years **1968–2026** (2026 entries are in-press/early-access). No record in the corpus is marked `corpus_excluded` or `needs_review`.

Most-represented journals include *Neurology*, *The Journal of Neuroscience*, *Journal of the Neurological Sciences*, *Journal of Neurology*, *Cerebellum*, *Cephalalgia*, and *Annals of Neurology* — consistent with the corpus's split across the neurology, headache, and cerebellar-ataxia literatures that CACNA1A spans.

## Condition coverage

Keyword-matching titles and abstracts against the four CACNA1A-associated conditions (see [CACNA1A](CACNA1A)) found uneven but real support for separate pages on each:

| Condition | Matched records | Notes |
|---|---|---|
| Spinocerebellar ataxia type 6 (SCA6) | 764 | Largest bucket; overlaps with general polyglutamine-ataxia literature |
| Episodic ataxia type 2 (EA2) | 652 | 127 records overlap with the SCA6 bucket (papers discussing both allelic conditions together) |
| Familial hemiplegic migraine type 1 (FHM1) | 567 | Includes migraine-genetics and cortical-spreading-depression literature |
| Developmental and epileptic encephalopathy 42 (DEE42) | 48 | Much smaller — DEE42 was described far more recently than the other three conditions |
| Unmatched / general CACNA1A | 830 | See breakdown below — not a single undifferentiated bucket |

Counts overlap (a paper can discuss more than one condition) and were derived by regex matching on title + abstract text, not by a corpus-provided disease-subtype field — the underlying data only tags records at the gene level (`diseases: [{code: "CACNA1A"}]`).

**Classification fix (2026-08-17):** the initial matcher used `\b...\b`-anchored singular phrases and missed plural forms — "encephalopathies" doesn't contain "encephalopathy" as a substring, and a trailing word boundary blocks a match right before a plural "s" (e.g. "ataxias"). Fixing this moved 19 records from unmatched into the condition buckets (DEE42 alone gained 11, including two highly-cited records: Chung/Kuzniecky et al. 2016, *AJHG*, 261 citations, and Pepin et al. 2019, *Epilepsia*, 90 citations — both incorporated into [Developmental-and-Epileptic-Encephalopathy-42](Developmental-and-Epileptic-Encephalopathy-42), which corrected that page's mechanism description). The counts above are post-fix.

### Breakdown of the unmatched 830

The unmatched bucket is not one undifferentiated pile — it splits into distinguishable themes, two of which now have their own pages:

| Theme | Records | Page |
|---|---|---|
| Channel biophysics, regulation, mouse models | 467 | [CACNA1A-Channel-Biophysics](CACNA1A-Channel-Biophysics) |
| Differential diagnosis / clinical look-alikes | 111 | [CACNA1A-Related-Conditions-and-Differential-Diagnosis](CACNA1A-Related-Conditions-and-Differential-Diagnosis) |
| Exploratory genetic associations (ASD, blood pressure, glaucoma, etc.) | 45 | [CACNA1A-Related-Conditions-and-Differential-Diagnosis](CACNA1A-Related-Conditions-and-Differential-Diagnosis) |
| Residual (207) — hand-classified below | 207 | see breakdown |

### Breakdown of the residual 207

Automated keyword matching couldn't sort this last group cleanly, so it was hand-classified by reading all 207 titles and abstracts (2026-08-17). Counts below are manual and approximate — a few records legitimately span two categories, and roughly 7 didn't fit any bucket cleanly enough to count confidently:

| Sub-theme | Records (approx.) | Where it went |
|---|---|---|
| Genetic-testing / NGS diagnostic-yield studies (CACNA1A as one gene in a screened panel) | ~65 | New subsection on [CACNA1A-Related-Conditions-and-Differential-Diagnosis](CACNA1A-Related-Conditions-and-Differential-Diagnosis) |
| Confirmed off-target / corpus noise (see below) | ~59 | Documented here, no page |
| General calcium/ion-channel biophysics (not CACNA1A-specific — other Cav/K channels) | ~28 | Folded into scope of [CACNA1A-Channel-Biophysics](CACNA1A-Channel-Biophysics) |
| CACNA1A genotype-phenotype studies and case reports (cross-condition or atypical) | ~26 | New page: [CACNA1A-Genotype-Phenotype-and-Case-Reports](CACNA1A-Genotype-Phenotype-and-Case-Reports) |
| Broader polyglutamine/CAG-repeat disease context | ~12 | Folded into [CAG-Repeat-Expansion](CAG-Repeat-Expansion) |
| 19p13 deletion syndromes (Malan syndrome: NFIX + CACNA1A co-deletion) | 9 | New subsection on [CACNA1A-Related-Conditions-and-Differential-Diagnosis](CACNA1A-Related-Conditions-and-Differential-Diagnosis) |

**Data-quality caveat, expanded:** the confirmed-noise group (~59 records, up from the "at least two" spotted in the first pass) spans several unrelated fields entirely — cattle and buffalo QTL/GWAS studies, Tibetan pig and horse-breed genomics, cancer DNA-methylation panels (bladder, breast, lung, ovarian, prostate), a South Korean agro-climate projection study, an organic-chemistry total-synthesis paper for the antibiotic negamycin, black-footed ferret sperm methylation, and crucian-carp cardiac electrophysiology, among others. All still carry `diseases: [{code: "CACNA1A"}]` in the raw data. The pattern is consistent with broad automated literature-mining that occasionally keys off an unrelated token (some are large multi-gene panels or GWAS tables where CACNA1A appears as one of thousands of genes, not a finding) rather than a deliberate CACNA1A search — these are false positives in corpus assembly, not genuine CACNA1A literature, and were not force-fit into any themed page.

## Foundational papers identified

The single most-cited record in the corpus is Ophoff et al. 1996 (*Cell*, 2054 citations), "Familial hemiplegic migraine and episodic ataxia type-2 are caused by mutations in the Ca2+ channel gene CACNL1A4" — the paper that first identified CACNA1A and established FHM1 and EA2 as allelic disorders. Zhuchenko et al. 1997 (1491 citations) established the CAG-repeat/SCA6 link the same year. DEE42 is the most recently characterized of the four: the earliest clearly DEE42-relevant record in the corpus is Epi4K Consortium 2013 (*Nature*, exome study of epileptic encephalopathies), with the first CACNA1A-specific statistical case made by Chung/Kuzniecky et al. 2016 (*AJHG*), followed by condition-specific case series and functional studies from 2015 onward (Damaj/Riou et al. 2015; Reinson et al. 2016; Pepin et al. 2019).

## See also

- [CACNA1A](CACNA1A) — the gene/channel this corpus is about
- [CAG-Repeat-Expansion](CAG-Repeat-Expansion) — mechanism distinguishing SCA6 (and some EA2 cases) from the rest
- [CACNA1A-Channel-Biophysics](CACNA1A-Channel-Biophysics) — largest theme in the unmatched bucket
- [CACNA1A-Related-Conditions-and-Differential-Diagnosis](CACNA1A-Related-Conditions-and-Differential-Diagnosis) — differential diagnosis, Malan syndrome, and diagnostic-yield studies
- [CACNA1A-Genotype-Phenotype-and-Case-Reports](CACNA1A-Genotype-Phenotype-and-Case-Reports) — cross-condition case reports from the residual 207
- [Episodic-Ataxia-Type-2](Episodic-Ataxia-Type-2)
- [Spinocerebellar-Ataxia-Type-6](Spinocerebellar-Ataxia-Type-6)
- [Developmental-and-Epileptic-Encephalopathy-42](Developmental-and-Epileptic-Encephalopathy-42)
- [Familial-Hemiplegic-Migraine-Type-1](Familial-Hemiplegic-Migraine-Type-1)
