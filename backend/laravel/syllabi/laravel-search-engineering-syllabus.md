---
title: "Laravel Search Engineering Syllabus"
description: "A ten-week advanced curriculum on building production search and discovery systems with Laravel, covering index architecture, Scout and custom engine drivers, relevance tuning, faceting and geo search, zero-downtime reindexing, multi-tenant permission-aware search, autocomplete, hybrid vector retrieval, and search quality analytics."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Laravel Search Engineering Syllabus

## Overview

Search is the feature users judge most harshly and the one CRUD applications get most wrong. The default Laravel answer — `WHERE title LIKE '%term%'` — is a full table scan with no notion of relevance, and it degrades into a guessing game the moment a catalogue passes a few thousand rows or a query contains a typo. Real search is a second datastore with its own schema, its own write path through queues, its own ranking theory, and its own failure modes. This syllabus treats it as a system to be engineered rather than a plugin to be installed.

The ten-week curriculum sits on top of what Laravel already provides — Scout as the indexing and querying orchestration layer, queues and Horizon as the write path, Eloquent as the source of truth — and goes deep into the engines underneath: Meilisearch and Typesense for developer-friendly relevance, OpenSearch for cluster-scale log and document search, PostgreSQL full-text search when a second datastore is not justified, and vector indexes for semantic retrieval. Relevance is taught as a measurable property: judgement sets, precision at k, normalised discounted cumulative gain, click-through analysis, and A/B tests against a ranking change, not opinion.

