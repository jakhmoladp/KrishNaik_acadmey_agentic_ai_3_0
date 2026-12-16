# 🚦 Cross-Exam (FDE Project): Queues and Workers, Approvals, and Observability (Steps 5 to 7)
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~4 hours 15 minutes | **📅 Session:** Sunday, 22 November 2026 (the class after the Step 4 session)
**🧩 Project:** Cross-Exam, an FDE-style supplier-paperwork reconciliation system (Redis, Celery, Postgres, FastAPI, Gemini, Flower, Prometheus, Grafana, LangSmith)

---
## Reference Material
- Project Content slides: https://crossexam-course.netlify.app/
- Project Github Repo: https://github.com/mayank953/crossexam-project/tree/build/step-0-start
- Versal App for project details: https://crossexam-course.vercel.app/part-3-cloud-deploy#1
  
---
## 📌 Session Summary

Topics covered today:

- Where the project stands, and the running cloud (GKE) deployment
- Why Step 4 is not enough: slow requests, lost uploads, month-end volume
- Redis as a message broker (producer and consumer) and Redis versus Kafka
- Celery workers, two queues and two worker pools (`reader` and `agent`)
- Step 5 build: the API as producer, the `read_one` task, and the `finalize_batch` task
- Step 5 live run, killing a worker mid-batch, and duplicate-file handling
- A custom architecture monitor for watching the queue
- What Step 5 still lacks (no explanation, no approval)
- Step 6: a supervisor agent that explains, and a role-gated approval route
- Step 6 live demo: approve and reject by role, and the `/docs` route
- Step 7: structured logs, metrics, Flower, Prometheus and Grafana
- LangSmith and OpenTelemetry (what they add and why they stay optional)
- Step 7 live demo and a dashboard fix
- Preview of the cloud architecture on `main` (Cloud logging and Trace, Terraform, Kubernetes)
- Live Q&A

---

## 📰 Quick Updates

- **Recording links.** The links for the previous class and this one were missing on the Krish Naik Academy learning site, and the e-mails do not say which class they belong to. Mayank will take it up with the team. Zoom recordings are always available from the dashboard.
- **The project is live on GKE.** Mayank showed the Cross-Exam application already running on Google Kubernetes Engine (storage, app errors and the rest visible in the console). He will share the link after disabling his key, so that the whole class does not rush in at once.
- **Schedule.** LangGraph starts the following weekend. The Cross-Exam project most probably ends in the next class, which runs the system on Google Cloud. A few extra FDE slides (including how FDE interviews are going) will be covered too.
- **Udemy.** Free DSA course coupon shared (feedback requested; new courses can take a while to appear). The FDE course is paid only, and the AutoGen coupon will come the next week.
- **Claude certifications.** The Claude certification courses are being revamped (he expects roughly 10 to 13 percent of the content to change across the four certifications), so he will record the update after it lands.
- **Hiring.** Mayank is looking for a couple of students, ideally second or third year for content work and third or fourth year for client projects, who can work hard; interested people can e-mail him.
- **Cost safety.** Use only prepaid or capped API keys (his Gemini key is capped at about $5). For GCP, remove the saved payment method or auto-debit from the billing account, because free-trial credits no longer cover the Gemini platform service and it becomes chargeable once upgraded.
- **Git.** Run `git pull` on the branches; a fix was pushed to the Step 7 branch during class.

---

## 🧭 Where We Stand

Step 4 gave the project an API, a Postgres database and a one-page screen. Mayank opened the class by saying that Step 5 onward is where "scale" and "fail-proof" enter the story: queues, workers, monitoring (LangSmith included), and later the cloud. As before, he stressed that nothing is added for the sake of a CV line. The story is built so that every technology arrives because a real problem demands it, and understanding *why* is what stays with you, rather than "let's use Celery or Redis."

---

## ⏳ Step 5: Why a Faster Request Is Not Enough

Nine papers already took a few seconds in Step 4, because **one request did everything**: read, split, fill, check, group and match, all before the browser got a reply. A month-end backlog of thousands of papers would take minutes inside one request.

Mayank walked through why simply making the request faster does not solve it:

- Even at one second per nine papers, a thousand papers are still not instant.
- The queueing then happens invisibly, in the browser or inside the code, with no safety net.
- A restart mid-upload loses unsaved work, and the request is simply gone.

Step 4 got the API, the screen and the data right; **Step 5 makes the system not fail.**

