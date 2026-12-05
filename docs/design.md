# ukwiki-patrol: revert-risk scoring for Ukrainian Wikipedia patrol

## 1 Overview

Ukrainian Wikipedia receives about 2,700 non-bot article edits per day, and a small share of
them (about 1.5%) are later reverted, mostly as vandalism or test edits. Volunteer patrollers
review recent changes in chronological order, so a harmful edit waits in the same queue as
thousands of harmless ones. ukwiki-patrol scores every new edit with the probability that it
will be reverted and serves a ranked patrol queue. 
The desired outcome is that most edits that end up reverted appear in
the top 10% of the queue, within minutes of being saved.

## 2 Motivation

- **Why it matters.** ~40 edits a day end up reverted, and readers see them until a patroller
  gets there. Patrol attention is the bottleneck: ~98% of a chronological queue is fine edits.
  Ranking reorders the same queue so risky edits are seen first.
- **Why now.** Unregistered editors became temporary accounts (`~2026-…`), breaking "is an IP"
  rules; vandal waves are bursty (2026-09-28: 176 reverts vs a median of ~35); and labelled data
  for the new regime is already available from the API and dumps.
- **Who consumes the predictions.** Patrollers (editors with patrol rights) working through
  recent changes. In this course project the consumer is simulated by the project owner using
  the patrol queue page (Lab 4) and the patrol agent (Lab 5); no change is made on Wikipedia.
- **How often.** Continuously: a new edit is expected every ~30 seconds on average. Observed
  median time-to-revert is under 2 hours on most days, so a score that arrives a day later is
  worthless; the system must score within minutes.
- **Why a system and not a notebook.** The input distribution moves (temporary accounts, vandal
  waves, see above), and labels arrive late and keep arriving for days. A one-off model
  trained on a frozen sample degrades silently; ingestion, relabelling, drift monitoring and
  retraining have to run on a schedule.
- **What happens when predictions are wrong.** A false negative leaves vandalism visible to
  readers for longer: the same cost as today, because patrollers still see the full stream. A
  false positive spends a patroller's minute on a good edit and, if repeated for the same
  newcomer, risks biting a good-faith editor. The system therefore only ranks; it never
  reverts, warns or blocks anyone.

## 3 Success metrics

| Layer | Metric | Target | Type |
|---|---|---|---|
| Business / decision | **Queue capture@10%**: share of eventually reverted edits of a day that rank in the top 10% of that day's scores | ≥ 60% (random order gives 10%). **Assumption**: patrollers review ~10% of the stream (~270 edits/day); to be revised if the consumer states a different capacity | satisficing in Lab 1, optimizing for the product |
| Model | **PR-AUC** on the time-based test period, labels matured for 7 days | ≥ 0.25 and ≥ rule baseline + 0.05. Prevalence is ~0.015, so a random model scores ~0.015. **Assumption** until the Lab 2 baseline is measured | optimizing |
| Model (guard) | Recall at precision 0.30 | ≥ 0.40 (**Assumption**) | satisficing |
| System | **Scoring freshness**: time from edit timestamp to stored score, p95 | ≤ 10 min | satisficing |
| System | `/score` latency p95 (diff fetch included) | ≤ 2 s | satisficing |
| System | Daily ingest partition complete by 03:00 UTC | 100% of days in a month | satisficing |

## 4 Requirements and constraints

### 4.1 Functional requirements

| # | Requirement |
|---|---|
| F1 | **Input:** a Ukrainian Wikipedia revision id from the main namespace (ns 0), made by a non-bot account. |
| F2 | **Callers:** `edit-poller` (every 2 minutes, all new edits); the patrol queue page and the patrol agent (on demand, single edits). |
| F3 | **Output** of `POST /score`: `{revid, score ∈ [0,1], model_version, threshold, top_features[3], scored_at}`. |
| F4 | `GET /queue?limit=50`: unreviewed edits of the last 24 hours ordered by score, with title, diff link and reasons. |
| F5 | `POST /feedback`: a patroller marks an edit `ok` or `vandalism`; stored and used as a label overriding the revert label. |
| F6 | Daily ingestion of yesterday's edits and re-collection of the day 8 days back to refresh labels; monthly load of the history dump. |
| F7 | Weekly training run producing a challenger model in the registry; promotion only after the rule in 5.4 and human approval. |
| F8 | Lab 3: for a queued edit, an explanation citing the relevant Wikipedia policy, retrieved from the policy corpus. |

### 4.2 Non-functional requirements

| Category | Requirement |
|---|---|
| Freshness | Edits scored within 10 min p95 of the edit timestamp. Training data: partitions up to D-1. Labels considered final after a **7-day maturity window** (**Assumption**: covers ≥ 99% of reverts; Lab 2 checks it against the p99 of `revert_delay_h`). |
| Latency and throughput | `/score` p95 ≤ 2 s including the MediaWiki diff fetch, ≤ 200 ms when the caller supplies the diff. Observed load: 2,730 edits/day average, 3,606 maximum (≈ 0.04 edits/s). Designed for 5 requests/s to allow backfills, >100× the average. |
| Availability and fallback | 99% availability of `patrol-api` during demo hours (**Assumption**: no on-call outside them). If the model cannot be loaded, the service serves the rule baseline and reports `model_version = baseline-rules`. If the MediaWiki API is unreachable, the poller backs off exponentially and the freshness alert fires; the queue shows a "stale" banner. |
| Reproducibility | Environment pinned by `uv.lock`; data versioned by DVC per partition; every training run logs git commit, DVC data hash, parameters and seed to MLflow; a registered model is rebuilt by one command (Lab 2). Re-running ingestion for the same interval rewrites the same partitions (idempotent). |
| Adaptability | New data: daily partitions and monthly history snapshots enter through the same ingestion module and the same quality gate. New models: weekly retrain on a rolling 26-week window of matured data (**Assumption**), registered as `challenger`, promoted to `champion` by alias. New label sources (patroller feedback) are merged at preprocessing with higher priority. |
| Observability without ground truth | For the 7 days before labels mature: input drift (share of unregistered editors, `size_delta` distribution, edit volume), score distribution (PSI vs the training reference), share of edits above threshold, and an early lower-bound precision of the top 50 using labels already arrived. Label-based PR-AUC and queue capture are computed weekly on matured days only. |
| Cost and resource ceilings | Local: one laptop, 16 GB RAM (**Assumption**), Minikube limited to 4 GB. Wikimedia APIs: one request at a time, `maxlag=5`, User-Agent with contact. LLM (Lab 3): ≤ 10 USD/month (**Assumption**). Cloud column: estimate in 6.7, not run. |