The course assumes the reader already builds Laravel applications confidently (the repository's development, advanced, and e-commerce syllabi are the right background). It is deliberately honest about the cost of search: denormalised index documents drift, queued indexing lags behind writes, permission filters can leak documents if they are applied in the wrong layer, and a reindex against a live index can take production down if it is not blue-green. Learners will encounter every one of those failure modes in labs before they meet them in production.

Each module is one week of theory plus a hands-on lab that extends the same running project: a multi-tenant marketplace search platform over products, sellers, and orders. By the final week the project must survive a reindex under load, a hostile permission probe, a typo-heavy query set, and a relevance regression suite.

## Curriculum

### Module 1: Search Problem Framing and Index Architecture (Week 1)

- **Why databases stop being enough**
  - What `LIKE '%term%'` actually does: sequential scan, leading-wildcard index bypass, no ranking, no typo tolerance
  - When PostgreSQL full-text search (`tsvector`, GIN indexes, `websearch_to_tsquery`) genuinely wins over a second datastore — and when it does not
  - Match the engine to the workload: product discovery, log search, document search, chat message search, geographic search
- **How an inverted index works**
  - Documents, terms, postings lists, term frequencies, and positional data
  - Analysis chains: character filters, tokenisers, stemming, stop words, and why an analyser mismatch between index time and query time breaks recall
  - Lexical scoring (BM25) versus vector similarity — two retrieval models with different failure modes
- **Engine landscape and decision matrix**
  - Meilisearch and Typesense: typo tolerant by default, sortable and filterable attributes, faceting built into the query response
  - OpenSearch and Elasticsearch: index templates, mappings, multi-shard clusters, and the operational cost that comes with them
  - PostgreSQL `tsvector` plus `pgvector`, and the hybrid option that keeps one datastore
- **Hands-on Lab**: Benchmark `LIKE`, PostgreSQL full-text, and Meilisearch on the same 50,000-row product table with a fixed query set; record latency, recall, and result quality in a short written decision memo

### Module 2: Scout Foundations and the Write Path (Week 2)

- **Scout as an orchestration layer, not an engine**
  - The `Searchable` trait, `toSearchableArray()`, and what actually gets serialised into an index document
  - Index naming per environment (`products_dev`, `products_prod`), prefix configuration, and avoiding shared-index surprises
  - `searchable()`, `unsearchable()`, `makeSearchable()` and when model events fire them automatically
- **Denormalisation is the design decision**
  - Flattening relations into the index document (category names, variant counts, seller rating) versus hydrating from the database on read
  - Stale index documents: which fields are safe to denormalise and which must be filtered at query time
  - Soft deletes, publish states, and visibility flags — removing documents from the index rather than filtering them out
- **Queued indexing and reliability**
  - `queue: true` versus synchronous indexing, and the latency budget that decides between them
  - Dedicated search queue connection and Horizon supervisor so a reindex cannot starve order jobs
  - Retries, backoff, dead-letter handling, and a reconciliation job that re-queues documents whose `updated_at` is newer than the index timestamp
- **Hands-on Lab**: Index the marketplace catalogue through Scout with a queued write path, add a per-tenant index prefix, and write a reconciliation command that reports drift between Eloquent and the engine

### Module 3: Index Schema and Relevance Fundamentals (Week 3)

- **Explicit index settings**
  - Searchable attributes and their priority order; display-only fields and the cost of searching everything
  - Filterable attributes, sortable attributes, and the indexing memory price of each
  - Ranking rules as an ordered pipeline: words, typo, proximity, attribute, sort, exactness — and how reordering changes results
- **Typo tolerance and text analysis tuning**
  - `minWordSizeForTypos`, one-typo versus two-typo behaviour, and forbidden-word rules for SKUs, model numbers, and brand names
  - Synonyms, stop words, and case sensitivity for locale-specific quirks (Indonesian affixes, pluralisation, diacritics)
  - Attribute weighting: title versus description versus tags, and why boosting description often hurts precision
- **Measuring relevance instead of debating it**
  - Building a judgement set: 30 to 50 queries with graded expected results
  - Precision at k, recall, and nDCG computed against the judgement set through a Laravel artisan command
  - Regression testing a ranking change: the scorecard must be stored and compared, not read off a screen
- **Hands-on Lab**: Author the index settings for the catalogue, build a 40-query judgement set from real search logs, and produce a baseline scorecard before tuning a single ranking rule

### Module 4: Filtering, Facets, and Structured Search (Week 4)

- **Filter expressions without string injection**
  - Scout's `where()` clauses versus raw engine filters; allowlisting user-supplied facet keys and values
  - Combining structured constraints with full-text search in one request, and the fallback when a user submits an empty query
  - Range filters, numeric facets, and date windows for "new this week" and price bands
- **Facets as a product feature**
  - `facetsDistribution` and `facetStats` in the Scoped Search response; disjunctive facets where a facet's counts reflect every active filter except its own
  - Selected facet state in the query string, URL-restorable filters, and pagination that preserves them
  - High-cardinality facet traps: tag explosions, numeric-ID facets, and precomputed buckets
- **Geo and sortable search**
  - Geopoint indexing, radius and bounding-box filters, and "nearest seller" ranking with a distance tie-breaker
  - Sorting by price, rating, and freshness without breaking relevance — and the multi-attribute sort rules engines permit
  - Cursor pagination for infinite scroll versus offset pagination limits in search engines
- **Hands-on Lab**: Ship a faceted product search endpoint with price bands, geo radius, and disjunctive facet counts, then write feature tests that assert facet counts change correctly as filters are applied

### Module 5: Indexing Pipelines at Scale (Week 5)

- **Throughput and batching**
  - `scout:import` memory profile; `chunkById` over `chunk` for stable pagination during large imports
  - Batch size, engine payload limits, and how to expose progress without a 30-minute silent command
  - Restricting the document source: `makeAllSearchableUsing()` eager loads and column pruning to avoid hydrating a million full models
- **Zero-downtime reindexing**
  - The blue-green pattern: build `products_v2` alongside `products_v1`, validate counts and scores, then swap
  - Alias or index-swap mechanics per engine (Meilisearch swap indexes, OpenSearch aliases), and the cutover checklist
  - Reversible rollback: keeping the previous index warm until the new one has served traffic for a full business cycle
- **Partial and event-driven reindexing**
  - Reindexing a document when a related model changes (category renamed, seller suspended) via observers and batched jobs
  - Backfill strategies for newly added searchable fields, and per-tenant reindex commands
  - Deadline guards: index jobs that exceed a time budget must fail loudly instead of blocking the queue
- **Hands-on Lab**: Perform a full reindex of a 500,000-document index under live traffic with an alias swap, capture before-and-after counts, and roll back deliberately to prove the path works

### Module 6: Multi-Model and Multi-Tenant Search (Week 6)

- **Unified search across models**
  - Searching products, sellers, and orders in a single response: per-model Searchable classes versus a dedicated search document table
  - Merging heterogeneous result sets — normalising scores, preserving model identity, and ordering mixed types meaningfully
  - Hydrating results without N+1 queries: `query()` with eager loads, resource transformers, and deferred counts
- **Tenant isolation in a shared engine**
  - One index with a mandatory tenant filter versus one index per tenant — memory, reindex cost, and blast radius trade-offs
  - Enforcing the tenant filter at the query builder layer, never trusting a client-supplied filter
  - Cross-tenant leakage tests: automated checks that every searchable model returns zero foreign documents under a forged tenant identifier
- **Permission-aware search (security trimming)**
  - Encoding access control into the index (owner id, role list, visibility enum) and filtering by the authenticated principal on every query
  - The reindex-on-permission-change problem: role changes and shared-resource grants that must update documents asynchronously
  - Documents that must never enter the index (drafts, archived records, soft-deleted rows) — enforce at the `shouldBeSearchable()` level
- **Hands-on Lab**: Build unified search over three models with tenant scoping and role-based trimming, then attempt to break it with a forged tenant id, a stale role, and an archived record

### Module 7: Autocomplete, Suggestions, and Query Understanding (Week 7)

- **Search-as-you-type**
  - Prefix matching versus completion tokens; why full-text search on every keystroke is the wrong default
  - Debounce, cancellation, and a minimum query length on the client; abortable HTTP requests and stale-response discarding
  - Latency budget for suggestions: p95 under 50ms, and what that implies for index size and filtering
- **Suggestions beyond the index**
  - Popular queries and top-result suggestions recorded from real traffic, with a nightly aggregation job
  - Query expansion and synonym injection for zero-result queries; spelling correction and "did you mean" from near-matches
  - Zero-result logging as the cheapest relevance feedback loop available — cluster it weekly and turn the top clusters into synonyms or catalogue gaps
- **Query understanding**
  - Intent classification for navigational versus exploratory queries (an exact SKU jumps straight to the product page)
  - Query rewriting: stripping units, normalising prices and dimensions, handling mixed-language queries
  - Guardrails against abusive query patterns: very long queries, wildcard-only strings, and script-injection attempts passed to the engine
- **Hands-on Lab**: Implement a debounced autocomplete endpoint with popular-query suggestions, log zero-result searches, and ship a weekly report that names the top five catalogue gaps

### Module 8: Semantic and Hybrid Retrieval (Week 8)

- **Embeddings as a retrieval primitive**
  - Chunking strategies for long documents, embedding provider abstraction behind an interface, and batching with cost awareness
  - Storing vectors in PostgreSQL with `pgvector`, or in Meilisearch and OpenSearch where vector search is native
  - Approximate nearest neighbour indexes: HNSW parameters, recall-versus-latency trade-offs, and when a flat scan is fine
- **Hybrid search and reranking**
  - Combining lexical and vector results with reciprocal rank fusion, and weighting the two arms per query class
  - Reranking top candidates and the latency cost of a second model call
  - Embedding freshness: re-embedding when source text changes, and a drift check that compares stored vectors with current content
- **Failure modes and cost control**
  - Provider outage fallback: lexical search alone must stay functional when the embedding API is unavailable
  - Caching embeddings by content hash, deduplicating identical chunks, and setting hard monthly spend ceilings
  - Whether semantic search is justified at all for a given feature — the evaluation must show a measurable gain over tuned lexical search
- **Hands-on Lab**: Add hybrid retrieval to a document search feature, evaluate it against the Module 3 judgement set, and keep it only if nDCG improves without breaking the latency budget

### Module 9: Search Quality Operations and Experimentation (Week 9)

- **Traffic analytics as a feedback loop**
  - Event schema for search interactions: query, result set, clicked document, position, dwell time, and conversion
  - Click models and position bias — why raw CTR flatters rank-one results and how to compare rankers fairly
  - Dashboards for zero-result rate, click-through by query cluster, and latency percentiles, computed from an aggregated event table rather than raw rows
- **Experiments that survive scrutiny**
  - A/B testing a ranking change with sticky assignment and a pre-declared primary metric
  - Guardrail metrics: search latency, zero-result rate, and downstream conversion must not regress while relevance improves
  - Sequential mistakes to avoid: peeking at early results, underpowered samples, and changing two things at once
- **Continuous relevance assurance**
  - Golden query suites run in CI against a staging index; failures block deployment of ranking changes
  - Alerting on index lag (newest indexed `updated_at` versus database), index document counts, and engine memory pressure
  - A monthly relevance review ritual with a written changelog of settings, synonym additions, and score deltas
- **Hands-on Lab**: Instrument click tracking, build a zero-result and latency dashboard, and run a simulated A/B test over recorded query traffic with a written readout

### Module 10: Production Operations, Resilience, and Capstone Kickoff (Week 10)

- **Operating the engine**
  - Sizing and persistence for single-node Meilisearch or Typesense versus an OpenSearch cluster; memory versus disk-backed storage
  - Snapshots, backup schedules, and a restore drill that proves the index can be rebuilt from the database even if backups are unusable
  - Upgrades and migrations: reading release notes for breaking ranking or settings changes, and staging the upgrade against the judgement set
- **Resilience and graceful degradation**
  - The search outage playbook: circuit breaker around engine calls, fallback to PostgreSQL full-text or cached results, and a user-visible degraded state
  - Timeouts, retries with jitter, and preventing a slow engine from exhausting PHP workers
  - Scoped API keys per environment and per service, least-privilege admin keys, and network isolation of the engine
- **Observability and cost**
  - Query latency, index lag, import duration, error rates by endpoint, and queue depth as first-class metrics
  - Capacity planning from index size growth, and a review of whether the second datastore still earns its operational cost
- **Capstone kickoff**
  - Capstone specification walkthrough, team formation, and the delivery checklist mapped back to Modules 1 to 9
- **Hands-on Lab**: Run a restore drill, trip the circuit breaker deliberately to verify the fallback path, and present a production readiness review for the running search platform

## Final Project

Learners build and ship a **multi-tenant marketplace search platform** on Laravel that serves three models — products, sellers, and orders — through a single unified search API.

The platform must include an explicitly configured index schema with ranking rules and synonyms, a queued indexing pipeline with reconciliation, a zero-downtime blue-green reindex performed against a live index, tenant-scoped and permission-trimmed results proven by leakage tests, faceted and geo-filtered product discovery with disjunctive facet counts, a debounced autocomplete endpoint backed by popular-query suggestions, and a hybrid retrieval arm added only after demonstrating a measurable nDCG gain over the tuned lexical baseline.

Operationally the project must expose latency, index lag, and zero-result dashboards, run a golden-query relevance suite in CI, and include a written runbook covering a full index restore and a search-outage fallback drill. The project is deployed to a production-like environment and defended in a recorded walkthrough.

## Assessment Criteria

- **Assignments**: Weekly labs are graded on correctness under adversarial conditions (forged tenant ids, stale roles, replayed imports), evidence of measurement (scorecards, before-and-after counts, latency figures), and operational hygiene (queued indexing, bounded batch sizes, least-privilege keys). A lab that reports "results look better" without a judgement-set scorecard does not pass.
- **Final Project**: Evaluated on unified result relevance against an instructor-held query set, tenant isolation and permission trimming proven by tests, reindex downtime measured as zero, fallback behaviour during a forced engine outage, dashboards and alert rules that actually fire in a drill, and the clarity of the runbook and architecture defence.
- **Peer Review**: Each learner audits one classmate's search platform against the leakage and outage checklist and files structured findings, graded on accuracy and actionability.

## References

- [Laravel Scout documentation](https://laravel.com/docs/scout) — indexing, custom engines, and queued indexing
- [Meilisearch documentation](https://www.meilisearch.com/docs) — ranking rules, filterable attributes, facets, and vector search
- [Typesense documentation](https://typesense.org/docs/) — typo tolerance, geo search, and cluster operations
- [OpenSearch documentation](https://opensearch.org/docs/latest/) — mappings, analyzers, aliases, and k-NN search
- [PostgreSQL full-text search](https://www.postgresql.org/docs/current/textsearch.html) — `tsvector`, ranking functions, and GIN indexes
- [pgvector](https://github.com/pgvector/pgvector) — vector storage and HNSW indexing in PostgreSQL
- [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html) — relevance theory, BM25, and analysis chains
- [Reciprocal Rank Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf) — the original RRF paper for hybrid result merging
- [Laravel Horizon documentation](https://laravel.com/docs/horizon) — supervising the search indexing queue
