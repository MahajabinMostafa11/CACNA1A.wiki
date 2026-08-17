---
type: index
up: "[[Home_CACNA1A]]"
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
