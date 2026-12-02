# 03 - Architecture

## 1. Architectural goals

1. **Graph integrity above all:** the data is the product; the system must make it hard to publish bad edges.
2. **Fast reads, slow writes:** reads are 99% of traffic; the published graph is small and cacheable.
3. **Grounded AI:** AI components are behind a boundary that can only read the published graph.
4. **Simple to operate:** a small team can run it; start as a modular monolith.

## 2. System context

```
                      +---------------------+
   Visitors  -------> |   Paraloom Web     |  (Next.js, CDN-cached)
   Students           +----------+----------+
   Engineers                     |
                                 v
   3rd-party apps --------> +----+-----------------+
   (API / embeds)           |   Paraloom API      |
                            |  (modular monolith)  |
                            +----+------+-----+----+
                                 |      |     |
                    +------------+  +---+--+  +-----------+
                    |               |      |              |
              +-----v----+   +------v--+ +-v---------+ +--v--------+
              | PostgreSQL|  | Graph   | | Vector    | | LLM / Embed|
              | (truth)   |  | engine  | | index     | | provider   |
              +-----+-----+  +---------+ +-----------+ +------------+
                    |
              +-----v--------+
              | Editorial    |   Editors / Reviewers
              | back office  | <-------------------
              +--------------+
```

## 3. Logical components

| Component | Responsibility |
|---|---|
| **Web app** | Graph UI, concept pages, bridge/router/learning-path screens, PWA offline snapshot |
| **API gateway layer** | Routing, auth, rate limiting, request validation, OpenAPI contract |
| **Catalog module** | CRUD and read queries for concepts, domains, references, formulas |
| **Relation module** | Relation CRUD, validation rules, rigor and principle tagging |
| **Graph module** | In-memory graph projection; neighbors, bridges, learning paths |
| **Router module** | Problem text -> embedding -> retrieval -> toolkit assembly |
| **Explain module** | Calls the LLM with retrieved hops only; returns labeled summary |
| **Editorial module** | Drafts, reviews, four-eyes approval, versioning, audit log |
| **Publisher** | Validates, snapshots, and publishes a new data version |
| **Search module** | Full-text (Postgres) + semantic (pgvector) hybrid search |
| **Auth module** | Sessions, roles, API keys |

Modules communicate via in-process interfaces; boundaries are enforced so any module can later become a service.

## 4. Key design decision: draft vs. published graph

Two separate states of the data:

- **Working set (Postgres):** all drafts, reviews, history. Editors work here.
- **Published snapshot:** immutable, versioned (`data_version`), produced by the Publisher. Public reads, the graph module, and the vector index all use *only* the snapshot.

```
Editors -> Postgres (draft) -> [Validators] -> Publisher -> Snapshot vN
                                                              |
                         +------------------------------------+------------+
                         v                         v                       v
                 Graph module (RAM)        Vector index rebuild      /snapshot (PWA)
```

Benefits: consistent reads, easy rollback (point to vN-1), simple caching (cache key includes `data_version`).

## 5. Graph engine choice

| Option | Pros | Cons | Use when |
|---|---|---|---|
| **In-memory adjacency lists loaded from snapshot** (recommended v1) | Very fast BFS/Dijkstra, no extra infra, easy tests | Reload on publish; memory bound | Graph under a few hundred thousand edges |
| Postgres recursive CTEs | One datastore | Slower for deep traversals and scoring | Prototype |
| Neo4j | Rich graph queries, tooling | Extra system to run and keep in sync | Graph grows large or analytics-heavy |

Decision: **in-memory projection per API instance, rebuilt on each new snapshot.** Neo4j is an optional later add-on for research analytics; it is not on the critical path.

## 6. Data flows

### 6.1 Bridge request

1. Client calls `GET /bridges?from=A&to=B`.
2. API validates slugs, checks cache key `(data_version, from, to, filters)`.
3. Graph module runs K-shortest-paths (Yen's algorithm) with the path cost function.
4. Hops are enriched with relation explanations from the snapshot.
5. Response is cached and returned.

### 6.2 Problem routing

1. Client sends `POST /route` with problem text.
2. Router normalizes text, computes an embedding.
3. Vector search retrieves top-K `ProblemTemplate`s and top-K `Concept`s.
4. Candidate concepts are expanded one hop in the graph to include prerequisites.
5. Ranker combines vector similarity, domain match, and graph centrality; groups into toolkits.
6. Explain module sends *only the retrieved toolkit data* to the LLM to write a short summary; output is validated to ensure it references only included concept slugs.
7. Response returns toolkits plus summary with a `generated: true` label.

### 6.3 Publish

1. Reviewer clicks Publish on a change set.
2. Validators run (see NFR-8): orphan edges, self-loops, missing explanations, rigor rule violations, duplicate edges, unreachable published concepts.
3. Publisher writes an immutable snapshot (JSON + checksums) to object storage and increments `data_version`.
4. API instances are notified, reload the graph, and the embedding job refreshes vectors for changed concepts.
5. CDN caches are invalidated by version key.

## 7. Deployment view

```
CDN  ---->  Web (static + SSR)  ---->  API (N stateless instances)
                                          |-- Postgres (primary + read replica)
                                          |-- Object storage (snapshots)
                                          |-- Vector index (pgvector in Postgres)
                                          |-- Queue (publish, embedding jobs)
                                          '-- LLM/embedding provider (HTTPS)
```

- Containers on any orchestrator or a simple PaaS; environments: local (docker compose), staging, production.
- Infrastructure defined as code; secrets in a secrets manager.

## 8. Security architecture

| Concern | Control |
|---|---|
| AuthN | Magic link / OAuth; short-lived sessions; API keys hashed at rest |
| AuthZ | Role-based; editorial actions require `editor`/`reviewer`; four-eyes enforced in the service layer, not only the UI |
| Input | Schema validation on every endpoint; router text length limits |
| LLM safety | Prompt isolation; user text delimited and treated as data; outputs validated against retrieved slugs; no tool access for the LLM |
| Abuse | Rate limiting per IP/key; request size caps; bot protection on `/route` |
| Data | Backups with tested restore; audit log append-only |
| Supply chain | Dependency scanning, lockfiles, signed builds |

## 9. Observability

- **Logs:** structured JSON with request id.
- **Metrics:** latency per endpoint, cache hit rate, snapshot version, router relevance (from feedback), search zero-result rate.
- **Tracing:** end-to-end for `/route` (embedding, retrieval, LLM time).
- **Quality dashboard:** edges flagged by users, edges per rigor level, concepts without applications.

## 10. Scalability and resilience

- Stateless API instances scale horizontally; each holds the graph in memory (small).
- Graph snapshot served from CDN lets the front end work even if the API is degraded (NFR-3).
- If the LLM provider fails, `/route` returns toolkits without the summary.
- Queue-based publishing keeps editorial load off read paths.

## 11. Technology decisions (ADR summary)

| # | Decision | Reason |
|---|---|---|
| ADR-1 | Modular monolith, not microservices | Small team; boundaries kept clean for later split |
| ADR-2 | PostgreSQL as source of truth, pgvector for semantic search | One store to operate; good enough at this scale |
| ADR-3 | In-memory graph from immutable snapshots | Speed, simplicity, easy rollback |
| ADR-4 | TypeScript end to end (Python only if the router needs it) | Shared types between API and UI |
| ADR-5 | KaTeX for math rendering | Fast, no external fonts runtime dependency |
| ADR-6 | LLM only paraphrases retrieved data | Prevents invented mathematical relations |
| ADR-7 | PWA with offline snapshot | Low bandwidth and unreliable connectivity |