### 4.3 In scope and out of scope

**In scope:** Ukrainian Wikipedia, main namespace, non-bot edits; revert-risk scoring and
ranking; daily and monthly ingestion; weekly retraining; drift monitoring; a patrol queue page;
policy-grounded explanations (Lab 3); a patrol agent that reads the queue (Lab 5).

**Out of scope:** any write action on Wikipedia (reverting, warning, blocking); other
namespaces and other language editions; deleted or suppressed revisions; real integration with
patroller tools (Special:RecentChanges, gadgets); identifying people behind accounts;
real-time streaming infrastructure (Kafka, Spark), see 7.1.

## 5 Methodology

### 5.1 Problem statement

**Framing: binary classification, used for ranking.** For each edit, predict
`P(reverted within 7 days | information available when the edit is saved)`. The queue sorts by
this probability; the threshold for "flag" is set at the 90th percentile of the last week's
scores, matching the 10% review capacity.

**Rejected framing: unsupervised anomaly detection** on edit features. It needs no labels, but
labels exist in quantity (≈ 1,200 positives per month from the API, many more from history),
and "unusual" is not "harmful": large good-faith edits by experienced editors are unusual too.
Also rejected: regression on time-to-revert, because most edits are never reverted and the
consumer needs an order, not a duration.

**LLM component (Lab 3): an auxiliary job over a corpus.** The model ranks; the LLM explains. For an
edit in the queue, the patroller (later the Lab 5 agent) describes what the edit did, and the LLM answers
which Ukrainian Wikipedia policy applies and what the patroller should do, citing only policy text
retrieved for it (F8). It never decides or scores: the label stays with the LightGBM model and the human.
The "same task by an LLM" shape (zero-shot revert prediction) is not used: the model's inputs are
metadata counters a text model has no advantage on, and scoring 2,700 edits a day through an API would
cost more than the whole serving path.

- **Corpus:** the 93 pages of `Категорія:Офіційні правила Вікіпедії` and `Категорія:Настанови Вікіпедії`
  of uk.wikipedia.org (policies and guidelines), 653k characters of plain text, public under
  CC BY-SA 4.0. Snapshot (page title, revision id, text) committed as `corpus/policies.jsonl` by
  `make corpus`; refreshed monthly (5.2).
- **Metric:** retrieval hit rate@5 and MRR@5 at document level, and an answer score 1-5 from an
  LLM judge against reference answers, on a 40-question evaluation set (5.4).

### 5.2 Data

**Sources**

| Source | What | Arrival | Used for |
|---|---|---|---|
| recentchanges API (uk.wikipedia.org) | edit metadata, tags incl. `mw-reverted` | live; the API keeps exactly 30 days | daily batch (Lab 2), labels, serving input |
| list=users API | registration date | per user, in the same batch | `account_age_days` |
| compare API | diff between a revision and its parent | per edit, on request | on demand only: `/score`, Lab 3 explanations, Lab 5 agent; not in the daily batch |
| MediaWiki History dumps (dumps.wikimedia.org) | full edit history with identity-revert labels and as-of-edit user counters | monthly snapshot | **deferred**: not loaded in Lab 2; needed once the model must train on more than the 30-day API window |
| Wikipedia policy pages (uk), CC BY-SA 4.0 | patrol, vandalism, neutrality, verifiability and copyright policies | refreshed monthly | Lab 3 retrieval corpus |

**What Lab 2 ingests.** The Airflow DAG `ukwiki_daily` collects one **UTC day per run** (batch grain:
a day, keyed on `data_interval_start`) into `data/raw/date=YYYY-MM-DD/edits.parquet`. Collected:
2026-09-20 to 2026-10-18, 29 partitions, **79,159 edits, 1,226 reverted (1.55%)**, 2,171–3,606
edits per day. 2026-09-19 is incomplete because the API window had already passed its start.
User names are hashed in `extract`, so raw partitions hold no names (6.5).

**Data version in use.** DVC tracks `data/raw` (md5 `b0437d6f298a142d3c052d44766faccf.dir`) and
`data/features` (md5 `f4cbadfd0ac13f6c59cc285096808665.dir`), remote `s3://dvc` on MinIO. Every
MLflow run records the `data/features` md5 it read as `data_hash`.

