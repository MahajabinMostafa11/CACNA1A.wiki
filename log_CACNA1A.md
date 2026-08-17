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
