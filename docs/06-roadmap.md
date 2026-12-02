# 06 - Roadmap

Phased, outcome-based, with **no calendar dates**. A phase ends when its exit criteria are met, not when time runs out. Effort is expressed in relative size (S / M / L).

## Phase 0 - Foundations

**Goal:** a trustworthy data model and a seed graph.

| Work item | Size |
|---|---|
| Finalize data model and relation vocabulary | S |
| Extract concepts and relations from the source document into `seed/taxonomy.json` | M |
| Write reviewer guidelines (what counts as theorem / established / folklore / analogy) | S |
| Build validators and the seed loader | M |
| Set up repository, CI, local docker compose | S |

**Exit criteria**
- Seed graph loads, passes all validators.
- At least 80 concepts and 150 relations reviewed by two people.
- All five meta-principles represented by at least 3 dual/analogy pairs each.

## Phase 1 - Core read experience (MVP)

**Goal:** people can explore and find bridges.

| Work item | Size |
|---|---|
| Public API: concepts, neighbors, bridges, domains | M |
| Graph module with Yen K-shortest paths and cost function | M |
| Web: Explore graph + list view, Concept page | L |
| Web: Bridge Finder with shareable URLs | M |
| Search (full text + trigram) | S |
| Basic design system, light/dark, accessibility baseline | M |

**Exit criteria**
- A new user can find a bridge between any two seeded concepts and understand each hop.
- Performance and accessibility NFR targets met on the seed graph.
- Ten external testers complete a guided task without help.

## Phase 2 - Intelligence layer

**Goal:** answer "which math do I need for my problem?"

| Work item | Size |
|---|---|
| Embedding pipeline and vector index | M |
| Problem templates (curated examples) per domain | M |
| Problem Router with toolkit ranking | L |
| Grounded explanation with slug validation and fallback | M |
| Feedback capture and router quality dashboard | S |
| Golden test set and relevance tracking | S |

**Exit criteria**
- Router precision@3 meets the agreed threshold on the golden set.
- Zero accepted outputs in adversarial testing that reference concepts outside retrieved data.
- Low-confidence state works and is understandable.

## Phase 3 - Learning and duality

**Goal:** guide learners and showcase the unifying principles.

| Work item | Size |
|---|---|
| Learning Paths (topological ordering, known-set pruning) | M |
| Duality Lens and Principles gallery | M |
| Formula Cards with KaTeX and embeds | M |
| Progress tracking (local first, account optional) | S |

**Exit criteria**
- Learning paths verified against a set of expert-authored reference curricula.
- Every dual pair has a "preserved / exchanged" explanation.

## Phase 4 - Editorial platform and accounts

**Goal:** the graph can grow safely beyond the core team.

| Work item | Size |
|---|---|
| Editorial back office: drafts, diff view, four-eyes approval | L |
| Versioned snapshots, publish pipeline, rollback | M |
| Roles, audit log, report-an-issue flow | M |
| Bulk import with validation report | S |

**Exit criteria**
- An external contributor can propose a concept, a reviewer can approve it, and it appears in the public graph without developer involvement.
- Rollback to the previous data version tested.

## Phase 5 - Ecosystem and reach

**Goal:** Paraloom is a platform others build on.

| Work item | Size |
|---|---|
| API keys, tiers, usage dashboards | M |
| OpenAPI docs site and SDK for TypeScript and Python | M |
| Embeds / oEmbed for concept and formula cards | S |
| PWA offline snapshot | M |
| Localization: Amharic first, then others | M |
| IDE / chat-tool integration (query bridges from a code editor or assistant) | M |

**Exit criteria**
- At least a handful of third-party integrations in real use.
- Offline mode works for core exploration.
- Amharic UI complete and reviewed by native speakers.

## Phase 6 - Depth and research features (optional / demand-driven)

- Graph analytics: community detection, "surprising bridges" discovery, centrality views.
- Optional Neo4j mirror for research queries.
- Connections to formal libraries and proof assistants (link concepts to formalized statements).
- Educator tools: custom courses built from paths, class dashboards.
- Community-curated "problem recipes" with reviewed solutions.

## Cross-cutting tracks (run through all phases)

| Track | Continuous activities |
|---|---|
| Content quality | Review backlog, edge audits, rigor re-evaluation |
| Security and privacy | Dependency scanning, threat model refresh, privacy review of router data |
| Accessibility | Automated and manual audits each phase |
| Observability | Dashboards, alerting, SLO review |
| Documentation | Keep spec, API docs, and guidelines in sync |

## Dependencies and sequencing

```
Phase 0 ──> Phase 1 ──> Phase 2 ──┐
                 │                ├──> Phase 4 ──> Phase 5 ──> Phase 6
                 └──> Phase 3 ────┘
```

- Phase 2 and Phase 3 can run in parallel after Phase 1.
- Phase 4 needs the data model stable (end of Phase 1) but benefits from Phase 2 feedback data.

## Key risks per phase

| Phase | Main risk | Response |
|---|---|---|
| 0 | Reviewer disagreement on rigor | Written guidelines plus tie-breaker role |
| 1 | Graph visualization becomes unreadable | Focus-based exploration, depth limits, list view |
| 2 | Router gives confident wrong answers | Low-confidence state, golden-set gates, visible links to graph |
| 3 | Learning paths too long | Prune known concepts, difficulty-aware ordering |
| 4 | Contributor quality varies | Four-eyes rule and validators |
| 5 | API abuse | Rate limits, keys, monitoring |

## Release gating principle

No phase is released until its exit criteria and the cross-cutting checks (security, accessibility, data validators) pass.