**Labels and their delay.** Label = the edit carries `mw-reverted` (includes manual reverts).
A row's label counts as final when it was collected ≥ 7 days after the edit (`label_mature`); on
the first collection, days from 2026-10-12 on are immature and are refreshed by re-running their
intervals. Measured delay, for the 889 reverts whose revert edit falls in the same daily batch:
median 0.23 h, p90 3.5 h, p99 11.8 h, max 21 h. Reverts that cross midnight are not timed by a
daily batch, so the tail is underestimated; the 7-day window stays an **Assumption** with a wide
margin over the observed 21 h. The identity-revert definition arrives with the dumps (deferred).

**Serving time versus training time.** At serving time only the edit itself, the editor's
registration date and counters kept in PostgreSQL exist. Anything known later (reverts, future
edit counts, page deletion) is never a feature; see the source column in 5.3.

**Checklist justification**

- **A time axis.** Every edit has a second-precision timestamp; one run ingests "the next day".
  Real drift exists inside the window (temporary accounts, the 2026-09-28 vandal wave).
- **Enough history to hold out a period.** 29 days, 22 of them fully matured at the first
  collection. The last 5 matured days are held out, with a 7-day gap (5.4). Longer history
  needs the dumps.
- **Labels with a known arrival delay.** Yes: measured above, final after 7 days. Lab 4 monitors
  inputs and scores during those 7 days and label metrics afterwards.
- **A text surface or a documented corpus.** Edit text via the compare API on demand, and the
  Ukrainian Wikipedia policy pages as the Lab 3 retrieval corpus.

### 5.3 Techniques

**Baseline (rule):** score = number of triggered rules, ties broken by recency:
(1) unregistered editor (IP or temporary account); (2) `size_delta < −500` bytes or `mw-blank`
tag; (3) empty edit summary on a non-minor edit. A fourth rule on the added text (uppercase
share, repeated characters, profanity) needs diffs and is deferred. This is also the production
fallback (4.2). Code: `rule_score` in `src/ukwiki_patrol/features.py`.

**Candidate:** LightGBM on the metadata features below, fixed hyperparameters, single-threaded
and deterministic so a run can be reproduced exactly. Text features (added-text statistics,
TF-IDF logistic regression) are **deferred**: they need one compare API call per edit.

**Features and their serving-time source** (`feature_version = v1`, table `features` in
PostgreSQL, built by the `build_features` task)

| Feature | Training-time source | Serving-time source |
|---|---|---|
| `is_unregistered` | user name: IP or `~` temporary account, at collection | recentchanges row: user name |
| `account_age_days` | edit timestamp − registration date (list=users) | list=users at request, cached in PostgreSQL |
| `user_prior_edits` | SQL window over `clean_edits`: earlier edits by the same `user_key` in the collected window | PostgreSQL counter updated by `edit-poller`. **Not** the API `editcount`, which includes the future (6.9) |
| `page_edits_24h` | SQL window over `clean_edits`: edits to the page in the previous 24 h | PostgreSQL counter updated by `edit-poller` |
| `size_delta`, `is_new_page`, `is_minor`, `hour_utc`, `weekday` | edit row | recentchanges row / request payload |
| `comment_len`, `comment_is_auto` | edit row | recentchanges row |
| `tag_mw_blank`, `tag_mw_replace`, `tag_mobile_edit`, `tag_visualeditor` (save-time tags; revert tags excluded) | edit row | recentchanges row |

Deferred features: `user_revert_rate_90d`, `page_revert_rate_90d` (need more than 30 days of
matured labels), added-text statistics and `tfidf_lr_score` (need diffs).

**LLM component (Lab 3).** All settings in `configs/llm.yaml`.

| Stage | Technique | Setting |
|---|---|---|
| Chunking | fixed character windows, cut back to the last space; page title prepended before embedding | 800 chars, overlap 100 |
| Embedding | `intfloat/multilingual-e5-small` (sentence-transformers, CPU, 384 dims, `query:`/`passage:` prefixes) | normalized vectors |
| Index | pgvector 0.8.7 in the existing PostgreSQL, table `policy_chunks_384`, rows keyed by `index_hash` | exact cosine scan (971 rows need no HNSW) |
| Retrieval | top-k nearest chunks | k = 5 |
| Generation | `gemini-3.5-flash-lite` via the OpenAI-compatible Gemini endpoint, `prompts/answer.md` | temperature 0, max 400 tokens |
| Baseline | the same model with no retrieval, `prompts/closed_book.md` | same |
| Judge | `gemini-3.6-flash`, `prompts/judge.md` | temperature 0 |

### 5.4 Experimentation and validation

**Split: by time, with a gap equal to the label maturity window.** A random split would put
the same vandal wave (2026-09-28) and the same page on both sides and would let user and page
counters computed later leak backwards.

Lab 2 (API window, `src/ukwiki_patrol/train.py`): only days whose labels are all mature are used.

| Part | Period | Note |
|---|---|---|
| train | 2026-09-20 – 2026-09-29 | 10 days |
| gap | 2026-09-30 – 2026-10-06 | 7 days: the model is trained only on labels it could have had |
| test (held out) | 2026-10-07 – 2026-10-11 | last 5 fully matured days |

No validation period yet: hyperparameters are fixed and the window is too short to spend days on
early stopping. With the dumps (deferred) the split becomes train 2024-01 – 2026-04, validation
2026-05 – 2026-06, test 2026-07 – 2026-08, each separated by 7 days.

**Offline metric:** PR-AUC (optimizing); queue capture@10% and recall at precision 0.30
(satisficing). Slices (unregistered editors, new pages) are deferred until the test set has
enough positives per slice.

**Comparing a new model with the current one:** both scored on the same latest two matured weeks,
which are excluded from the challenger's training window so neither model has seen them.
Promotion requires PR-AUC + 0.01 with a paired bootstrap 95% interval excluding zero, no slice
worse by more than 0.02, and human approval (5.5).

