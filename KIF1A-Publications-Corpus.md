---
type: source-summary
up: "[[KIF1A-Associated-Neurological-Disorder]]"
created: "2026-08-17"
timestamp: "2026-08-17T16:31:11Z"
---

# KIF1A Publications Corpus

The raw literature corpus backing this wiki's KIF1A pages: 249 publication records at `raw sources/publications_kif1a.json`, spanning 1975–2026.

## Provenance

- **File**: `raw sources/publications_kif1a.json` (immutable raw source — read, never modify)
- **Record count**: 249
- **Aggregated from**: PubMed (223 records), Web of Science (163), Google Scholar (88) — records overlap across sources
- **Review status**: 0 records flagged `needs_review`; 0 flagged `corpus_excluded`
- **Per-record fields**: title, authors, publication_year, journal_source, abstract, doi, pubmed_id, keywords, `diseases` (disease-code tags), `sources`, and a `claude_enrichment` block (LLM-assigned notes/confidence from prior corpus curation, not verified by this wiki)

## Disease tagging caveat

Every record in the corpus is tagged with the single coarse label `diseases: [{"name": "KIF1A-associated neurological disorder", "code": "KIF1A"}]` — the corpus does **not** pre-classify records by which of the four confirmed KIF1A-associated diseases (see [KIF1A-Associated-Neurological-Disorder](KIF1A-Associated-Neurological-Disorder)) a given paper covers. Subtype attribution in this wiki's subtype pages was done by keyword search over title + abstract (e.g. "spastic paraplegia", "NESCAV", "HSN2"/"hereditary sensory"), then manual reading of matched abstracts — not by trusting the corpus's `diseases` field.

## Keyword-match counts (title + abstract, first-ingest pass)

| Pattern | Matches | Subtype page |
|---|---:|---|
| `spastic paraplegia`, `SPG30` | 73 | [Spastic Paraplegia 30A](Spastic-Paraplegia-30A), [Spastic Paraplegia 30B](Spastic-Paraplegia-30B) |
| `NESCAV`, `MRD9`, `intellectual disabilit*`, `mental retardation` | 35 | [NESCAV Syndrome](NESCAV-Syndrome) |
| `hereditary sensory`, `HSN2`/`HSAN2` | 20 | [Hereditary Sensory Neuropathy 2C](Hereditary-Sensory-Neuropathy-2C) |
| `KIF1A` / `KAND` (general) | 213 | [KIF1A-Associated Neurological Disorder](KIF1A-Associated-Neurological-Disorder) |

These counts are keyword hits, not disease-exclusive buckets — many records (especially broad KAND reviews and genotype-phenotype cohort studies) match more than one pattern because they cover multiple phenotypes in the same paper.

## Key records surfaced in this ingest

| PMID | Year | Title | Journal |
|---|---:|---|---|
| 41941559 | — | KIF1A-Related Neurodevelopmental Disorder (GeneReviews) | — |
| 21820098 | 2011 | KIF1A, an axonal transporter of synaptic vesicles, is mutated in hereditary sensory and autonomic neuropathy type 2 | Am J Hum Genet |
| 22258533 | 2012 | KIF1A missense mutations in SPG30, an autosomal recessive spastic paraplegia | Eur J Hum Genet |
| 25585697 | 2015 | Dominant transmission of de novo KIF1A motor domain variant underlying pure spastic paraplegia | Eur J Hum Genet |
| 26125038 | 2015 | De novo mutations in KIF1A cause progressive encephalopathy and brain atrophy | Ann Clin Transl Neurol |
| 37239332 | 2023 | Expanding the Knowledge of KIF1A-Dependent Disorders to a Group of Polish Patients | Genes |
| 37259299 | 2023 | KIF1A-Associated Neurological Disorder: An Overview of a Rare Mutational Disease | Pharmaceuticals |
| 32737135 | 2021 | Heterozygous KIF1A variants underlie a wide spectrum of neurodevelopmental and neurodegenerative disorders | J Med Genet |
| 41310149 | 2025 | KIF1A-associated neurological disorders: therapeutic opportunities and challenges | Eur J Hum Genet |
| 42130092 | 2026 | FTLD-TDP-43 With Motor Neuron Disease Pathology in an Autopsied Patient With Spastic Paraplegia-30B | Neuropathol Appl Neurobiol |

This is a first-ingest slice, not a full read of all 249 records. Later ingest passes should draw further subtype-specific and variant-specific claims from the remaining unreviewed records.

See also: [KIF1A-Associated Neurological Disorder](KIF1A-Associated-Neurological-Disorder), [Spastic Paraplegia 30A](Spastic-Paraplegia-30A), [Spastic Paraplegia 30B](Spastic-Paraplegia-30B), [NESCAV Syndrome](NESCAV-Syndrome), [Hereditary Sensory Neuropathy 2C](Hereditary-Sensory-Neuropathy-2C)
