# ML System Design: Agentic Market Intelligence for Municipal Infrastructure

## 1. Objective

Build an ML-driven research system that continuously monitors municipal public data and surfaces high-confidence sales signals related to water and wastewater infrastructure, including:

- system upgrades or failures
- budget allocations
- procurement or RFP activity
- vendor dissatisfaction or vendor transition signals

The system should reduce research time from hours per city to minutes while producing explainable, evidence-backed lead recommendations.

## 2. Product Output

For each municipality, the system should produce:

- a city-level summary
- a ranked lead score
- detected signal types
- evidence snippets with source links
- change tracking over time
- a confidence estimate for each extracted signal

Example output:

```text
City: Springfield
Lead score: 82/100
Signals:
- Budget approved for wastewater modernization
- Council discussed dissatisfaction with current billing vendor
- Utilities department published an RFP timeline
Why this matters:
- Indicates active infrastructure investment
- Suggests near-term procurement opportunity
Evidence:
- Council minutes, Feb 2026
- FY2026 capital improvement plan
```

## 3. ML Problem Framing

This is not one model. It is a pipeline of ML tasks over noisy, distributed, unstructured public data.

The project can be decomposed into six core ML problems:

1. **Source discovery and prioritization**
   Find which municipal pages and document collections are worth crawling.

2. **Document relevance classification**
   Determine whether a page or document is relevant to water, sewer, utilities, budget, or procurement.

3. **Signal extraction**
   Extract structured signals from long unstructured text.

4. **Lead scoring and ranking**
   Rank municipalities based on likelihood of being a good sales opportunity.

5. **Summarization**
   Generate short, useful summaries grounded in evidence.

6. **Feedback learning**
   Improve ranking and extraction quality using analyst feedback over time.

## 4. High-Level Architecture

```text
Municipal Sources
    ->
Discovery + Crawl Scheduler
    ->
Raw Document Store
    ->
Parsing/OCR/Chunking
    ->
Relevance Filter
    ->
Signal Extraction
    ->
City Memory + Feature Store
    ->
Lead Scoring / Ranking
    ->
Summary Generation
    ->
Analyst Dashboard / CRM Export
    ->
Feedback Loop
```

## 5. System Components

### 5.1 Source Discovery Layer

**Goal:** identify relevant municipal sources without manually curating every city.

**Inputs**
- seed list of municipalities
- search queries per city
- official city domains

**Methods**
- rule-based domain discovery for official sites
- search-assisted discovery for utility pages, council minutes, budget pages, and RFP pages
- link graph expansion from official domains
- page type classifier to label pages such as `minutes`, `agenda`, `budget`, `department`, `RFP`, or `irrelevant`

**ML approach**
- start with heuristic rules plus LLM-based page classification
- later train a lightweight classifier on page title, URL, anchor text, and snippet text

**Output**
- normalized source registry per city
- crawl priority score per source

### 5.2 Ingestion and Parsing Layer

**Goal:** convert messy municipal content into machine-readable text.

**Supported inputs**
- HTML pages
- PDFs
- scanned PDFs
- DOC/DOCX if present

**Processing**
- fetch and version raw content
- OCR for scanned documents
- layout-aware parsing for tables and section headers
- document chunking into semantically coherent blocks
- metadata extraction: city, source type, publish date, meeting date, URL, document title

**Key design choice**
- preserve page number, section title, and snippet offsets so every ML output remains explainable

### 5.3 Relevance Filtering

**Goal:** avoid spending model budget on irrelevant content.

**Task**
- classify each document and chunk into:
  - water/wastewater relevant
  - budget relevant
  - procurement relevant
  - unrelated

**MVP approach**
- embedding-based retrieval against a small ontology of target topics
- LLM or small classifier for final relevance decision

**Features**
- title text
- chunk text
- section headers
- URL path
- document type
- keyword density
- semantic similarity to target concepts

**Output**
- relevant chunks only proceed to signal extraction

### 5.4 Signal Extraction Layer

**Goal:** convert long-form text into structured opportunity signals.

**Target schema**

```json
{
  "city": "Springfield",
  "signal_type": "budget_approved",
  "subtype": "wastewater_modernization",
  "evidence_text": "Council approved $1.2M for sewer modernization in FY2026.",
  "source_url": "https://...",
  "document_title": "City Council Minutes - Feb 2026",
  "event_date": "2026-02-14",
  "confidence": 0.91,
  "reasoning_tags": ["capital_project", "approved_budget", "wastewater"],
  "status": "new"
}
```