**LLM component (Lab 3).** Evaluation set `eval/policy_qa.jsonl`: 40 patrol situations, each with
the relevant policy pages (1-2) and a reference answer, drafted by an LLM (Claude) from the corpus and
reviewed by the owner. No question contains the title of its relevant page (checked when the set is
written): it describes the situation ("replaced the text with swear words"), not the policy
("vandalism"). Metrics, all computed by `src/ukwiki_patrol/llm/evaluate.py` and logged per run to MLflow
experiment `ukwiki-patrol-llm`:

- hit rate@k, MRR@k and hit rate@1 at **document level**, so chunk sizes are comparable;
- answer score: judge 1-5 against the reference. The judge is a different, larger model than the
  answerer (self-preference), its prompt is hashed like every prompt, and 8 judged answers were checked
  by hand;
- citation accuracy (the answer cites a relevant page) and ungrounded-citation rate (it cites a page the
  retriever did not return), computed by code without a judge;
- tokens, cost and p50/p95 latency of the answer calls.

Each run carries `git_commit`, `prompt_hash`, `judge_prompt_hash`, `eval_set_hash`, `corpus_hash` and
`index_hash`, and refuses to run on an uncommitted tree. One parameter is changed per run (chunk size
400 / 800 / 1600, results in 7.2). The set is reused after every change; it is small and LLM-drafted,
so it measures regressions, not absolute quality.

### 5.5 Human in the loop

- **Drift alert:** the project owner receives it (6.6), opens the Evidently report, and within
  24 hours decides: ignore with a note, investigate the upstream, or trigger retraining.
- **Model promotion:** the challenger's MLflow comparison report is reviewed by the project
  owner, who moves the `champion` alias by hand. No automatic promotion.
- **Override:** a patroller marks an edit `ok` or `vandalism` in the queue (F5). The edit leaves
  the queue, the feedback is stored, and at the next training run it replaces the revert label
  for that edit. The model never acts on Wikipedia; every action stays with a human.

## 6 Implementation

### 6.1 High-level design

**System context**

```mermaid
flowchart LR
    WM["Wikimedia APIs<br/>recentchanges, compare, users"]
    HIST["MediaWiki History dumps"]
    LBL["Revert labels<br/>mw-reverted tag, identity reverts"]
    POL["uk Wikipedia policy pages"]
    SYS["<b>ukwiki-patrol</b><br/>ingests, trains, serves, monitors"]
    PAT["Patrollers<br/>simulated by the project owner"]
    OWN["Project owner"]
    LLM["LLM API, Lab 3"]

    WM -- "edits, diffs" --> SYS
    HIST -- "monthly history" --> SYS
    LBL -- "labels" --> SYS
    POL -- "policy corpus" --> SYS
    SYS -- "ranked queue" --> PAT
    PAT -- "feedback" --> SYS
    SYS -- "alerts" --> OWN
    SYS <-->|"prompts / explanations"| LLM
```

**Data flow on the seven layers.** The three required marks are the two hexagons and the
TRAINING / SERVING PATH split at the feature tables. Lab 2 builds layers 1–5; details in 5.2–5.4.

```mermaid
flowchart TB
    L1["1 Ingestion<br/>Airflow 3.3.1 DAG ukwiki_daily: extract<br/>recentchanges API, one UTC day per run"]
    L2["2 Preprocessing<br/>validate, transform (hash users, label maturity),<br/>load: PostgreSQL clean_edits"]
    subgraph L3["3 Feature tables: build_features, feature_version v1"]
        OFF[("offline<br/>Parquet data/features")]
        ON[("online<br/>PostgreSQL features")]
    end
    QG{{"QUALITY GATE<br/>quality_check: rows, duplicates,<br/>nulls, interval, label rate"}}
    VP{{"VERSION POINT<br/>DVC 3.67.1: data/raw + data/features<br/>remote MinIO s3://dvc"}}
    L4["4 Training<br/>train.py: rule + LightGBM,<br/>MLflow 3.16.1 tracking"]
    L5["5 Registry<br/>MLflow registry ukwiki-patrol,<br/>alias champion"]
    L6["6 Inference, Lab 4<br/>patrol-api + edit-poller micro-batch"]
    CONS["Patrollers"]
    L7["7 Monitoring, Lab 4<br/>Evidently, Prometheus + Grafana"]

    L1 --> L2 --> L3
    L3 --> QG --> VP
    VP -- "TRAINING PATH: offline, versioned" --> L4 --> L5 --> L6
    ON -- "SERVING PATH" --> L6
    L6 --> CONS
    L6 -- "scores, inputs" --> L7
    L7 -- "alert, owner retrains" --> L4
```

**Retrieval pipeline (Lab 3).** Ingestion on top, the query path underneath; every setting comes
from `configs/llm.yaml`.

```mermaid
flowchart LR
    CFG(("configs/llm.yaml<br/>chunk 800, overlap 100<br/>multilingual-e5-small<br/>top-k 5"))
    subgraph ING["Ingestion: make index"]
        direction LR
        C["Corpus<br/>93 uk policy pages<br/>corpus/policies.jsonl"] --> CH["Chunk<br/>800 chars, overlap 100"] --> E["Embed<br/>multilingual-e5-small, CPU"] --> IX[("pgvector 0.8.7<br/>policy_chunks_384<br/>keyed by index_hash")]
    end
    subgraph QRY["Query path"]
        direction LR
        Q["Question<br/>patroller / eval set"] --> R["Retrieve top-k<br/>k = 5"] --> L["LLM: gemini-3.5-flash-lite<br/>prompts/answer.md (hashed)"] --> A["Answer with citations<br/>tokens, cost, latency to MLflow"]
    end
    CFG -.-> CH
    CFG -.-> E
    CFG -.-> R
    IX -- "nearest chunks" --> R
```