```mermaid
flowchart LR
    subgraph S4["Step 4: one request does everything"]
        A1["Upload"] --> A2["API reads, splits, fills,<br/>checks, groups, matches"] --> A3["Response after minutes"]
    end
    subgraph S5["Step 5: accept fast, work in the background"]
        B1["Upload"] --> B2["API saves to Postgres<br/>and adds a message to Redis"] --> B3["Response in milliseconds"]
        B2 --> B4["Workers pick up messages<br/>and do the real work"]
    end
```

---

## 🧰 Redis: the Message Broker

Redis is an **in-memory store**, used here as a **message broker**: a list that a *producer* adds to and a pool of workers (the *consumers*) takes from. Producer-consumer is the backbone of this kind of architecture.

**Why not Postgres for this?** Mayank's reasoning was speed. The queue holds small messages ("this file is waiting"), nothing more; Redis does not read a paper or decide a route. Reading and updating a disk-based database for every message is slow, and the difference only becomes visible at thousands of files, not with the nine in the demo. So the split of duties is:

- **Postgres** keeps the durable record: the batch, each document and its status, the extractions and the final state.
- **Redis** holds the work in flight, and is quick to read and write.

> 💡 **Precision note.** Redis is memory-first, but it is not strictly "no disk": it can persist to disk with RDB snapshots and an append-only file (AOF), or run with no persistence at all, which is common when it is used as a cache. In this project the design does not depend on Redis persistence, because Postgres holds the status of every document and the queue can be rebuilt from it.

**Where it lives.** `docker-compose.yml` has a Redis service (published on port 6380 in the Step 5 setup), and the Celery app takes the broker URL from `settings.py` (the Redis URL). The Step 5 branch added these pieces to the Step 4 base, and Mayank showed the switch with `git switch` to the Step 5 branch: the whole code changes to that branch's version instantly, "the beauty of using git properly".

### Redis versus Kafka

A student asked about alternatives (Kafka, SQS, Pub/Sub, Dragonfly). Mayank pulled up a comparison and summarised it:

| | Redis | Kafka (and similar: SQS, Pub/Sub) |
|---|---|---|
| Nature | In-memory data store for very low-latency access, caching and lightweight messaging | Distributed event-streaming platform, built for high throughput |
| Messages | Fast, fire-and-forget style; fine when data volume is small | Durable log; messages can be replayed and read by several consumers |
| Pick it when | Speed matters most and the messages are small | Reliability and replay matter, data is huge, or several systems must consume the same event |
| In this project | Chosen: one consumer (our own workers) and a need for quick pickup | Overkill: a single consuming system, and it adds latency and architecture |

Mayank's summary: use Kafka if an upload must be delivered to *multiple* systems; with a single system and a need for speed, Redis with Celery pushes work directly.

---

## 🧑‍🏭 Celery: Workers That Pull Jobs

**Celery** is a Python task queue: a pool of worker processes pulls jobs from Redis and runs a normal Python function for each one in parallel. A task is just an ordinary function with `@celery_app.task` on top. Redis holds the work; Celery does the work. (Mayank was asked for the difference from a load balancer: a load balancer spreads *network traffic* across servers, while Celery distributes *tasks* across worker processes; they are unrelated tools.)

### Two queues, two worker pools

In `docker-compose.yml` the Celery workers are two services:

- **`worker-reader`** takes files from the `reader` queue. It reads one file at a time per worker (the pool has four, so four files are read at once).
- **`worker-agent`** takes batches from the `agent` queue, and groups and matches them.

### Two tasks

| Task | Runs | Does |
|---|---|---|
| `read_one` | Once per file | Picks the cheapest reader, splits a bundle if there is one, fills and checks the form, saves the result |
| `finalize_batch` | Once per batch | Groups the papers into shipments (Step 3D) and matches each against the master data (Step 3E) |

Task settings Mayank pointed out in `tasks.py` and the Celery app: retries are automatic for retryable errors; **acknowledge late** (a task is removed from the queue only after it finishes); **reject on worker loss** (if a worker is killed, its unfinished task goes back to the queue); results are **not** stored in the broker (they live in Postgres); and the broker's **visibility timeout** is set to 20 seconds for the demo, against a default of 3600 seconds, so that redelivery after a crash can be watched live.