**Primary signal families**
- infrastructure pain
- upgrade or modernization plans
- budget allocation
- procurement / RFP / vendor evaluation
- vendor dissatisfaction
- emergency failure / compliance issue

**Model strategy**
- use schema-constrained LLM extraction for MVP
- optionally add a smaller fine-tuned extraction model later for cost and latency optimization

**Important design rule**
- every extracted signal must include direct evidence text and source provenance

### 5.5 Entity and Normalization Layer

**Goal:** make extracted data consistent across cities and documents.

**Tasks**
- normalize city names and departments
- resolve vendor names
- normalize dates and budget amounts
- deduplicate repeated mentions across agendas, minutes, and budget docs

**Methods**
- rule-based normalization tables
- fuzzy entity matching
- embedding-based clustering for near-duplicate events

### 5.6 Lead Scoring and Ranking

**Goal:** prioritize municipalities by business value and urgency.

**Scoring target**
- probability that a municipality is a high-quality near-term opportunity

**MVP scoring**
- transparent weighted scoring system

Example weighted features:
- approved budget for water/sewer project: +25
- active RFP or procurement language: +25
- vendor dissatisfaction signal: +20
- repeated infrastructure pain over multiple meetings: +15
- recency within 30 days: +10
- multiple independent source confirmations: +10

**Later-stage ML ranking**
- train gradient-boosted ranking or classification model using:
  - extracted signal counts by type
  - recency features
  - budget magnitude
  - source diversity
  - signal confidence aggregates
  - historical analyst conversion labels

**Why this staged approach**
- weighted scoring is interpretable and works with low-label environments
- supervised ranking becomes better once feedback data accumulates

### 5.7 Summary Generation

**Goal:** generate concise city briefs for GTM teams.

**Inputs**
- top extracted signals
- strongest evidence snippets
- recent timeline of changes

**Generation constraints**
- grounded only in retrieved evidence
- no unsupported claims
- include why the city is ranked highly or weakly

**Output format**
- 3 to 6 bullet summary
- strongest evidence
- suggested follow-up action

### 5.8 Memory and Feedback Loop

**Goal:** improve over time and avoid repeated work.

**Memory should store**
- sources already discovered
- crawl history
- processed documents and hashes
- extracted signals
- city-level state
- analyst actions: saved, dismissed, contacted, false positive

**Feedback sources**
- analyst thumbs up/down on signals
- lead qualification outcomes
- CRM progression
- manual corrections to extracted fields

**Use of feedback**
- retrain relevance classifier
- recalibrate confidence scores
- improve ranking model
- refine prompts and extraction rules

## 6. Data Model

Core entities:

- `municipality`
- `source`
- `document`
- `chunk`
- `signal`
- `city_snapshot`
- `analyst_feedback`

Recommended storage split:

- object store for raw files and parsed artifacts
- relational DB for normalized metadata and signals
- vector store for semantic retrieval across chunks
- feature store or analytical tables for ranking features

## 7. Training Data Strategy

## 7.1 Initial Bootstrap

Because labeled data is limited, start with weak supervision and human review.

**Bootstrap methods**
- manually label 200 to 500 documents/chunks for relevance
- manually annotate 100 to 200 signal examples across key signal families
- create high-precision heuristics for known patterns like `RFP`, `capital improvement`, `approved`, `wastewater treatment`, `utility billing`
- use LLM-assisted labeling to accelerate annotation, then verify with humans

## 7.2 Label Definitions

Important labels:

- document relevance
- chunk relevance
- signal type
- evidence span
- confidence correctness
- final lead quality at city level

## 7.3 Continuous Labeling

Prioritize human review for:

- low-confidence extractions
- high-value cities
- disagreements between heuristic and model outputs
- new municipal websites or new document formats

## 8. Inference Workflow

For each scheduled city run:

1. discover or revisit official sources
2. fetch new or changed pages/documents
3. parse and chunk content
4. run relevance filter
5. run signal extraction on relevant chunks
6. normalize and deduplicate signals
7. update city-level features
8. compute lead score
9. generate summary
10. store outputs and trigger alerts if score crosses threshold