**Evaluation loop (Lab 3).**

```mermaid
flowchart LR
    ES["Evaluation set<br/>40 questions, relevant pages + reference"] --> RUN["Retrieval + answer<br/>configs/llm.yaml"] --> M["Metrics<br/>hit@5, MRR@5, citation accuracy<br/>judge gemini-3.6-flash, prompts/judge.md"] --> ML["MLflow run<br/>params, metrics, prompt hashes,<br/>index hash, commit"]
    ML -- "compare, pick next value" --> CH1["Change one parameter<br/>chunk size: 400, 800, 1600"] -- "run again" --> RUN
```

**Deployment, first draft.** Every local component with its managed equivalent
(AWS · GCP · Azure). Lab 4 replaces this with the real cluster topology.

```mermaid
flowchart TB
    subgraph LAP["Laptop / Minikube"]
        direction LR
        MINIO["MinIO + DVC remote<br/><i>S3 · Cloud Storage · Blob Storage</i>"]
        PG["PostgreSQL 16<br/><i>RDS · Cloud SQL · Azure Database for PostgreSQL</i>"]
        AF["Airflow<br/><i>MWAA · Cloud Composer · Data Factory</i>"]
        MLF["MLflow<br/><i>SageMaker MLflow · Vertex AI · Azure ML</i>"]
        API["patrol-api + edit-poller<br/><i>EKS · GKE · AKS</i>"]
        MON["Evidently, Prometheus + Grafana<br/><i>Model Monitor + CloudWatch · Vertex AI Monitoring + Cloud Monitoring · Azure ML monitoring + Azure Monitor</i>"]
        VEC["pgvector, Lab 3<br/><i>OpenSearch Serverless · Vertex AI Vector Search · Azure AI Search</i>"]
        REG["Minikube registry<br/><i>ECR · Artifact Registry · ACR</i>"]
        MINIO ~~~ PG ~~~ AF ~~~ MLF
        API ~~~ MON ~~~ VEC ~~~ REG
    end
    LLMAPI["LLM API, Lab 3<br/><i>Bedrock · Vertex AI · Azure OpenAI</i>"]
```

### 6.2 Infra

Component names are the ones used in all three diagrams. Lab 2 runs MinIO, PostgreSQL, Airflow
and MLflow with `docker-compose.yml` (`make up`); Minikube arrives in Lab 4.

| Component | Local (pinned) | AWS | GCP | Azure |
|---|---|---|---|---|
| Object storage, data lake | MinIO-compatible `pgsty/silo:RELEASE.2026-09-16T00-00-00Z` | Amazon S3 | Cloud Storage | Blob Storage |
| Data versioning remote | DVC 3.67.1 + dvc-s3 3.3.0, remote on MinIO | S3 remote | GCS remote | Azure Blob remote |
| Serving database (predictions, feedback, online feature table, MLflow and Airflow metadata) | PostgreSQL 16 | Amazon RDS | Cloud SQL | Azure Database for PostgreSQL |
| Orchestrator | Apache Airflow 3.3.1, LocalExecutor, `airflow standalone` | Amazon MWAA | Cloud Composer | Azure Data Factory |
| Experiment tracking, model registry | MLflow 3.16.1 (`docker/mlflow.Dockerfile` adds psycopg2 and boto3), PostgreSQL backend, artifacts proxied to MinIO | SageMaker with MLflow | Vertex AI Experiments and Model Registry | Azure ML with MLflow |
| Model service | `patrol-api` (FastAPI + LightGBM) | Amazon EKS | GKE | AKS |
| Poller | `edit-poller` (Python worker) | Amazon EKS | GKE | AKS |
| Container registry | Minikube built-in registry | Amazon ECR | Artifact Registry | Azure Container Registry |
| Kubernetes cluster | Minikube 1.33.1, Kubernetes 1.30.0, docker driver, 4 GB | Amazon EKS | GKE | AKS |
| Model and data monitoring | Evidently | SageMaker Model Monitor | Vertex AI Model Monitoring | Azure ML model monitoring |
| Metrics store, dashboards | Prometheus, Grafana | Amazon CloudWatch | Cloud Monitoring | Azure Monitor |
| Vector store (Lab 3) | pgvector 0.8.7 (`pgvector/pgvector:0.8.7-pg16-trixie`, replaces `postgres:16`; trixie keeps the glibc collation of the existing volume), embeddings `multilingual-e5-small` on CPU | OpenSearch Serverless vector search | Vertex AI Vector Search | Azure AI Search |
| LLM inference (Lab 3) | Gemini API, OpenAI-compatible endpoint: `gemini-3.5-flash-lite` (answers), `gemini-3.6-flash` (judge) | Amazon Bedrock | Vertex AI generative AI | Azure OpenAI |

### 6.3 Performance

- **Load:** 2,730 edits/day on average, 3,606 on the busiest observed day. **Assumption:** the
  busiest hour carries 3× the average hourly rate, ≈ 340 edits/hour ≈ 0.1 edits/s.
- **Budget per edit:** compare API ≈ 300 ms (**Assumption**, measured in Lab 4), online table
  read ≤ 20 ms, feature computation + LightGBM ≤ 30 ms. Fits the 2 s p95 with margin; the
  poller works serially to respect Wikimedia etiquette, which at 0.1 edits/s leaves it idle
  most of the time.
