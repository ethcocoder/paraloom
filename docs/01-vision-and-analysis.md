# 01 - Vision and Analysis

## 1. Analysis of the source document

The document, "The Universal Compendium of Mathematics", is a structured taxonomy of mathematics in nine parts.

### 1.1 Structure

| Part | Domain | Key contents |
|---|---|---|
| I | Foundations, Logic | Proof/model theory, ZFC, computability, category theory, HoTT |
| II | Algebra, Number Theory | Groups, rings, Galois theory, Lie theory, Langlands program |
| III | Geometry, Topology | Riemannian, symplectic, algebraic geometry, topology, noncommutative geometry |
| IV | Analysis, Differential Equations | Measure, harmonic analysis, functional analysis, PDEs, optimal transport |
| V | Discrete Math, Theoretical CS | Combinatorics, graph theory, coding theory, complexity |
| VI | Probability, Statistics, Information | Stochastic calculus, random matrices, Bayesian inference, entropy |
| VII | Physics and Natural Sciences | Mechanics, relativity, QFT, statistical mechanics, biology (table form) |
| VIII | Engineering, Economics | Optimization, numerical analysis, control, cryptography, ML, game theory (table form) |
| IX | Synthesis | Five unifying meta-principles |

### 1.2 Key observations

1. **The document is a list; the insight is a graph.** Parts VII and VIII are already tables mapping *discipline -> mathematical apparatus -> real application*. Part IX states five *relations* between disciplines. Relations are edges, and the document has them, but only in prose.
2. **Applied mapping already exists in embryo.** The Part VIII table (e.g. *Cryptography <- Number Theory, Elliptic Curves, Lattices*; *ML <- Linear Algebra, Information Geometry, Optimization*) is exactly the data a "which math do I need?" tool requires.
3. **Duality is the unifying theme.** Gelfand-Naimark, Grothendieck schemes, Galois/covering spaces, Fourier/Legendre/Radon/Hodge, AdS/CFT: these are navigable "switch views" operations.
4. **A gap in the market.** Existing tools are either encyclopedic (Wikipedia, nLab), computational (Wolfram, SageMath), or conversational (LLM chat). None is a *curated, explained, navigable map of connections* aimed at software builders.

## 2. Idea candidates considered

| # | Idea | Verdict |
|---|---|---|
| 1 | Math encyclopedia app | Crowded (Wikipedia, nLab, MathWorld); no differentiation |
| 2 | Formula calculator / CAS | Crowded (Wolfram, Desmos, SymPy tools) |
| 3 | Proof assistant front end | Too narrow, high expertise barrier |
| 4 | Math quiz / flashcards | Low depth; the quiz widget in chat already covers casual use |
| 5 | **Connection-first knowledge graph with problem routing (Paraloom)** | **Selected: unique, uses the document's actual structure, practical for developers** |

## 3. Selected product: Paraloom

**One-line pitch:** "Google Maps for mathematics: find how any two ideas connect, and which math solves your problem."

### 3.1 Why this idea

- **Directly derived from the document:** the taxonomy gives the nodes, Part VII/VIII tables give application edges, Part IX gives relation types.
- **Software-era fit:** the output is an API and a web app; the graph can power IDE plugins, learning platforms, and AI tools.
- **Defensible:** the moat is the *curated, reviewed edge set* with explanations, not the UI.
- **Extensible:** every new concept or application increases value for all users (network effect on the graph).

### 3.2 Target users and jobs-to-be-done

| User | Job to be done |
|---|---|
| Software/ML engineer | "I have problem X; what math is relevant and where do I start?" |
| Student | "I know linear algebra; how do I get to quantum information theory?" |
| Educator | "Show my class how Fourier analysis connects to signal processing and cryptography." |
| Researcher | "Find non-obvious bridges between my field and others." |

### 3.3 Success metrics

- Time-to-first-useful-answer from the Problem Router under 10 seconds
- At least 70% of routed problems rated "relevant" by users
- Edge rejection rate in review (quality control) below a set threshold
- Weekly returning users; learning paths started vs. completed

### 3.4 Risks and mitigations

| Risk | Mitigation |
|---|---|
| Graph quality (wrong or hand-wavy edges) | Rigor levels on edges, mandatory reviewer sign-off, public "report an edge" |
| LLM hallucination | LLM only explains edges retrieved from graph; no free-form claims without citations |
| Scope explosion (all of mathematics) | Start with ~150 core concepts; grow by demand |
| Niche audience | Anchor on the broader audience of developers needing applied math |
| Copyright of references | Link out; store only own-written summaries and metadata |

## 4. Positioning within the para family

The name continues the playful *para* family alongside parasto and paragram. **Paraloom** blends the family prefix with a loom: a metaphor for weaving the separate threads of mathematics into a navigable fabric of connections.
