# 02 - Specification

## 1. Scope

Paraloom v1 is a web application plus public read API that exposes a curated graph of mathematical concepts, typed relations between them, and mappings to software problem domains.

**In scope (v1):** Concept Graph browser, Concept pages, Bridge Finder, Problem Router, Duality Lens, Learning Paths, Formula Cards, public read API, editorial back office for reviewers.

**Out of scope (v1):** computer algebra / calculation, proof checking, user-generated edges published without review, native mobile apps, real-time collaboration.

## 2. Glossary

| Term | Meaning |
|---|---|
| Concept | A node: a mathematical idea, structure, theorem family, or discipline (e.g. "Fourier transform", "Galois theory") |
| Relation | A typed, directed, explained edge between two concepts |
| Domain | A software/engineering problem area (e.g. "Cryptography", "Signal processing") |
| Bridge | A path of relations between two concepts, with an explanation for each hop |
| Rigor level | How solid an edge is: `theorem`, `established`, `folklore`, `analogy` |
| Dual pair | Two concepts linked by a `dual_of` relation |

## 3. Functional requirements

IDs use the prefix FR. Priority: **M** = must (v1), **S** = should (v1 if capacity), **C** = could (later).

### 3.1 Concept Graph

| ID | Requirement | Pri |
|---|---|---|
| FR-1 | Display the graph with zoom, pan, and filtering by part/discipline, relation type, and rigor level | M |
| FR-2 | Selecting a node shows its Concept page summary in a side panel | M |
| FR-3 | Expand a node to reveal its neighbors incrementally (avoid rendering the whole graph) | M |
| FR-4 | Color/shape encode discipline and relation type; legend always visible | M |
| FR-5 | Keyboard navigation and a list (non-visual) view of the same data | M |

### 3.2 Concept page

| ID | Requirement | Pri |
|---|---|---|
| FR-10 | Title, aliases, short definition (plain language), formal statement, discipline tags | M |
| FR-11 | Grouped relations: prerequisites, generalizations, duals, applications, related | M |
| FR-12 | "Used in software" section listing Domains with example uses | M |
| FR-13 | Reference list (links only; no copyrighted text) | M |
| FR-14 | Difficulty level (introductory, intermediate, advanced, research) | S |

### 3.3 Bridge Finder

| ID | Requirement | Pri |
|---|---|---|
| FR-20 | User selects two concepts (typeahead search) | M |
| FR-21 | System returns up to N (default 3) distinct paths, ranked by a path score | M |
| FR-22 | Every hop shows relation type, rigor level, and a one- or two-sentence explanation | M |
| FR-23 | User can filter allowed relation types and minimum rigor | S |
| FR-24 | If no path exists within max depth, say so and suggest nearest connected concepts | M |
| FR-25 | Shareable URL for any bridge result | M |

### 3.4 Problem Router

| ID | Requirement | Pri |
|---|---|---|
| FR-30 | User describes a problem in free text (up to 1,000 characters) | M |
| FR-31 | System returns ranked "toolkits": a small set of concepts, why each applies, prerequisites, and a starter reference | M |
| FR-32 | Each toolkit links to the underlying graph so the user can verify | M |
| FR-33 | Results display a relevance score and say when the router is uncertain | M |
| FR-34 | User can give thumbs up/down per toolkit (stored for quality tuning) | S |
| FR-35 | LLM-written explanation is shown only as a labeled summary grounded in retrieved graph data | M |

### 3.5 Duality Lens

| ID | Requirement | Pri |
|---|---|---|
| FR-40 | On concepts with `dual_of` relations, a "View dual" action swaps to the dual concept, keeping context | M |
| FR-41 | Dual explanation panel: what is preserved, what is exchanged (e.g. multiplication <-> convolution) | M |
| FR-42 | Gallery of the five meta-principles with all their dual pairs | S |

### 3.6 Learning Paths

| ID | Requirement | Pri |
|---|---|---|
| FR-50 | User picks "I know" concepts (one or more) and a goal concept | M |
| FR-51 | System returns an ordered list of concepts following `requires` edges, excluding known ones | M |
| FR-52 | User can mark concepts as learned (stored per account or local storage) | S |
| FR-53 | Export path as Markdown or PDF | C |

