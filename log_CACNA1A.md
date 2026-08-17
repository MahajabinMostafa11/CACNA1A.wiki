---
type: index
up: "[[Home_CACNA1A]]"
timestamp: "2026-08-17T02:04:20-04:00"
---

# Log — CACNA1A

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] update | MONDO ontology support
- by: Mahajabin Mostafa via claude-code
- Added mondo: as a YAML list on Home_CACNA1A.md, one entry per CACNA1A-associated disease (episodic ataxia type 2, spinocerebellar ataxia type 6, DEE42, familial hemiplegic migraine type 1)
- SCHEMA_CACNA1A.md: added created: to Required Fields, documented mondo: cardinality rules (list on Home, single id on condition pages) and modified: semantics, updated Ingest checklist
- KG pipeline (scripts/kg/local-context.jsonld + build-graph.py merge) now resolves mondo: values to real MONDO_ purl.obolibrary.org IRIs

## [2026-08-17] ingest | First ingest — CACNA1A conditions from publications corpus
- by: Mahajabin Mostafa via claude-code
- Read raw sources/publications_cacna1a.json (2,556 publication records, 1968-2026, PubMed/Web of Science/Google Scholar) and keyword-matched titles/abstracts to the four CACNA1A-associated conditions
- Created Publications-Corpus-CACNA1A.md (source-summary) documenting corpus provenance and per-condition record counts
- Created CACNA1A.md (concept) as the gene/channel parent page, plus four condition entity pages each with a single mondo: id: Episodic-Ataxia-Type-2.md (MONDO:0007163, 648 records), Spinocerebellar-Ataxia-Type-6.md (MONDO:0008457, 750 records), Developmental-and-Epileptic-Encephalopathy-42.md (MONDO:0014917, 37 records), Familial-Hemiplegic-Migraine-Type-1.md (MONDO:0020756, 567 records)
- Updated index_CACNA1A.md with Overview/Conditions/Sources sections and Home_CACNA1A.md's Categories section with the new Conditions category

## [2026-08-17] lint | First lint pass
- by: Mahajabin Mostafa via claude-code
- Fixed 2 reciprocity violations: Developmental-and-Epileptic-Encephalopathy-42.md now links back to Familial-Hemiplegic-Migraine-Type-1 and Spinocerebellar-Ataxia-Type-6, which had one-way links into it
- Added Edge-Types.md to index_CACNA1A.md's Reference section (existed but wasn't catalogued)
- Promoted CAG-Repeat-Expansion to its own concept page (previously discussed inline on both Episodic-Ataxia-Type-2.md and Spinocerebellar-Ataxia-Type-6.md without a home page); cross-linked from CACNA1A.md, Episodic-Ataxia-Type-2.md, Spinocerebellar-Ataxia-Type-6.md, Publications-Corpus-CACNA1A.md, and added to index_CACNA1A.md
- Verified via scripts/wiki-reciprocity.py: 0 violations after fixes (was 2 across 6 pages before this pass)
- No orphans, dead links, stale claims, missing frontmatter, or untyped pages found

## [2026-08-17] ingest | Thematic pages for the unmatched literature bucket
- by: Mahajabin Mostafa via claude-code
- Fixed a classification bug in the original condition matcher (missed plural forms — "encephalopathies", "ataxias" — and parenthesised "Ca(V)2.1" notation); recovered 19 records into the condition buckets. Updated counts: EA2 648->652, SCA6 750->764, DEE42 37->48, FHM1 unchanged at 567
- The DEE42 fix surfaced two significant papers (Chung/Kuzniecky et al. 2016, AJHG, 261 citations; Pepin et al. 2019, Epilepsia, 90 citations) showing DEE42 can be gain-of-function as well as loss-of-function — corrected Developmental-and-Epileptic-Encephalopathy-42.md's mechanism framing and CACNA1A.md's mechanism table accordingly, since the prior text was stated too narrowly
- Classified the remaining 830 unmatched records into channel biophysics (467), differential-diagnosis/clinical-overlap (111), exploratory genetic associations (45), and a residual 207 left unclassified
- Created CACNA1A-Channel-Biophysics.md (concept) for the biophysics theme and CACNA1A-Related-Conditions-and-Differential-Diagnosis.md (concept) for the differential-diagnosis and exploratory-association themes; cross-linked from CACNA1A.md, Episodic-Ataxia-Type-2.md, Familial-Hemiplegic-Migraine-Type-1.md, Spinocerebellar-Ataxia-Type-6.md, and Publications-Corpus-CACNA1A.md
- Flagged a data-quality caveat on Publications-Corpus-CACNA1A.md: manual spot-check of the residual 207 found at least two records with no plausible CACNA1A relevance (a climate-modeling paper, an organic-chemistry synthesis paper), both still tagged `diseases: CACNA1A` in the raw corpus — likely corpus-assembly false positives, not genuine CACNA1A literature
- Added a Research Topics category to index_CACNA1A.md and Home_CACNA1A.md
- Verified via scripts/wiki-reciprocity.py: 0 violations (9 content pages). Rebuilt the KG (scripts/kg/build-graph.sh): 15 files processed, mondo: still resolves to 5 correct MONDO IRIs