This workflow fits naturally into an OpenClaw-style agent loop where the agent decides:

- what source to inspect next
- whether more evidence is needed
- whether to revisit historical pages
- whether the city has enough evidence for a final summary

## 9. Model Choices

### 9.1 Recommended MVP Stack

- **Parsing/OCR:** robust PDF parser plus OCR for scans
- **Embeddings:** a strong general-purpose text embedding model
- **Relevance model:** small classifier or LLM classifier
- **Extraction model:** LLM with structured JSON output
- **Ranking model:** interpretable weighted score first
- **Summarization model:** grounded LLM summarizer

### 9.2 Why Hybrid Beats Pure End-to-End

A single end-to-end model is not ideal because:

- source quality is highly variable
- explainability matters
- evidence provenance is required
- labels are scarce at the start
- ranking logic benefits from explicit business rules

So the right design is a **hybrid system**:

- deterministic ingestion and provenance
- ML for relevance and extraction
- rules plus learned ranking
- human feedback for continuous improvement

## 10. Evaluation Plan

Evaluation should happen at multiple layers.

### 10.1 Relevance Metrics

- precision / recall for relevant documents
- precision / recall for relevant chunks

Priority: optimize precision first so analysts trust outputs.

### 10.2 Extraction Metrics

- signal-type accuracy
- field-level precision/recall
- evidence span quality
- hallucination rate

### 10.3 Ranking Metrics

- precision@k for top-ranked cities
- recall of manually identified opportunities
- analyst acceptance rate
- downstream conversion rate

### 10.4 Product Metrics

- time saved per city
- number of cities reviewed per analyst per week
- percentage of surfaced leads judged useful
- freshness: median delay from public posting to surfaced insight

## 11. Reliability and Guardrails

The system must be reliable enough for daily use.

Guardrails:

- never surface a signal without evidence
- preserve source URLs and document references
- track model confidence separately from business priority
- flag uncertain extractions for human review
- version prompts, extractors, and scoring rules
- maintain document hashes to avoid duplicate processing

## 12. Failure Modes

Likely failure modes:

- OCR errors on scanned PDFs
- indirect language that hides the true signal
- false positives from generic budget discussion
- duplicate signals from repeated agenda/minutes references
- city websites with unusual navigation or poor structure

Mitigations:

- keep human review on top-ranked results early
- add website-specific adapters for high-value cities
- use multi-source confirmation as a scoring feature
- track false-positive reasons and convert them into rules or labels

## 13. MVP Scope

A practical MVP should focus on a narrow but valuable slice.

**MVP recommendation**
- 100 to 300 target municipalities
- only water and wastewater domain
- source types limited to:
  - council minutes/agendas
  - budget/CIP documents
  - utility department pages
  - RFP/procurement pages
- weighted lead scoring instead of full supervised ranking
- human review for top leads

**MVP success condition**
- the system consistently surfaces a shortlist of cities each week with evidence-backed, non-obvious opportunities

## 14. Roadmap

### Phase 1: Retrieval and evidence
- discover sources
- parse documents
- extract evidence-backed signals
- generate city summaries

### Phase 2: Ranking and analyst workflow
- add lead scoring
- add analyst feedback capture
- add CRM export and alerts

### Phase 3: Learning system
- train supervised relevance model
- train ranking model from analyst outcomes
- improve deduplication and temporal event tracking

### Phase 4: Scale and specialization
- support more infrastructure categories
- support more municipalities
- add city-specific crawling strategies

## 15. Recommended Technical Principle

The core design principle for this project is:

**Treat ML as a decision-support layer on top of a rigorous evidence pipeline, not as a black-box answer engine.**

That principle fits the problem because the product needs:

- explainability
- robustness on messy public data
- iterative improvement from user feedback
- trust from sales and operations teams

## 16. Final Recommendation

The best design for this project is a **hybrid agentic ML system**:

- agents discover and revisit sources
- parsing and retrieval convert messy public data into evidence-bearing chunks
- LLMs extract structured infrastructure signals
- a transparent scoring system ranks cities
- summaries are generated from grounded evidence
- analyst feedback gradually upgrades the system into a better learned ranker

This approach is realistic for an MVP, aligned with the problem statement, and scalable into a high-value municipal market intelligence platform.