### 3.7 Formula Cards

| ID | Requirement | Pri |
|---|---|---|
| FR-60 | Render equations from LaTeX using KaTeX | M |
| FR-61 | Card includes variable glossary, domain of validity, and one worked usage note | M |
| FR-62 | Card is embeddable via iframe/oEmbed | S |

### 3.8 Public API

| ID | Requirement | Pri |
|---|---|---|
| FR-70 | Read-only REST API for concepts, relations, bridges, domains | M |
| FR-71 | Anonymous access with rate limit; API keys for higher limits | S |
| FR-72 | OpenAPI document published and versioned | M |

### 3.9 Editorial back office

| ID | Requirement | Pri |
|---|---|---|
| FR-80 | Editors create/edit concepts and relations as drafts | M |
| FR-81 | A second reviewer must approve before publication (four-eyes principle) | M |
| FR-82 | Every change is versioned with author, reviewer, timestamp, and reason | M |
| FR-83 | Report-an-issue button on every concept and relation feeds an editor queue | S |
| FR-84 | Bulk import from JSON (same format as `seed/taxonomy.json`) with validation report | M |

### 3.10 Accounts

| ID | Requirement | Pri |
|---|---|---|
| FR-90 | Browsing, bridges, and router usable without login | M |
| FR-91 | Optional login (email magic link, OAuth) for saved paths, history, and feedback | S |
| FR-92 | Roles: visitor, member, editor, reviewer, admin | M |

## 4. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Performance | Concept page loads in under 2 s on a typical mobile connection (p75); Bridge Finder answers in under 1 s for graphs up to 50k edges |
| NFR-2 | Scalability | Support 10x growth in concepts without architectural change |
| NFR-3 | Availability | Read paths degrade gracefully (cached graph snapshot) if the database is down |
| NFR-4 | Accessibility | WCAG 2.2 AA; graph has a full non-visual alternative |
| NFR-5 | Security | OWASP ASVS L2 as target; all editor actions authenticated and audited |
| NFR-6 | Privacy | No tracking beyond privacy-friendly analytics; router queries not tied to identity unless the user is logged in and opts in |
| NFR-7 | Internationalization | UI strings externalized; first translations: English, Amharic; math notation language-independent |
| NFR-8 | Data integrity | Published graph passes validators: no orphan edges, no self-loops, every edge has an explanation and rigor level |
| NFR-9 | Observability | Structured logs, request tracing, and quality dashboards (router relevance, search misses) |
| NFR-10 | Low bandwidth | Core graph snapshot under 2 MB gzipped; usable offline after first load (PWA) |

## 5. Data model

### 5.1 Entities

```
Concept
  id              uuid (pk)
  slug            text unique        e.g. "fourier-transform"
  title           text
  aliases         text[]
  summary         text               plain-language, own-written
  statement       text               formal statement (LaTeX allowed)
  part            enum               I..VIII (source taxonomy part)
  discipline      text               e.g. "Harmonic analysis"
  difficulty      enum               introductory|intermediate|advanced|research
  status          enum               draft|in_review|published|retired
  embedding       vector(768)        for semantic search
  created_at, updated_at

Relation
  id              uuid (pk)
  from_concept    uuid fk -> Concept
  to_concept      uuid fk -> Concept
  type            enum               see 5.2
  rigor           enum               theorem|established|folklore|analogy
  explanation     text               required
  principle       enum null          one of the five meta-principles
  status          enum               draft|in_review|published|retired
  UNIQUE (from_concept, to_concept, type)

Domain
  id, slug, title, description       e.g. "cryptography"

ConceptDomain
  concept_id, domain_id, usage_note  how the concept is used in that domain

Reference
  id, concept_id, title, url, kind   kind: textbook|paper|lecture|software

Formula
  id, concept_id, latex, glossary jsonb, validity text, usage_note text

ProblemTemplate
  id, domain_id, title, description, embedding vector(768)
  (curated example problems that anchor the router)

User, Role, AuditLog, Feedback, SavedPath   (standard)
```

### 5.2 Relation types

