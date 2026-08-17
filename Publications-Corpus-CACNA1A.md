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
| Spinocerebellar ataxia type 6 (SCA6) | 750 | Largest bucket; overlaps with general polyglutamine-ataxia literature |
| Episodic ataxia type 2 (EA2) | 648 | 127 records overlap with the SCA6 bucket (papers discussing both allelic conditions together) |
| Familial hemiplegic migraine type 1 (FHM1) | 567 | Includes migraine-genetics and cortical-spreading-depression literature |
| Developmental and epileptic encephalopathy 42 (DEE42) | 37 | Much smaller — DEE42 was described far more recently than the other three conditions |
| Unmatched / general CACNA1A | 849 | Channel biophysics, general gene reviews, other phenotypes, or records too terse to keyword-match |

Counts overlap (a paper can discuss more than one condition) and were derived by regex matching on title + abstract text, not by a corpus-provided disease-subtype field — the underlying data only tags records at the gene level (`diseases: [{code: "CACNA1A"}]`).

## Foundational papers identified

The single most-cited record in the corpus is Ophoff et al. 1996 (*Cell*, 2054 citations), "Familial hemiplegic migraine and episodic ataxia type-2 are caused by mutations in the Ca2+ channel gene CACNL1A4" — the paper that first identified CACNA1A and established FHM1 and EA2 as allelic disorders. Zhuchenko et al. 1997 (1491 citations) established the CAG-repeat/SCA6 link the same year. DEE42 is the most recently characterized of the four: the earliest clearly DEE42-specific record in the corpus is Epi4K Consortium 2013 (*Nature*, exome study of epileptic encephalopathies) with condition-specific case series following from 2015 onward (Damaj/Riou et al. 2015; Reinson et al. 2016).

## See also

- [CACNA1A](CACNA1A) — the gene/channel this corpus is about
- [CAG-Repeat-Expansion](CAG-Repeat-Expansion) — mechanism distinguishing SCA6 (and some EA2 cases) from the rest
- [Episodic-Ataxia-Type-2](Episodic-Ataxia-Type-2)
- [Spinocerebellar-Ataxia-Type-6](Spinocerebellar-Ataxia-Type-6)
- [Developmental-and-Epileptic-Encephalopathy-42](Developmental-and-Epileptic-Encephalopathy-42)
- [Familial-Hemiplegic-Migraine-Type-1](Familial-Hemiplegic-Migraine-Type-1)