> 💡 **Precision note.** On a Redis broker, Celery redelivers a message that is not acknowledged within the visibility timeout. If a task legitimately runs longer than that timeout, it can be delivered to a second worker and executed twice. In production, set the timeout comfortably above the longest task and keep tasks safe to repeat. Here the file-hash duplicate check from Step 4 already protects against double work on the same file.

---

## 🛠️ Step 5: Building the Worker Tasks

Mayank walked through the code piece by piece (and asked students to read it on their own, since line by line would not fit the class).

**1. The API is the producer.** `POST /batches` saves the upload to Postgres, adds **one message per file** to Redis, naming the file, and returns at once. It never waits for a file to be read, which is why the same upload that took seconds in Step 4 now returns in milliseconds. The comment in `api.py` records the order that matters: **commit to Postgres first, then queue**. A crash in the narrow window between the two leaves a queued row with no task, which the Step 7 views make visible.

**2. `read_one` does the Step 3 work, unchanged.** It loads the file bytes from the storage path saved at upload time, then calls the same read-split-fill-check code as before. Only *where* it runs changes (a worker, not a request). The rules:

- One paper: the document is marked extracted.
- A bundle of several papers: the parent document is marked **split** (terminal for the parent itself), and **each paper becomes its own child document row**, each with its own extraction row. Step 4 never needed this, because everything stayed in one request's memory; a worker has nothing to hold it except the database.
- Every paper's kind and filled form are saved as one extraction row attached to its document, so that a failed or uncertain read can be recovered later.

**3. The last file triggers the next stage.** After each file, the task counts how many documents of the batch are still queued. Only the file that finds **zero remaining** queues `finalize_batch`. In the demo, nine files finished at nearly the same moment, and `finalize_batch` was queued only once.

**4. `finalize_batch` is Step 4's second half.** It gathers every paper's saved extraction row, groups them into shipments, matches each one and writes the shipment and pack rows. The match engine still decides everything; nothing about the logic changed.

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as FastAPI (producer)
    participant P as Postgres
    participant R as Redis queues
    participant W as worker-reader (Celery)
    participant G as worker-agent (Celery)
    U->>A: POST /batches (several files)
    A->>P: save batch and documents (queued)
    A->>R: one message per file (reader queue)
    A-->>U: response in milliseconds
    R->>W: deliver a file message
    W->>P: read, split, fill, check, save extraction rows
    W->>P: any files still queued in this batch?
    P-->>W: none left (only the last file sees this)
    W->>R: add one finalize_batch message (agent queue)
    R->>G: deliver finalize_batch
    G->>P: group, match, write shipments and packs
```

---

## 🔥 Step 5 Live: Killing a Worker Mid-Batch

Mayank switched to the Step 5 branch, ran `make up` and `make demo` (the same commands as before; Docker pulls Redis the first time), and showed the containers: Postgres, Redis, the API, `worker-reader` and `worker-agent`. For the end user nothing changes, because the results are identical; what changes is how the work is done in the back end.

- **Duplicates still work.** Re-uploading files that were already processed returns "0 new, N already seen".
- **Kill test.** With a batch in progress he ran `make kill-reader` (a Makefile target he added that kills the reader worker's container). The worker restarted by itself, the message that had not been acknowledged was delivered again after the visibility timeout, and the whole batch still completed with nothing lost. Around 15 files were still waiting when he killed it. In the short demo timeouts he used, redelivery was visible within seconds.
- **No blocking.** Right after clicking upload, the screen was free again, and reloading the page while a batch runs causes no problem, because everything lives in the back end.

Mayank also built a small **architecture monitor** (a local helper, not part of the repo yet) to show the Redis queue depth and worker states moving, because things happen too fast to see otherwise. He added a delay of two to three seconds per task to slow the demo down. The 51 demo files (the same set used since earlier classes) took a few minutes this way.

```mermaid
flowchart TD
    Q["Redis reader queue<br/>files waiting"] --> W1["Worker takes a message<br/>(not yet acknowledged)"]
    W1 -->|"finishes"| ACK["Acknowledge: message removed"]
    W1 -->|"worker killed"| LOST["No acknowledgement"]
    LOST --> T["Visibility timeout passes<br/>(20 s in the demo, 1 hour by default)"]
    T --> Q
    P[("Postgres<br/>documents and statuses")] -.-> W1