- **Training:** ≈ 2.5 M rows of history; LightGBM and TF-IDF LR on a laptop in ≤ 15 min
  (**Assumption**).
- **Batch versus online: micro-batch scoring every 2 minutes plus a real-time endpoint.** The
  value of a score decays within hours (median time-to-revert ≈ 1 h), so a nightly batch would
  score edits patrollers already handled. Full streaming (EventStreams → Kafka) would cut
  latency from ~2 min to seconds at a rate of 0.04 events/s, which does not justify running
  Kafka. The real-time `/score` exists for the queue page and the agent, which ask about single
  edits.
- **LLM explanations (Lab 3), API rather than local inference.** Measured over 40 calls per run
  (7.2): RAG answers take **1.04 s p50 / 1.56 s p95** with `gemini-3.5-flash-lite` at 1,423 input and
  68 output tokens; query embedding and the pgvector scan add tens of milliseconds on CPU. Explanations
  are requested by a human on demand (≈ 300/day, ≈ 0.004/s), so a 3 s p95 budget is enough and the API
  meets it with margin. Self-hosting was rejected (7.1): on this laptop (Apple Silicon, 16 GB, no NVIDIA
  GPU) vLLM runs only on CPU from a locally built image, needs ~7 GB of memory next to Minikube's 4 GB,
  and is limited to 0.5-1.5 B models, which answer in 1-2 s for a short prompt but would be slower on
  ~1,400-token RAG prompts and weaker in Ukrainian. The costs accepted with the API: the corpus and
  questions leave the machine (acceptable: both are public policy text, no user identifiers, 6.8); the
  provider can change or retire a model behind a name (pinned names, see 6.9); and a network dependency
  (the explanation is optional, the queue works without it). In Lab 4 the service is a thin container
  calling the URL in `configs/llm.yaml`.

### 6.4 Security

- **Secrets:** local `.env` (git-ignored, created from the committed `.env.example`) for MinIO,
  PostgreSQL, the user-hash salt and later the LLM API key. The DVC remote configuration is
  committed without credentials; DVC and MLflow read them from the environment. Kubernetes
  Secrets from Lab 4; in the cloud column AWS Secrets Manager / Secret Manager / Key Vault.
  Wikimedia read APIs need no credentials.
- **Who may call the service:** `patrol-api` is a ClusterIP service, reachable only inside the
  cluster and by port-forward for the demo. Callers (`edit-poller`, queue page, agent)
  authenticate with a static bearer token from a Secret. Only the owner can change MLflow
  aliases.
- **Local stack (Lab 2):** Airflow runs with all users as admins and MLflow without
  authentication; both are reachable only on localhost and hold no personal data.
- **Upstream etiquette:** User-Agent with a contact address, `maxlag=5`, one request at a time,
  exponential back-off on 429/503.

### 6.5 Data privacy

- **Personal data:** user names; in the history dumps, IP addresses of unregistered editors
  before temporary accounts. Edit content is public under CC BY-SA 4.0.
- **Handling:** the `extract` task replaces user names (and IPs, once the dumps are loaded)
  with a salted SHA-256 key (`user_key`, 16 hex characters) before writing anything, so no raw
  identifier enters the raw partitions, DVC, the warehouse or MLflow. The salt is a secret in
  `.env`; changing it breaks `user_prior_edits` continuity, so it is set once. Titles and edit
  summaries are public and kept.
- **Retention:** raw partitions 12 months; predictions and feedback 90 days; LLM prompts and
  traces 30 days. No profiling of individuals: per-user features are aggregates used only to
  rank edits.

### 6.6 Monitoring and alarms

First draft; Lab 4 implements it.

- **Logged per prediction:** revid, edit timestamp, scored_at, score, model_version, feature
  vector hash, threshold, poller cycle id.
- **Metrics:** ingest rows per partition; max edit timestamp per partition; scoring freshness
  lag; `/score` latency and error rate; daily PSI of score and of key features vs the training
  reference; share of edits above threshold; early top-50 precision with labels arrived so far;
  weekly PR-AUC and queue capture@10% on matured days.

| Alert | Fires when | Receiver |
|---|---|---|
| Ingest stale or short | rows in D-1 < 50% of the 7-day median, **or** the partition's max timestamp is not newer than the previous partition's (job re-read the same data) | project owner |
| Quality gate failed | `validate` or `quality_check` fails; the run is marked failed and the day is not versioned | project owner (Lab 2: visible in the Airflow UI; routing in Lab 4) |
| Scoring freshness | lag > 30 min for 15 min | project owner |
| Service health | `/score` p95 > 2 s or error rate > 5% for 10 min; model fell back to `baseline-rules` | project owner |
| Input or score drift | PSI > 0.2 on score or `is_unregistered` / `size_delta` for 2 consecutive days | project owner, then Evidently report |
| Flag share | share above threshold > 2× its 7-day median | project owner |
| Matured performance | weekly PR-AUC drops by > 0.05 vs validation | project owner; triggers `train_weekly` |

Alerts go from Grafana to a Telegram bot and email (**Assumption**: a single owner is the
on-call).

### 6.7 Cost

