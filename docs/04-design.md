# 04 - Design

## 1. Design principles

1. **Map, not catalog.** Every screen answers "where am I, and what is connected to me?"
2. **Reasons visible.** Any connection can be expanded to show why it exists and how solid it is.
3. **Calm density.** Mathematics is dense; the interface stays quiet so the content leads.
4. **Two ways to see everything:** visual graph and plain list, always switchable.
5. **Mobile first, keyboard friendly.**

## 2. Information architecture

```
Home
├── Explore (Concept Graph)
│   └── Concept page
│       ├── Overview  ├── Connections  ├── Dual view  ├── Used in software  └── References
├── Bridge Finder
├── Problem Router
├── Learning Paths
├── Domains (Cryptography, Signal processing, ML, ...)
├── Principles (the five meta-principles gallery)
├── API & Embeds (docs)
└── Account / Editorial (role-based)
```

## 3. Visual language

### 3.1 Color

Neutral base with one accent per **relation type** and subtle tints per **Part** (I-VIII).

| Token | Use | Suggested value |
|---|---|---|
| `--bg` | page background | `#0f1220` dark / `#fafaf8` light |
| `--surface` | cards, panels | `#171b2e` dark / `#ffffff` light |
| `--text` | body text | `#e8eaf3` dark / `#1b1e2b` light |
| `--accent` | primary actions, focus | `#6c8cff` |
| `--rel-requires` | prerequisite edges | `#8aa0b8` (grey-blue) |
| `--rel-generalizes` | generalization edges | `#b48cff` (violet) |
| `--rel-dual` | dual edges | `#ffb454` (amber) |
| `--rel-transform` | transform edges | `#4fd1a5` (green) |
| `--rel-applies` | application edges | `#ff7a90` (coral) |
| `--rel-analogy` | analogy edges (dashed) | `#9aa3b5` |

Color is never the only carrier of meaning: relation types also differ by line style (solid, double, dashed, arrowhead) and have text labels. Both themes must meet WCAG AA contrast.

### 3.2 Typography

- UI: a clean sans (e.g. Inter or system UI stack).
- Math: KaTeX default fonts, set slightly larger than body text.
- Scale: 14 / 16 / 20 / 28 / 40 px; line height 1.5 for body.

### 3.3 Rigor indicator

A small badge on every relation:

| Rigor | Badge | Meaning |
|---|---|---|
| theorem | filled circle | Proven result |
| established | ring | Standard accepted connection |
| folklore | half-filled | Known among practitioners, not formal |
| analogy | dashed ring | Structural resemblance only |

### 3.4 Components

Concept card, relation chip, hop row (from -> type -> to + explanation), toolkit card, path stepper, formula card, filter bar, legend, side panel, toast, empty/error states.

## 4. Key screens

### 4.1 Home

```
+-----------------------------------------------------------+
| Paraloom                         Explore  Bridge  Route  |
+-----------------------------------------------------------+
|  Find how mathematics connects.                           |
|  [ Describe a problem or search a concept.............. ]  |
|                                                           |
|  Try:  Elliptic curves -> Cryptography                    |
|        "detect anomalies in sensor streams"               |
|        Fourier transform <-> Convolution                  |
|                                                           |
|  The five principles:  [Algebra-Geometry] [Local-Global]  |
|                        [Symmetry] [Duality] [Stochastic]  |
+-----------------------------------------------------------+
```

### 4.2 Explore (graph)

```
+---------+--------------------------------+--------------+
| Filters |                                | Side panel   |
| Part    |      (graph canvas)            | Concept      |
| Type    |    o----o      o               | summary      |
| Rigor   |     \  /  \   /                | Relations    |
|         |      o     o-o                 | [Open page]  |
| Legend  |                                | [View dual]  |
+---------+--------------------------------+--------------+
| [Graph | List] toggle                                    |
+----------------------------------------------------------+
```

- Starts from a focus concept (never the full graph), with depth control 1-3.
- Double-click expands neighbors; Esc collapses.
- Layout is force-directed with discipline clustering; user can pin nodes.

### 4.3 Concept page

Header (title, aliases, discipline, difficulty) -> plain definition -> formal statement (math) -> tabs for Connections, Dual view, Used in software, References -> "Report an issue" link.

### 4.4 Bridge Finder

```
From [ Elliptic curves        v]   To [ Cryptography        v]   [Find bridge]

Path 1  (score 0.82)  3 hops
 (Elliptic curves) --special case of [theorem]--> (Number theory)
      "Central objects of arithmetic geometry."
 (Number theory)   --applies to [established]--> (Cryptography)
      "Hardness assumptions underpin public-key systems."

Path 2 ...                       [Copy link] [Export]
```

Result is a vertical stepper on mobile and a horizontal chain on desktop.

### 4.5 Problem Router

- Large text box with example prompts.
- Results as **toolkit cards**: title, relevance bar, 3-5 concepts, "why it applies", prerequisites, starter reference, "open in graph".
- A clearly labeled **AI summary** block above the cards with note "Generated from the curated graph. Verify via the links."
- Low-confidence state: "We're not sure. Closest matches below; you can refine your description."
- Thumbs up/down on each card.

### 4.6 Learning Path

Two pickers (I know / I want to learn) -> ordered timeline of concepts with difficulty tags, estimated effort labels (not dates), checkboxes, and the connection reason for each step.

### 4.7 Duality Lens

Split view: left = concept, right = its dual, center = "preserved / exchanged" table; a swap button animates between views.

### 4.8 Editorial back office

Queue (drafts, in review, reported issues) -> diff view for concept/relation changes -> approve/reject with comment. Validator report shown before Publish.

## 5. Interaction details

- **Search:** typeahead across titles and aliases, grouped (Concepts, Domains, Problems).
- **Keyboard:** `/` focus search, arrow keys move between neighbors, `Enter` opens, `D` toggles dual, `G` toggles graph/list.
- **Loading:** skeletons, never spinners alone; graph shows focus node instantly, neighbors stream in.
- **Empty states:** always propose a next action (try an example, loosen filters).
- **Error states:** plain language, retry, and a request id for support.

## 6. Accessibility

- Full list view mirrors the graph (screen reader order: concept, then grouped relations).
- Focus rings visible; no hover-only information.
- Math rendered with accessible MathML output alongside visuals.
- Respect reduced-motion setting (no animated swaps).
- Target size at least 44 px on touch.

## 7. Content style guide

- Define every symbol on first use.
- One plain-language sentence before any formalism.
- Hop explanations: 1-2 sentences, no unexplained jargon, state the *reason* for the link.
- Avoid claiming more rigor than the edge has.

## 8. Internationalization

- Layout supports longer strings and right-to-left languages later.
- Amharic (Ethiopic script) supported in UI strings; font stack includes a Ge'ez-capable font.
- Math notation stays universal; localized names appear as aliases.

## 9. Branding (para family)

- Wordmark in lowercase: **Paraloom**, with the "para" prefix consistent with parasto and paragram.
- Logo concept: two overlapping circles (paradox) meeting at a node (nexus), with lines radiating to a small constellation of points.
- Tagline: *"Where mathematics connects."*