```

**Cost note.** The API cost of the full day of repeated demo runs (vision models are used) was around ₹40; a clean run from scratch is roughly ₹10 to 13. Free or other providers (OpenAI, OpenRouter) also work. Gemini is used here because the project deploys on GCP.

---

## ❓ What Step 5 Still Does Not Do

For Lena, the finance manager, **nothing visible changed**. The system is technically stronger, but a shipment marked *needs review* still shows no reason and no button; nothing stops anyone from approving anything at any amount; nobody is recorded as having decided. Finding a problem and deciding what to do about it are two different jobs, and Step 5 only did the first, in a scalable and fail-proof manner. Mayank also noted the FDE questions to ask the client here: how many papers arrive in a real month-end backlog, and how fast must they clear (nine papers in about 3.7 seconds hints at the answer for a thousand, but the client's numbers decide).

---

## 🧑‍⚖️ Step 6: An Agent That Explains and a Gate That Decides

**Why an agent, and not a bigger `if` statement?** The match engine already names the exact problem and prices it. What it cannot do is write that up for a non-technical reviewer in one paragraph. That is a *language* task, not a code task, so it is the one job given to an LLM agent.

Three rules of the design:

- **An agent can only explain.** It uses a real Gemini call with structured output; it cannot choose the route on its own authority.
- **Code wins ties.** The agent may only move a shipment to a *stricter* route, never a looser one (the check lives in the supervisor and `match.py`). It can never override the match engine and let something through.
- **A real gate follows.** Code decides, then a person signs.

Not added at this step: the main branch's five to seven agents and safety middleware. Mayank walked through `app/agents` on `main` to show them, and said the step branches add only the part needed for the story. The model is swappable through the config (Gemini, Vertex, OpenAI, or a fake model for tests), and he suggested asking any coding assistant to switch providers.

### The approval route

Step 6 adds `POST /shipments/{id}/decide` to the API, taking a decision (approve or reject), a role and an actor. The checks:

1. The shipment must exist; the role and the action must be valid.
2. **The real gate:** if the decision is *approve* and the shipment's payable amount is above the **manager approval threshold** (a setting), the role must be at least finance manager; otherwise the API answers **403**. Rejecting is allowed for lower roles, because rejection does not cost money while approval does.
3. Either way the result is recorded: the shipment's new status plus a review-action row saying who decided.

This mirrors real companies, where a manager's approval limit is smaller than a CFO's, and managers often *try* to approve more than their limit, so the system must enforce it rather than rely on people. (The clerk persona Thomas, who may "feel" he can approve a large amount, must be stopped by the system, not by trust.)

```mermaid
flowchart TD
    D["POST /shipments/id/decide<br/>decision, role, actor"] --> V{"Shipment exists?<br/>Role and decision valid?"}
    V -->|"no"| E["Error"]
    V -->|"yes"| X{"Approving above the<br/>manager threshold?"}
    X -->|"yes, role below finance manager"| F["403: this role may not approve"]
    X -->|"no, or role is allowed"| S["Write new status<br/>and review-action row"]
```

### Step 6 live

The Step 6 stack runs on port 8012 so that several steps can run side by side. A first `make up` hit an error (different students saw different results, Mac versus other systems), so Mayank ran `make reset` (which clears everything, including the database volume), then `make up` and `make demo` separately, which worked.

- The screen now shows an explanation per shipment and a role drop-down with **Approve** and **Reject** buttons.
- Uploading four files produced a PO 4001 shipment marked *investigate* with a payable amount of about 1.2 million against a manager threshold of 500K (the currency was not clear in the recording). As an AP executive, *approve* failed with a 403; as a finance manager it succeeded; the AP executive could still *reject*.
- The explanation is plain language: the SKU was billed for 250 cartons, the warehouse received 238, and the transporter carried 488, which a person can act on, unlike the earlier "quantity mismatch" label.
- A clean shipment (PO 4004) was auto-approved with no agent call.
- In `/docs` Mayank showed that the screen is nothing but these API routes: list the shipments, then call `decide` with an actor and a role.

Still missing, as he listed it: who decided and when is not visible on the screen, no logging, no history, and no way to tell whether a batch is *stuck or just busy*, which is the Step 7 story. He also noted that these demos are a precursor of the richer approval UI on `main`.

---

## 📊 Step 7: Seeing Inside the System

**The question:** "Is it stuck, or just busy? I need a number, not a guess." The IT lead is the person who will ask it, not the finance team, so an FDE must choose how technical to go depending on who is asking: Grafana, Flower, Celery and Redis for the IT lead, plain language for the finance manager.

### What Step 7 adds

- **Structured logs.** Every task binds its batch ID, document ID and file name to the logger before it starts, so each log line says which paper it is about. `make logs` shows the worker logs with timestamps.
- **Metrics (`metrics.py`).** Counters and timers such as documents processed (by type and outcome), packs routed (auto-approve, investigate, human review) and task duration. Celery is a good "source of truth" for them: whenever a task picks up a document, it records a metric.
- **Flower.** A web dashboard for Celery: workers online, queues, each task with its ID, name, runtime and result. It monitors Celery only.
- **Prometheus and Grafana (opt-in, `make monitoring`).** Prometheus collects and stores the metrics as time series; Grafana draws them. They are heavy (the Grafana image alone is large) and are not started by default.
- **Not added:** LangSmith needs its own key, and OpenTelemetry tracing is in the code but not run.

```mermaid
flowchart LR
    API["API process<br/>own metrics"] --> PR["Prometheus<br/>collects and stores time series"]
    WK["Celery workers<br/>own metrics and logs"] --> PR
    PR --> GF["Grafana<br/>dashboards and alerts"]
    WK --> FL["Flower<br/>task and worker view"]
    WK --> LG["Structured logs<br/>make logs"]
    AG["Agent calls"] -.->|"needs a key"| LS["LangSmith<br/>traces, latency, tokens, cost"]