| Type | Direction semantics | Example |
|---|---|---|
| `requires` | A requires B as prerequisite | Galois theory requires Field theory |
| `generalizes` | A generalizes B | Category theory generalizes Group theory |
| `dual_of` | symmetric (stored as two rows or flagged) | Time domain <-> Frequency domain |
| `transforms_into` | A is mapped to B by a named transform | Differential equation -> Algebraic equation (Laplace) |
| `applies_to` | A is used in domain/field B | Elliptic curves applies_to Cryptography |
| `special_case_of` | inverse of generalizes (derived, not stored twice) | |
| `analogous_to` | A and B share structure, no formal theorem | Rigor must be `analogy` or `folklore` |

### 5.3 Source-to-model mapping (from the document)

| Source element | Becomes |
|---|---|
| Part I-VI headings and subsections | Concepts with `part` and `discipline`, `requires`/`generalizes` edges |
| Part VII table rows (Natural/Physical Field -> Apparatus) | Domain nodes + `applies_to` edges |
| Part VIII table rows (Applied Domain -> Disciplines) | Domain nodes + `applies_to` edges |
| Part IX five meta-principles | `principle` tag on `dual_of`/`transforms_into`/`analogous_to` edges |

## 6. API specification (v1, read)

Base path: `/api/v1`. JSON responses. All list endpoints support `limit` and `cursor`.

| Method | Path | Description |
|---|---|---|
| GET | `/concepts` | List/search concepts. Query: `q`, `part`, `discipline`, `difficulty` |
| GET | `/concepts/{slug}` | Concept detail with grouped relations |
| GET | `/concepts/{slug}/neighbors` | Neighbors; query `types`, `depth` (max 3), `min_rigor` |
| GET | `/bridges` | Query: `from`, `to`, `max_depth` (default 6), `types`, `min_rigor`, `limit` |
| GET | `/dual/{slug}` | Dual concept(s) and the preserved/exchanged explanation |
| GET | `/domains` | List domains |
| GET | `/domains/{slug}` | Domain with its concepts and usage notes |
| POST | `/route` | Body `{ "problem": "..." }`; returns ranked toolkits |
| GET | `/paths/learning` | Query: `known` (comma list), `goal` |
| GET | `/formulas/{id}` | Formula Card data |
| GET | `/snapshot` | Compressed full published graph (for offline/PWA) |
| GET | `/health` | Liveness and data version |

### 6.1 Example: bridge response

```json
{
  "from": "elliptic-curves",
  "to": "post-quantum-cryptography",
  "paths": [
    {
      "score": 0.82,
      "hops": [
        {
          "from": "elliptic-curves",
          "to": "number-theory",
          "type": "special_case_of",
          "rigor": "theorem",
          "explanation": "Elliptic curves are central objects of arithmetic geometry within number theory."
        },
        {
          "from": "number-theory",
          "to": "cryptography",
          "type": "applies_to",
          "rigor": "established",
          "explanation": "Hardness assumptions about integers and curves underpin public-key systems."
        }
      ]
    }
  ],
  "data_version": "2026.12.1"
}
```

### 6.2 Error format

```json
{ "error": { "code": "not_found", "message": "Concept 'xyz' does not exist", "request_id": "..." } }
```

Codes: `bad_request`, `not_found`, `rate_limited`, `unauthorized`, `internal`.

## 7. Business rules

1. Only `published` concepts and relations are visible through public endpoints.
2. A relation can be published only if both endpoint concepts are published.
3. `analogous_to` edges may never have rigor `theorem`.
4. Retiring a concept retires its relations and records a redirect target if one exists.
5. Path scoring prefers shorter paths, higher rigor, and avoids repeating the same relation type consecutively (see implementation guide).
6. The LLM layer may not create, modify, or assert relations; it only paraphrases returned hop explanations.

## 8. Acceptance criteria (samples)

- **FR-21/22:** Given concepts A and B connected by a published path of length 3, `GET /bridges?from=A&to=B` returns at least that path, and each hop has non-empty `explanation` and valid `rigor`.
- **FR-24:** Given concepts in disconnected components, the response has `paths: []` and a `suggestions` array.
- **FR-81:** An editor cannot approve their own draft; the API returns `403`.
- **NFR-8:** The publish job fails if any validator fails and lists the offending records.
