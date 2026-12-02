# Paraloom

**Paraloom = para + loom.** A fresh para-family name: like a loom weaving separate threads into one fabric, Paraloom weaves mathematical ideas into navigable connections.
A software platform that turns the *hidden connections* between mathematical disciplines into something you can search, navigate, and apply to real engineering problems.

> Most tools organize mathematics by **topic** (algebra, geometry, analysis...).
> Paraloom organizes it by **connection**: dualities, transforms, symmetries, and bridges to real-world software problems.

---

## The problem

The "Universal Compendium of Mathematics" source document makes one point very clearly: the division of mathematics into branches is *pedagogical, not ontological*. Five meta-principles bind everything together:

1. Algebra-Geometry duality
2. Local-to-global principles
3. Symmetry and conservation
4. Duality and transform methods
5. Determinism-stochasticity convergence

Yet every existing tool (textbooks, wikis, search engines, LLM chats) presents mathematics as isolated topics. A software engineer who needs a signal-processing trick, a cryptographic primitive, or an optimization method has no way to ask: **"What mathematics is *connected to* my problem, and how?"**

## The solution

Paraloom provides:

| Capability | What it does |
|---|---|
| **Concept Graph** | A knowledge graph of mathematical concepts (nodes) linked by typed relations (edges): *dual-of*, *generalizes*, *applies-to*, *transforms-into*, *requires*. |
| **Bridge Finder** | Pick two concepts, get the shortest meaningful path with an explanation of every hop (e.g. *Elliptic curves -> Number theory -> Cryptography*). |
| **Problem Router** | Describe a software problem in plain language; get ranked mathematical toolkits with prerequisites and starter references. |
| **Duality Lens** | Switch any concept into its dual view (Fourier: time <-> frequency, Gelfand: algebra <-> space). |
| **Learning Paths** | Auto-generated prerequisite-ordered study paths from where you are to where you want to be. |
| **Formula Cards** | Rendered equations with variable glossary, domain of validity, and "used in" software examples. |
| **Public API + Embeds** | Other apps can query bridges and embed concept cards. |

## Who it is for

- Software engineers and ML engineers who need the right math fast
- University students (especially CS, engineering, physics) who need orientation
- Educators building cross-disciplinary courses
- Researchers looking for unexpected connections

## Repository / documentation layout

```
paraloom/
├── README.md                      <- you are here
├── docs/
│   ├── 01-vision-and-analysis.md  <- source document analysis, idea selection, positioning
│   ├── 02-specification.md        <- requirements, data model, API
│   ├── 03-architecture.md         <- system architecture, components, data flow
│   ├── 04-design.md               <- UX/UI design, design system, screens
│   ├── 05-implementation.md       <- implementation guide, code structure, algorithms
│   ├── 06-roadmap.md              <- phased roadmap (no calendar dates)
│   └── 07-curation-update.md      <- five new cross-disciplinary links (v0.2.0)
└── seed/
    └── taxonomy.json              <- starter concept graph extracted from the source document
```

## Latest curation update

The taxonomy is at **v0.2.0**, with five additional draft connections. See [the curation update](docs/07-curation-update.md) for the selected links and rationale.

## Technology summary

- **Frontend:** TypeScript, React, Next.js, Tailwind, KaTeX (equations), Cytoscape.js (graph)
- **Backend:** TypeScript (Node.js, Fastify) or Python (FastAPI) for the NLP router
- **Data:** PostgreSQL (source of truth) + Neo4j or Postgres `ltree`/recursive CTEs (graph) + pgvector (semantic search)
- **AI layer:** embedding model for problem routing; LLM for explanations (always grounded in the curated graph)
- **Hosting:** any container platform; static front end on a CDN

Full detail is in `docs/03-architecture.md`.

## Quick start (target developer experience)

```bash
git clone <your-repo-url> paraloom
cd paraloom
cp .env.example .env
docker compose up -d          # postgres + api + web
npm run seed                  # loads seed/taxonomy.json
open http://localhost:3000
```

## Design principles

1. **Curated first, generated second.** Every edge in the graph is human-reviewed. AI explains the graph; it never invents edges.
2. **Every hop is explained.** A path without a reason is noise.
3. **Honest about rigor.** Each edge carries a confidence/rigor level (theorem, folklore, analogy).
4. **Fast on a phone.** Works on low bandwidth; core graph data is small and cacheable.

## License

Choose before first public release (recommended: Apache-2.0 for code, CC BY-SA 4.0 for curated graph data).

## Credits

Concept taxonomy seeded from the "Universal Compendium of Mathematics" (Parts I-VIII and the IX Analytical Synthesis). Product concept and naming style: the *para* family (parasto, paragram, Paraloom).

## Pre-phase implementation

This repository now includes a working, taxonomy-driven React/Vite read experience. It is intentionally local-first for the pre-phase: the graph data is imported from `seed/taxonomy.json`, bridge finding uses a deterministic breadth-first traversal over curated relations, and the problem router uses transparent keyword-to-toolkit mappings that can later be replaced by the grounded API module described in `docs/03-architecture.md`.

```bash
npm install
npm run dev
```

Open `http://localhost:3000` to explore the concept graph, Bridge Finder, Problem Router, and Learning Paths. The generated concept visual is referenced from managed public storage in the hero.