```

**Two places to look, on purpose.** The API and each worker are separate processes with their own metrics, which is why the API's own metrics look nearly empty when work is done by workers; API-level monitoring and code-level logs have to be added separately.

### The tools, and what each is for

| Tool | What it watches | Notes from the class |
|---|---|---|
| Flower | Celery workers and tasks | Open source; shows which worker did what and how long it took; the task UUID links a task to a document |
| Prometheus | Application and system metrics, as time series | Collects and stores; you define what to measure in code |
| Grafana | Dashboards and alerts over Prometheus and other sources | Visualises; alerts (for example, more than N items waiting) can e-mail or message you |
| LangSmith | Agent and LLM calls | Traces each call (system prompt, user message, output, model, temperature, latency, tokens, cost); free to a limit; needs a key; its cost view is separate from your provider bill |
| OpenTelemetry | A standard way to emit traces, metrics and logs | Used in code but not run here, to avoid five tools doing the same job |
| MLflow, Datadog, Dynatrace | Alternatives | MLflow also traces AI calls; Datadog and Dynatrace are general monitoring suites |

For an alerting example, Mayank said Grafana alerts fire from a rule (such as a disk-usage query above 90 percent), with e-mail or Slack as the destination.

### Step 7 live

`make up` brings up Flower and the screen (port 8013); `make monitoring` adds Prometheus and Grafana. Mayank watched Flower's succeeded-task counter climb (228, 229, 231, 232, 233) as he uploaded more files, and read the Grafana panels: documents processed per minute (about 2.2), the 95th percentile task duration (about 4.75 seconds for reading), tokens per minute, and packs routed (auto-approve versus investigate). A reset (`make reset`) emptied everything, and re-running `make demo` repopulated the panels, "the way you should test monitoring".

A student found Grafana empty even after a demo run. Mayank traced it: **the Step 7 API never set the gauges the dashboard reads** (queued, documents and packs). The fix was pushed to the Step 7 branch, and a `git pull` restores the panels. Grafana is meant to be fully shown on `main`.

> 🧠 Mayank's career note: at Goldman Sachs he was first given a project that was mostly watching logs and debugging, and he almost left; but 60 to 70 percent of what he saw flew over his head, and six months of staying with the code and the dashboards made him the person who understood the system. Monitoring skill comes from reading numbers *and being able to explain why a number is high or low*.

---

## ☁️ Preview: The Architecture on `main` and the Cloud

On `main`, Mayank showed the target architecture (to be run on Google Cloud in the next class): a web server and FastAPI; Redis with Celery reading and transcribing documents; the supervisor and other agents with middleware; document storage in a cloud bucket; secret management; **Cloud Trace, Cloud Logging and Cloud Monitoring** (and Flower) in place of Grafana, which stays local; **Terraform** for the infrastructure; and **Kubernetes** for scaling up and down. The PGVector box in that diagram is a leftover from a RAG component he removed, and is not used. LangSmith stays outside GCP: you just give it a key. In the run he did the previous night, the system scaled up as expected, and GKE costs roughly 0.3 per hour (the currency was not stated).

---

## 🗺️ What's Next

- **Next class:** run the project on Google Cloud (Terraform, Kubernetes with auto-scaling, cloud logging and tracing), then wrap up the FDE part, including interview preparation.
- Then **LangGraph** starts, with LangSmith covered in more depth there.
- A RAG project follows later.
- He asked students to revise the Step 5 to 7 code before the next class; slides and step documents in the repo (`STEP.md` per branch) explain each step.

---

## 💬 Live Q&A Highlights

| Question (asked by) | Answer |
|---|---|
| Why Redis and not Postgres for the queue? (chat, Nilima) | Postgres is disk-based and slow for rapid message traffic; Redis is memory-based and fast, while Postgres keeps the final state |
| What if Redis goes down before workers pick a batch up? (chat; Gopikrishnan N) | In-memory tasks can be lost, but every document and its status is in Postgres, so on restart the unfinished ones are re-queued from there |
| Is Redis here used for caching? (Jigar, Gopikrishnan N) | Used as a queue (broker) for tasks, which is loosely a cache; Kafka would be for pub/sub across several consumers |
| Why not Kafka? (chat, Debajyoti Mukhopadhyay) | A single consuming system and a need for speed make Redis simpler and faster; Redis is not streaming here |
| Redis and Celery: is Celery the scheduler? (Debajyoti Mukhopadhyay) | No: Redis holds the tasks, Celery workers pick them up one by one and run the whole chain |
| Celery versus a load balancer? (chat) | A load balancer spreads traffic across servers; Celery distributes Python tasks |
| Why use Celery for reading and not after grouping and matching? (Nilima) | Reading is where thousands of files pile up and where parallelism helps; matching only starts when the whole batch is read |
| Is Redis free? Any cloud alternative? (chat, Vasudev N) | Redis runs locally and in the app's containers; Vasudev noted AWS also offers the Redis-compatible Valkey; Mayank was unsure of Redis's current licensing terms and said to check them |
| What happens if the API crashes right after saving but before queueing? (chat) | The file is saved first and queued after commit; the narrow gap leaves a queued row with no task, which Step 7 views expose |
| What if a bundle or a paper is missing? (chat) | The system works with what it has; a lone invoice is matched against the master data |
| What if I reload while processing, or upload the same files? (Hardik Vora, chat) | No problem: processing happens in the back end, and duplicates are skipped |
| Which API cost did the demo take? (chat) | About ₹40 for the day of repeated runs; about ₹10 to 13 from scratch |
| Why Gemini and not OpenAI? (Rahul Chouhan, chat) | OpenAI works too; Gemini was chosen because the project goes to GCP |
| Can the agent override the match engine? (chat) | Never: code decides, and the agent can only tighten a route |
| What about a pending document in a batch for a PO? (chat) | The system decides from what it has; a missing paper is handled by the final matching step |
| Can we name groups? (chat) | Not in the step branches; `main` has it |
| Do I need to master Prometheus and Grafana? (chat, Venki) | New to the field: focus on agents; with 10 or more years of experience you should know them too |
| Which agent framework should I master? (Venki, Muthuvel) | Go deep on two or three rather than many; LangChain and LangGraph in depth, ADK if you are in the Google ecosystem; LlamaIndex suits RAG |
| Explain LangSmith, Grafana, Prometheus and Flower once more (Alok) | Flower watches Celery; LangSmith traces agent and LLM calls; Prometheus collects metrics and Grafana draws them; Alok's Dynatrace background maps to the same ideas |
| Is the LangSmith screen from this project? (Alok) | The trace came from Mayank's cloud runs, not the local step; he will show it properly on `main` |
| Can Prometheus and Grafana run locally? Free? (Alok) | They are complete open-source applications, not libraries; companies often run shared instances and connect apps to them |
| How does Grafana get its inputs, and where is the code? (Debajyoti Mukhopadhyay) | From `metrics.py`: tasks record counters and timers, Prometheus scrapes them, Grafana displays; nothing is invented by the dashboard |
| OpenTelemetry versus Prometheus (Hardik Vora) | Both collect telemetry but differ; Grafana can sit on OpenTelemetry data too, and OpenTelemetry is the route to distributed traces |
| Can Prometheus track AI calls and LLM cost? (Hardik Vora) | It could with custom metrics, but LLM cost is not automatic; LangSmith, MLflow and cloud tools give cost and tokens by default |
| Are Celery decisions and approvals saved in Postgres? (Hardik Vora) | Statuses and the approval row are in Postgres; the logs and traces can also be saved there |
| Grafana shows nothing in Step 7 (Harshit Goyal, Vasudev N) | A missing gauge hookup in the Step 7 API; fixed and pushed, so `git pull` |
| How are the repo and branches organised? (Mehul H) | One repository with a branch per step (Step 0 to 7, plus a cloud step); clone once and `git switch`, do not make ten folders |
| Can Grafana send alerts? (Merul) | Yes, on rules you set (for example over a threshold) to e-mail or Slack |
| Where would MLflow fit? (Rahul Chouhan) | Not used here; it is another observability tool for AI, with features that overlap LangSmith. Focus on the use case rather than the framework |
| How do I hash chunks in RAG to avoid duplicates? (Rahul Chouhan) | The same idea applies; vector stores (PGVector and others) can hold them, and RAG will be covered in its own project |
| What will the cloud deployment use? (Vasudev N) | Kubernetes for auto-scaling and Terraform for infrastructure, GCP-native monitoring instead of Grafana; Redis, Celery and Postgres stay |
| Does LangSmith add charges beyond the LLM cost? (Venki) | No: it is free up to a limit and only shows the cost of calls you already pay for |
| Do I need OpenTelemetry installed to use LangSmith? (Venki) | No: LangSmith receives events by key from supported frameworks; OpenTelemetry is needed only if you collect traces yourself |
| GCP asked me to upgrade; will I be charged? (Venki) | Free-trial credits no longer cover the Gemini platform service, so upgrading makes it billable; remove the payment method or auto-debit to stay safe |
| Does Terraform manage LangSmith? (Venki) | No: LangSmith runs on its own servers; only GCP services are provisioned |
| New to FastAPI decorators (Venki) | FastAPI was covered in the previous project; read the decorator docs |
| Is Redis a good place to store tasks if it is in-memory? (Gopikrishnan N) | The durable status lives in Postgres, so lost in-memory messages can be re-created |

---

## 🔑 Key Pointers to Remember

- **Make the API accept work, not do it.** Save to Postgres, queue in Redis, return in milliseconds.
- **Redis holds work in flight; Postgres holds the truth.** If Redis loses messages, the database lets you rebuild them.
- **A pool of workers beats one request.** Celery reads four files at once, and the last file queues the next stage once per batch.
- **Late acknowledgement is the safety net.** A killed worker leaves a message unacknowledged, and it is redelivered after the visibility timeout.
- **Plan for repeats.** A task that runs longer than the visibility timeout can run twice; keep tasks safe to repeat (the file-hash check helps).
- **An agent explains; code decides.** The agent can only tighten a route, never loosen it.
- **Approval needs a role gate and a record.** Rejecting is free; approving costs money, so it is limited by role and amount.
- **Monitor with numbers, not guesses.** Logs tell what happened, metrics tell how much, traces tell where time went.
- **Know who is asking.** The IT lead gets Grafana and Flower; the finance manager gets a plain explanation.
- **Use tools that match the use case,** not the longest list of frameworks.
- **Read the code.** If you can explain half of this project in depth, you have a strong interview story.

---

## ✅ Action Items After Class

- [ ] `git pull`, then try Steps 5, 6 and 7 on their branches (`make up`, `make demo`; `make reset` if something looks stale)
- [ ] Run the kill-worker demo yourself and watch the message get redelivered
- [ ] Read `celery_app.py`, `tasks.py`, `api.py` and `metrics.py` on the Step 5 and 7 branches
- [ ] Try approving as an AP executive and as a finance manager on Step 6, and read the decide route in `/docs`
- [ ] Run `make monitoring`, upload files and read the Flower and Grafana panels; use an AI assistant to explain what you see (understand the prompt, do not copy it)
- [ ] Read a short comparison of Redis versus Kafka and the Celery visibility timeout
- [ ] Cap or prepay your API keys and remove auto-debit from GCP billing
- [ ] Revise before the cloud class

---

*📝 Notes compiled from the full Cross-Exam (FDE) class transcript of 22 November 2026, "Queues and Workers, Approvals, and Observability," Agentic AI 3.0 Specialization, Krish Naik Academy. The repository could not be opened while writing, so file and function names come from what was shown and said in class (some spoken names were garbled, and some currency figures in the demo were unclear). The Celery redelivery behaviour and Redis persistence notes were checked against the Celery and Redis documentation.*
