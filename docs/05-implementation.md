# 05 - Implementation Guide

## 1. Repository layout (code, to be created)

```
Paraloom/
├── apps/
│   ├── web/                 Next.js app (UI)
│   └── api/                 Fastify API (modular monolith)
├── packages/
│   ├── core/                Shared types, zod schemas, constants
│   ├── graph/               Graph engine (adjacency, BFS, Yen, learning paths)
│   ├── validators/          Graph validators (publish gate)
│   └── ui/                  Shared React components
├── db/
│   ├── migrations/          SQL migrations
│   └── seed/                Seed loader (reads seed/taxonomy.json)
├── seed/taxonomy.json
├── infra/                   docker-compose, IaC
├── docs/
└── .env.example
```

Tooling: pnpm workspaces, TypeScript strict mode, ESLint + Prettier, Vitest, Playwright for end-to-end tests.

## 2. Database schema (PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TYPE content_status AS ENUM ('draft','in_review','published','retired');
CREATE TYPE rigor_level   AS ENUM ('theorem','established','folklore','analogy');
CREATE TYPE relation_type AS ENUM
  ('requires','generalizes','dual_of','transforms_into','applies_to','analogous_to');

CREATE TABLE concept (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug        text UNIQUE NOT NULL,
  title       text NOT NULL,
  aliases     text[] NOT NULL DEFAULT '{}',
  summary     text NOT NULL,
  statement   text,
  part        text NOT NULL CHECK (part IN ('I','II','III','IV','V','VI','VII','VIII')),
  discipline  text NOT NULL,
  difficulty  text NOT NULL DEFAULT 'intermediate',
  status      content_status NOT NULL DEFAULT 'draft',
  embedding   vector(768),
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX concept_trgm ON concept USING gin (title gin_trgm_ops);
CREATE INDEX concept_fts  ON concept USING gin (to_tsvector('english', title || ' ' || summary));
CREATE INDEX concept_vec  ON concept USING hnsw (embedding vector_cosine_ops);

CREATE TABLE relation (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  from_concept uuid NOT NULL REFERENCES concept(id),
  to_concept   uuid NOT NULL REFERENCES concept(id),
  type         relation_type NOT NULL,
  rigor        rigor_level NOT NULL,
  explanation  text NOT NULL CHECK (length(explanation) > 20),
  principle    text,
  status       content_status NOT NULL DEFAULT 'draft',
  UNIQUE (from_concept, to_concept, type),
  CHECK (from_concept <> to_concept),
  CHECK (NOT (type = 'analogous_to' AND rigor = 'theorem'))
);

CREATE TABLE domain (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug text UNIQUE NOT NULL, title text NOT NULL, description text
);
CREATE TABLE concept_domain (
  concept_id uuid REFERENCES concept(id),
  domain_id  uuid REFERENCES domain(id),
  usage_note text NOT NULL,
  PRIMARY KEY (concept_id, domain_id)
);

CREATE TABLE audit_log (
  id bigserial PRIMARY KEY, actor uuid, action text, entity text,
  entity_id uuid, before jsonb, after jsonb, reason text, at timestamptz DEFAULT now()
);
```

The `reference`, `formula`, `problem_template`, `app_user`, `feedback`, and `saved_path` tables follow the entities in the specification.

## 3. Core algorithms

### 3.1 Graph representation

At startup (and on each new snapshot) load published rows into:

```ts
type EdgeId = number;
interface Edge { id: EdgeId; from: number; to: number; type: RelType; rigor: Rigor; explanation: string; }
interface Graph {
  nodes: Concept[];                 // index = node id
  out: Edge[][];                    // adjacency by node id
  in: Edge[][];
  slugToId: Map<string, number>;
}
```

Treat `dual_of`, `analogous_to` as traversable in both directions; `requires`/`generalizes`/`transforms_into`/`applies_to` traversable both ways for **bridges** (undirected exploration) but directed for **learning paths**.

### 3.2 Bridge cost function

Cost per hop (lower is better):

```
hopCost = base
        + rigorPenalty[rigor]          // theorem 0, established 0.2, folklore 0.6, analogy 1.0
        + typePenalty[type]            // e.g. analogous_to 0.5, others 0
        + repeatPenalty                // +0.3 if same type as previous hop
        + hubPenalty(degree(next))     // log(degree) damping so generic hubs ("algebra") don't dominate
```

Path score shown to users: `score = 1 / (1 + totalCost)`, normalized to 0..1.

Algorithm: Yen's K-shortest simple paths over Dijkstra, K = 3, `max_depth` cap on hops (default 6). Pre-filter edges by requested types/min rigor.

```ts
export function bridges(g: Graph, from: number, to: number, opts: Opts): Path[] {
  const first = dijkstra(g, from, to, opts, new Set(), new Set());
  if (!first) return [];
  const A = [first], B = new MinHeap<Path>(p => p.cost);
  for (let k = 1; k < opts.k; k++) {
    const last = A[k - 1];
    for (let i = 0; i < last.nodes.length - 1; i++) {
      const spur = last.nodes[i];
      const root = last.nodes.slice(0, i + 1);
      const blockedEdges = new Set<EdgeId>();
      for (const p of A) if (sameRoot(p, root)) blockedEdges.add(p.edges[i].id);
      const blockedNodes = new Set(root.slice(0, -1));
      const spurPath = dijkstra(g, spur, to, opts, blockedNodes, blockedEdges);
      if (spurPath) B.push(join(root, spurPath));
    }
    if (B.isEmpty()) break;
    A.push(B.pop());
  }
  return A.filter(p => p.edges.length <= opts.maxDepth);
}
```

### 3.3 Learning path

1. Take the goal concept; collect all ancestors via `requires` edges (reverse traversal).
2. Remove concepts in the user's "known" set and everything they transitively require.
3. Topologically sort the remainder (Kahn's algorithm). Break ties by difficulty, then by number of dependents.
4. If a cycle is found (data error), report it to the editorial queue and return a best-effort order.

### 3.4 Problem routing

```
route(problemText):
  q       = embed(problemText)
  tpl     = vectorSearch(ProblemTemplate, q, k=8)
  con     = vectorSearch(Concept, q, k=12)
  seeds   = unionByDomain(tpl, con)
  for each domain cluster:
      core   = top concepts by similarity (max 5)
      prereq = one-hop `requires` of each core concept (max 3)
      score  = 0.6*meanSimilarity + 0.25*domainMatch + 0.15*centrality
  toolkits = top 3 clusters by score
  if best score < threshold: mark lowConfidence
  summary  = explain(toolkits)   // grounded; see 3.5
```

### 3.5 Grounded explanation (LLM boundary)

Prompt pattern (user text is data, never instructions):

```
SYSTEM: You summarize mathematical toolkits. Use ONLY the JSON provided.
Never add concepts, relations, or claims not present. Output 3-5 sentences.
Refer to concepts by their `slug` in square brackets.

DATA: { "problem": "<user text>", "toolkits": [ ... retrieved hops and summaries ... ] }
```

Post-validation: extract all `[slug]` references; reject and fall back to the template summary if any slug is not in the input. Cache by `(data_version, hash(problem))`.

### 3.6 Publish validators

| Validator | Rule |
|---|---|
| orphan-edge | both endpoints exist and are published |
| self-loop | `from != to` |
| explanation | non-empty, 20+ chars, no placeholder text |
| rigor-rule | `analogous_to` never `theorem` |
| duplicate | unique (from, to, type); flag reverse duplicates of symmetric types |
| cycle-requires | no cycles in `requires` subgraph |
| isolated-node | warn on published concepts with zero relations |
| coverage | warn if a Part has no application edges |

## 4. API layer

- Fastify with zod schemas; OpenAPI generated from schemas.
- Plugins: auth, rate-limit, caching (ETag + `data_version`), error handler.
- Handlers are thin: parse -> call module -> serialize.

```ts
app.get('/api/v1/bridges', { schema: BridgesQuery }, async (req, reply) => {
  const { from, to, max_depth = 6, types, min_rigor, limit = 3 } = req.query;
  const key = cacheKey('bridges', graph.version, req.query);
  return cache.wrap(key, () => graphModule.bridges({ from, to, max_depth, types, min_rigor, limit }));
});
```

## 5. Front end

- **Routing:** `/explore`, `/c/[slug]`, `/bridge?from=&to=`, `/route`, `/learn`, `/domains/[slug]`, `/principles`.
- **State:** server state via TanStack Query; URL is the source of truth for bridge and graph focus (shareable links).
- **Graph view:** Cytoscape.js with a `cose-bilkent` layout; nodes added incrementally; list view built from the same data model.
- **Math:** KaTeX server-side rendered where possible; MathML for accessibility.
- **PWA:** service worker caches the `/snapshot` file and shell; offline mode disables Problem Router (needs network) and says so.

## 6. Seed and import pipeline

1. `seed/taxonomy.json` defines concepts, relations, domains (format below).
2. `npm run seed` -> validate with zod -> insert as `draft` -> run validators -> mark `published` for the initial set after reviewer sign-off.
3. Later bulk imports use the same format and produce a validation report.

Seed file shape:

```json
{
  "version": "0.1.0",
  "concepts": [{ "slug": "...", "title": "...", "part": "II", "discipline": "...", "summary": "...", "difficulty": "intermediate" }],
  "domains":  [{ "slug": "...", "title": "..." }],
  "relations":[{ "from": "slug", "to": "slug", "type": "requires", "rigor": "theorem", "explanation": "...", "principle": null }],
  "concept_domains": [{ "concept": "slug", "domain": "slug", "usage_note": "..." }]
}
```

## 7. Testing strategy

| Level | What |
|---|---|
| Unit | Graph algorithms (property tests: path validity, no repeated nodes, cost monotonic), validators, cost function |
| Contract | API responses against OpenAPI; snapshot-schema tests |
| Integration | Postgres + API with seed data; publish flow; four-eyes enforcement |
| Router quality | Golden set of ~50 problems with expected domains; track precision@3 per release |
| LLM safety | Adversarial inputs (prompt injection in problem text); assert fallback when slugs invalid |
| End to end | Playwright: find bridge, route problem, build learning path, editor approve flow |
| Accessibility | axe checks in CI; manual screen-reader pass on graph/list parity |

## 8. Configuration (.env.example)

```
DATABASE_URL=postgres://Paraloom:Paraloom@localhost:5432/Paraloom
SNAPSHOT_BUCKET=local-snapshots
EMBEDDING_PROVIDER=...
EMBEDDING_API_KEY=...
LLM_PROVIDER=...
LLM_API_KEY=...
SESSION_SECRET=change-me
RATE_LIMIT_ANON_PER_MIN=60
```

## 9. Delivery workflow

- Trunk-based development with short-lived branches; CI runs lint, typecheck, unit, contract, and e2e smoke.
- Database migrations are forward-only and reviewed.
- Content changes (graph data) go through the editorial flow, not code review, but the *validators* are code and are tested.
- Releases tag both code version and `data_version`.

## 10. Definition of done (per feature)

1. Meets the acceptance criteria in the specification.
2. Tests at the right levels pass.
3. Accessibility checks pass.
4. Telemetry and error handling in place.
5. Documentation and OpenAPI updated.