## [2026-08-17] ingest | Hand-classified the residual 207
- by: Mahajabin Mostafa via claude-code
- Manually read all 207 titles/abstracts in the residual bucket (automated keyword matching couldn't sort it further) and sorted into: genetic-testing/diagnostic-yield studies (~65), confirmed off-target corpus noise (~59), general non-CACNA1A-specific channel biophysics (~28), CACNA1A genotype-phenotype studies and case reports (~26), broader polyglutamine/CAG-repeat context (~12), and 19p13 deletion syndromes / Malan syndrome (9) — counts are manual and approximate, ~7 records didn't fit any bucket cleanly
- Created CACNA1A-Genotype-Phenotype-and-Case-Reports.md (concept, ~26 records): cross-condition genotype-phenotype cohorts, symptom-specific/treatment studies (gait analysis, N-acetyl-leucine), and atypical presentations that don't center on one of the four named conditions
- Added "19p13 deletion syndromes (Malan syndrome)" and "Genetic testing and diagnostic-yield studies" subsections to CACNA1A-Related-Conditions-and-Differential-Diagnosis.md; added "Broader polyglutamine-disease context" section to CAG-Repeat-Expansion.md; noted the general-biophysics subset on CACNA1A-Channel-Biophysics.md
- Cross-linked the new page and subsections from CACNA1A.md, Developmental-and-Epileptic-Encephalopathy-42.md, Episodic-Ataxia-Type-2.md, Familial-Hemiplegic-Migraine-Type-1.md, Spinocerebellar-Ataxia-Type-6.md, and CACNA1A-Channel-Biophysics.md
- Expanded the data-quality caveat on Publications-Corpus-CACNA1A.md with the fuller noise list (cattle/pig/horse GWAS, cancer methylation panels, crucian-carp cardiac study, etc. — up from the initial "at least two" spot-check)
- Verified via scripts/wiki-reciprocity.py: 0 violations (10 content pages). Rebuilt the KG: 16 files processed, mondo: still resolves to 5 correct MONDO IRIs

## [2026-08-17] lint | Second lint pass
- by: Mahajabin Mostafa via claude-code
- Found Home_CACNA1A.md's Categories section was missing mirrors for two top-level index_CACNA1A.md categories (Sources, Reference) that had existed since earlier ingests without ever being mirrored to Home; added both, per SCHEMA's "Home mirrors the Index's top-level categories" rule
- Promoted the Malan syndrome subsection out of CACNA1A-Related-Conditions-and-Differential-Diagnosis.md into its own page, Malan-Syndrome.md (concept, 9 records), with a comparison of how the same CACNA1A-haploinsufficiency mechanism produces different phenotypes depending on whether NFIX is co-deleted
- Cross-linked Malan-Syndrome.md from CACNA1A-Related-Conditions-and-Differential-Diagnosis.md, Developmental-and-Epileptic-Encephalopathy-42.md, and Publications-Corpus-CACNA1A.md; added a DEE42 -> Related-Conditions back-link that had gone missing during the edit
- No orphans, dead links (beyond the two known cross-repo/documentation exceptions), missing frontmatter, or untyped pages found
- Verified via scripts/wiki-reciprocity.py: 0 violations (11 content pages). Rebuilt the KG: 17 files processed, mondo: still resolves to 5 correct MONDO IRIs

## [2026-08-17] update | Migrated modified: to timestamp: (OKF-conformant)
- by: Mahajabin Mostafa via claude-code
- Replaced the `modified:` frontmatter field with `timestamp:` (ISO 8601 UTC datetime), matching Google Cloud's Open Knowledge Format spec; `created:` is untouched everywhere
- Backfilled `timestamp:` on all 16 frontmatter-bearing pages using each file's real last-commit datetime (`git log -1 --format=%aI`), not today's date
- Updated `scripts/kg/local-context.jsonld`: `timestamp:` now maps to `dcterms:date` (`xsd:dateTime`), replacing the `modified:` → `dcterms:modified` mapping
- Updated SCHEMA_CACNA1A.md (Required Fields, Provenance Timestamps section, Ingest checklist step 3) and `wiki/init-wiki.sh` (Home/Index/Log/SCHEMA create-mode heredocs) so new pages stamp `timestamp:` going forward
- Verified via `scripts/kg/build-graph.sh --wiki wiki/CACNA1A.wiki --stats`: 16 `dcterms:date "..."^^xsd:dateTime` triples emitted correctly; zero `modified`/`dcterms:modified` references remain in the build output