Estimated monthly cost of the cloud column on AWS, eu-central-1. Only the serving path runs
24/7; training, monitoring and the LLM run on schedule or on demand. **Assumption:** list prices(https://calculator.aws/).

| Service | Sizing assumption | USD / month |
|---|---|---|
| Amazon S3 | 50 GB Standard + requests | ~2 |
| Amazon RDS for PostgreSQL | db.t4g.micro, 20 GB gp3 | ~15 |
| Amazon MWAA | smallest environment, 24/7 | ~360 |
| SageMaker with MLflow | small tracking server, 24/7 | ~450 |
| Amazon EKS | control plane + 2 × t3.medium nodes | ~135 |
| Amazon ECR | < 5 GB images | ~1 |
| SageMaker Model Monitor | one daily ml.m5.large job, 15 min | ~5 |
| Amazon CloudWatch | metrics, logs, alarms | ~15 |
| OpenSearch Serverless (Lab 3) | minimum OCUs | ~350 |
| Amazon Bedrock (Lab 3) | ~300 explanations/day × 3k tokens, small model; see the measured cost below | ~10 |
| **Total** | | **≈ 1,350** |

About 85% of the cost is three always-on managed control planes (MWAA, SageMaker MLflow,
OpenSearch Serverless), not compute. A cheaper variant runs Airflow and MLflow on the EKS nodes
and pgvector on RDS for ≈ 200 USD/month; that trade-off is kept as an alternative (7.1).

**LLM, measured (Lab 3).** From our own runs, with the provider-reported tokens and Gemini list prices
(0.30 / 2.50 USD per 1M input / output tokens for `gemini-3.5-flash-lite`): a RAG explanation at the
configured chunk size of 800 costs **0.00060 USD** (1,423 tokens in, 68 out); 400-char chunks 0.00044,
1600-char chunks 0.00095, closed book 0.00042. At ≈ 300 explanations a day that is **≈ 5.4 USD/month**,
inside the 10 USD ceiling (4.2). Evaluation is a separate cost: one 40-question run costs ≈ 0.02 USD
of answers plus ≈ 0.15 USD of judging (`gemini-3.6-flash`, a reasoning model whose hidden reasoning
tokens are billed: ~150 output tokens for a one-digit verdict). Local resources: index build 90 s of
laptop CPU for 971 chunks, embedding model ≈ 0.5 GB of RAM; the vector table is a few MB in PostgreSQL.
No GPU is used.

### 6.8 Integration points

- **Upstream: Wikimedia Foundation.** recentchanges / compare / users APIs: JSON as documented
  in the MediaWiki Action API, ~30-day retention, `maxlag` throttling, no SLA. MediaWiki History
  dumps: monthly TSV without header, two snapshots kept, schema can change without notice to
  this project (temporary-account fields were added in 2025–2026). **Contract on this side:**
  `validate` checks the raw schema and `quality_check` the volumes, keys and label rate of every
  batch; a failed check fails the run instead of producing silent garbage. Because the API keeps
  exactly 30 days, a day must be ingested within 30 days or it is lost; DVC keeps what was
  collected.
- **Downstream: Lab 4 serving.** **Contract:** the `features` table (one row per edit,
  `feature_version` column) and the MLflow model `ukwiki-patrol` loaded by alias `champion`;
  a model is only valid for the `feature_version` it was trained on (run tag).
- **Downstream: patrollers** via the queue page and the agent. **Contract:** `POST /score` and
  `GET /queue` return the fields in F3–F4; scores are calibrated probabilities; 10-minute p95
  freshness; recommendations only, never actions. `model_version` tells the consumer when the
  fallback is in use.
- **Downstream: LLM API provider** (Lab 3): prompts contain only public edit text and public
  policy text, no user identifiers.

### 6.9 Risks and uncertainties

| Risk | Mitigation |
|---|---|
| Revert ≠ vandalism: edit wars, good-faith mistakes and reverts of experienced editors are positives too | Name the target "revert risk", not "vandalism"; manually check 100 top-scored edits before Lab 4; patroller feedback overrides labels |
| Labels right-censored for 7 days | Maturity window; label metrics only on matured days; re-collect D-8 daily |
| Two label definitions (tag vs identity revert) disagree | Measure overlap once the dumps are loaded; keep `label_definition`; train on one definition per run |
| Training-serving skew on user features: dumps give the edit count at edit time, the API gives it now | Serve `user_prior_edits` from the PostgreSQL counter, never from API `editcount`; Lab 4 compares served vs recomputed features daily |
| Schema change upstream (IP → temporary accounts) | Merge into `is_unregistered`; schema checks in the quality gate; recent-era check in 5.4 |
| Bursty vandal waves dominate a week of labels (2026-09-28) | Cap examples per user per day in training; alert on flag share |
| Adversarial adaptation by vandals | Weekly retrain; text n-grams instead of a fixed word list only |
| Wikimedia throttles or blocks the collector | Etiquette in 6.4; cache diffs; history from dumps instead of the API |
| Business and model metric diverge (PR-AUC up, capture@10% flat) | Report both; capture@10% is the promotion guard for the queue |
| LLM provider changes or retires the model behind a name (`gemini-3.5-flash` is already routed to 3.6) | Pinned model names, never `*-latest`; rerun `make rag-eval` after any provider notice: a shift in answer score or tokens per request shows it |
| Laptop resources: Minikube 4 GB plus Airflow and MLflow | Airflow LocalExecutor; run training outside the cluster if memory is short |

## 7 Appendix

### 7.1 Alternatives

| Choice | Option rejected | Pros | Cons | Reason |
|---|---|---|---|---|
| Framing | Unsupervised anomaly detection | No labels needed | Unusual ≠ harmful; no target to evaluate against | Labels exist in quantity |
| Architecture | Streaming: EventStreams → Kafka → Spark | Seconds of latency; real stream for Lab 4 drift | Two more services, harder idempotency, 0.04 events/s does not need it | Micro-batch meets the 10-minute freshness |
| Infra (cost) | Managed MWAA + SageMaker MLflow | No operations work | ≈ 800 USD/month of control planes (6.7) | In a real deployment: Airflow and MLflow on EKS |
| Tool | Feast feature store | Point-in-time joins, one registry of features | One more service; a handful of counters at 0.04 edits/s fit one PostgreSQL table; dumps already carry as-of-edit counters | Shared `features.py` + PostgreSQL table; revisit if features multiply |
| LLM inference | Self-hosted vLLM (CPU Docker image built locally) with a 0.5-1.5 B instruct model | Free per call, corpus stays local, no provider can change the model | No NVIDIA GPU on the laptop: CPU only, ~7 GB RAM next to Minikube's 4 GB, small models weak in Ukrainian, slower on 1.4k-token RAG prompts | API: ≈ 0.0006 USD per explanation (6.7), p95 1.6 s; corpus is public |
| LLM task | Same task by an LLM: zero-shot revert prediction | Same metric as Lab 2, direct comparison | Inputs are metadata counters; ~2,700 calls/day; no diff text in the batch | LLM explains with policy, the model ranks (5.1) |
| Vector store | Qdrant | Purpose-built, filtering, HNSW by default | One more service to run and back up | pgvector in the PostgreSQL already running; < 1k rows |
| Label | Page deletion only | Catches vandal page creations | Rare, delay of days to weeks | Kept as a second label column `page_deleted` |

### 7.2 Experiment results

Lab 2, MLflow experiment `ukwiki-patrol`, data `f4cbadfd0ac13f6c59cc285096808665.dir`
(`data/features`, feature_version v1), commit `b14ec8c`. Test 2026-10-07 – 10-11: 13,810 edits, 132 reverted (random PR-AUC ≈ 0.010).

| Run | MLflow run id | PR-AUC | capture@10% | recall@P0.30 |
|---|---|---|---|---|
| rule baseline (3 rules) | `4d3607f44a9f4f1685c5dcec47f41eaf` | 0.063 | 0.505 | 0.038 |
| LightGBM, metadata features | `7ad16291775f40b8a7fd586fd1f38b25` (registered v2, `champion`) | **0.120** | **0.762** | 0.008 |
| LightGBM, reproduced by `make reproduce` | `210fe2d8c1b6459c96e785004a184e0c` | 0.120 | 0.762 | 0.008 |

LightGBM beats the rule on both ranking metrics and passes the "rule + 0.05" part of the model
target in section 3, but not the absolute PR-AUC ≥ 0.25; that target stays an **Assumption** until
text features and the dumps are added. Neither model reaches precision 0.30 at useful recall.

**Lab 3, LLM component.** MLflow experiment `ukwiki-patrol-llm`, commit `f69acf7`, evaluation set
`eval/policy_qa.jsonl` (40 questions), answerer `gemini-3.5-flash-lite` at temperature 0, judge
`gemini-3.6-flash`, prompt hashes `412ff599a85e` (RAG) / `ae1c3845b524` (closed book) / judge
`556c75f9db8d`. Parameter varied: chunk size, with overlap 100, `multilingual-e5-small` and top-k 5
fixed.

| Run | chunk size | hit rate@5 | MRR@5 | hit@1 | answer score (1-5) | citation accuracy | USD / request | p50 / p95 s | MLflow run id |
|---|---|---|---|---|---|---|---|---|---|
| closed book | – | – | – | – | 4.48 | 0.28 | 0.00042 | 1.41 / 2.02 | `659036a745af4ce2a1f7f947aed36623` |
| RAG | 400 | 0.525 | 0.359 | 0.275 | 2.68 | 0.40 | 0.00044 | 0.96 / 1.36 | `0fa18d413db74de099dbbf76baa81023` |
| RAG | 800 | 0.525 | 0.354 | 0.250 | 2.78 | 0.33 | 0.00060 | 1.04 / 1.56 | `c8b75ff127954d0db5fb1fcb03295d95` |
| RAG | 1600 | 0.475 | 0.381 | 0.325 | 2.80 | 0.40 | 0.00095 | 1.18 / 1.65 | `1ccb8e41cf2d4fb4a9883cb0c094668c` |

Retrieval limits the answers: in the 800 run, questions whose relevant page was retrieved score 3.57,
the rest 1.89, because the prompt makes the model decline when the fragments do not cover the question.
Closed book scores higher from the model's memory but cites a correct page in 28% of answers and invents
policy names, so its answers cannot be checked; RAG is kept for the citations. Chunk size trades
recall for rank (1600: fewer pages found, found pages ranked higher) and moves the answer score by less
than 0.15; the next experiment is the embedding model. Chunk size 800 stays in the config: same hit
rate as 400, cheaper than 1600.

### 7.3 Performance benchmarks

Placeholder: filled in Lab 4 (measured latency, freshness, resource use on Minikube).

### 7.4 Milestones

- **Lab 2:** Airflow DAGs ingest the API and history into versioned MinIO partitions behind the
  quality gate; the rule baseline and LightGBM are trained on the time split and tracked in
  MLflow with data version and commit; the first model is registered.
- **Lab 3:** an LLM explains why a queued edit looks risky, citing Ukrainian Wikipedia policy
  retrieved from pgvector, evaluated on a labelled set with retrieval and answer metrics.
- **Lab 4:** `patrol-api` and `edit-poller` run on Minikube with health probes, Prometheus and
  Grafana dashboards, daily Evidently reports, and a drift alert that reaches the owner.
- **Lab 5:** a patrol agent reads the queue, fetches diffs, retrieves policy and drafts
  patrol notes for a human to accept, traced and evaluated on ten tasks.
