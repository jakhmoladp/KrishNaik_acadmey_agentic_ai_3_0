# 🧭 Cross-Exam (FDE Project) Wrap-Up: Teardown, the Work After Deployment
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~3 hours 50 minutes | **📅 Session:** Sunday, 29 November 2026 (morning class; follows the 28 Nov cloud-deployment class)
**🧩 Project:** Cross-Exam, an FDE-style supplier-paperwork reconciliation system (project conclusion)

---

## 📌 Session Summary
**Notes of this sessions are split into two parts - first covers the cross-exam project and next part covers the LangGraph.**

Topics covered today:

- Why `KEDA` is used alongside the standard Kubernetes autoscaler (recap)
- Tearing down the cloud project: delete the project versus destroy and keep it
- Teardown commands and disabling the deploy workflow
- Why the developer's job ends at deployment and the forward-deployed engineer's does not
- Four kinds of work after launch: research, communication, presentation, handling
- Research: measured results, local versus cloud runs, stronger versus cheaper models
- Questions only the client can answer; the measured / assumed / open board
- Real cost: cloud bill, billing reports, AI spend by agent, model routing
- GKE versus Cloud Run versus virtual machines
- Communication: five stakeholders, who hears what, bad news, tough questions
- Presentation: answer first, the 60-second paragraph, the project story, the one-page brief
- Handling: acceptance, go-live, runbooks, support levels, alert owners, change requests, cost control, handover, retrospectives
- LangGraph kickoff: the Lang family and why an agent loop is not enough
- Graph API core ideas: state, nodes, edges, super-steps and reducers
- First look at a LangGraph agent graph (tools, conditional edge) in a notebook
- Live Q&A

---

## 📰 Quick Updates

- **Slide site.** The slides now live on the Vercel link; the Netlify link will be refreshed when his credits renew on 1 December.
- **Project is concluded.** Mayank said the project is "completely concluded" and asked everyone to run it themselves, at least three or four times: if you genuinely try, there is no reason it will not work. He also asked people to rename it before putting it on a CV, so that several people do not list the same "Cross-Exam" project.
- **His new teaching app.** The LangGraph slides were drawn in a self-built whiteboard-style application (images, drawing on top of diagrams, dark mode, focus mode, an icon pack), made over about three weeks with his team using Claude. He is considering releasing it as a product and cannot share it as is; the slides will be shared.
- **Material to come.** Jupyter notebooks for LangGraph will be pushed to the main course GitHub repository (he said "by tomorrow", and to email him if they do not appear). He asked everyone to run them before the next class so that class time is not spent on basics. He also asked for a volunteer to raise a pull request with notes and transcripts, which had lapsed during the project classes.
- **Coupons.** Dictation-tool coupons were again not available; a discount code for the January system-design course will be looked at the following week (remind him).
- **Other plans.** He is writing a book on agentic AI (with a publisher, half done), and has a planned video on harness engineering where he builds his own Claude-Code-style agent.

---

## ⚖️ Recap: Why KEDA?

Answering a question from the previous class, Mayank explained that normal Kubernetes autoscaling (the Horizontal Pod Autoscaler) adds pods when usage, such as CPU at about 80 percent, reaches a limit. KEDA, the event-driven autoscaler, works alongside it and scales on other conditions, such as queue length or a schedule. His example was a company adding capacity before month end, a sale day or New Year, because reactive scaling can be slow and cause hiccups. KEDA is not mandatory: plain HPA also works. He told people to read the KEDA page for the full picture.

---

## 🧹 Tearing Down the Cloud Project

Running the system is half the skill; stopping it cleanly is the other half. Mayank had already deleted his own project, and showed the state in the GCP console ("scheduled for deletion"), plus the Terraform bucket gone with it. Re-applying Terraform on a half-deleted setup gave the same "29 to add, 4 to import" result seen the day before, because Terraform tracks what it created.

**Two ways to take it down:**

1. **Delete the whole project.** Everything inside goes with it. Simplest and what he recommends for a practice project.
2. **Destroy everything inside the project but keep the project.** Useful when you want to reuse the same project ID later, since a deleted project's name and ID become unavailable.

He also stressed that Cloud SQL, Memorystore (Redis), Cloud NAT and the CPU and memory requested by pods are charged even when idle, so leaving them running costs money regardless of use.

```mermaid
flowchart TD
    A["Finished with the cloud exercise"] --> B{"Reuse the same project ID later?"}
    B -->|"No"| C["Delete the project:<br/>gcloud projects delete PROJECT_ID"]
    B -->|"Yes"| D["Stop the app, remove ingress and jobs,<br/>terraform destroy, delete state bucket"]
    C --> E["Everything inside shuts down;<br/>describe shows DELETE_REQUESTED"]
    D --> F["Project stays, billable resources gone"]
    E --> G["Disable the deploy workflow in GitHub Actions"]
    F --> G
```

**Command shape he showed** (run from Cloud Shell, with your own project ID): `gcloud projects describe <project-id>` to check state, then `gcloud projects delete <project-id>` and confirm. Deletion can be undone for a while (an undelete command exists); after the recovery window, the project is permanently removed and its ID cannot be used again. Google's documentation matches this: a shut-down project sits in a 30-day recovery period, and once fully deleted its ID can't be reused.

**Do not forget GitHub.** Deleting the project does not clean up the repository. If the deploy workflow stays enabled, anyone can re-run it against a project that no longer exists, so disable `deploy.yml` (or switch off Actions) in the repository settings. Leftover clusters can be found with simple commands; Mayank's advice was to ask Claude, ChatGPT or the GCP console's built-in assistant for them rather than memorise them.

> 💡 **Student tip (Vasudev N).** When he ran `terraform destroy` without deleting the project, it stopped at Cloud SQL because a deletion-protection flag was true by default in `data.tf`. Setting it to false let the destroy finish. Mayank said the commands he supplied should also work, and that AI is the quickest way to adapt them.

---

## 🧑‍💼 Why the Forward-Deployed Engineer's Job Does Not End at Deployment

Mayank asked the class to name the role they were practising: FDE. As an AI developer, the job ended with a deployed, scaled, CI/CD-managed system. A forward-deployed engineer must also make sure it is trusted, adopted and owned, which is why he spent the rest of the first half on the skills nobody usually teaches. In his words, a FDE is like a mini-CTO: it is not enough to build; you also handle how it is used, presented and maintained. He added that an FDE needs all the skills of an agentic AI engineer, so the two overlap heavily, and that the project differed from a typical developer project because decisions were discussed from the business side at each step, such as month-end volume leading to autoscaling.

A deployed system proves only that it runs. Four kinds of work decide whether anyone trusts and uses it, and they form a loop:

```mermaid
flowchart LR
    R["Research<br/>Is it good enough? Evidence, misses, limits, cost"] --> C["Communication<br/>Who needs to hear what"]
    C --> P["Presentation<br/>Decision, evidence, gap, ask"]
    P --> H["Handling<br/>Acceptance, go-live, ownership, change"]
    H --> R
```

He moved quickly on purpose because the slides are detailed; the aim was to make sure the ideas are known.

---

## 🔬 Research: Is It Good Enough, and How Do We Know?

Research continues after the build: score the system, find where it misses, and state what the evidence does not show.

- **Measure against a baseline.** In the demo set, five measures were agreed before any result (problems caught, false alarms, whether a person was needed, AI cost, time). On the cloud run the system caught all 8 planted problem types; on the local run it caught 7 of 8. Mayank's point: quote both numbers, not only the best one and not only the worst, because the stakeholder decision depends on an honest picture.
- **A stronger model is not automatically the fix.** He tested reading the purchase orders with a cheaper model and with a stronger one. The stronger model cost about 4.3 times as much per read and was no more correct on the paper that failed. The robust fix was a rule in code that rejects an impossible order number and turns a silent miss into a visible one. A failure that appears rarely is harder to test, so it deserves a code guard rather than hope. Many people believe a bigger model fixes everything; this is a mindset to avoid.
- **What the evidence does not show.** The client is invented; there is no real login; the sample is small; very long documents (the limit is around 60,000 characters) and several invoices per order were not covered.
- **The practical way to build trust.** Run the system in parallel with the client's manual month-end process for a couple of months, compare results, and use that to earn the stakeholders' confidence before relying on it.

### Questions only the client can answer

How many papers on the busiest day; worker and rate limits (these set KEDA's maximum replicas, requests per minute and the cost estimate); who may approve what; where must data stay; which system records the payment; how wrong is too wrong; who answers an alert at night. As a developer you would not chase these answers; as an FDE you do. They were asked during requirement gathering, and the point now is to revisit and confirm them with the real system in hand.

There was also an exercise in the slides: sort each claim into *measured*, *assumed* or *open* (for instance, "a pod needs about 3 vCPU" is assumed, "the agent pool grew and 28 tasks waited" was measured, and "month-end volume fits the current limit" is open).

---

## 💰 Real Cost

Mayank had kept a separate run going for roughly a day to see the bill. The cost shown for that run covered the cloud services only (GKE Autopilot pods, Cloud SQL, Memorystore Redis, Cloud NAT), not the Gemini API calls, which ran through his own key; projected over a full month it comes to tens of thousands of rupees (the spoken figures for the exact amounts were garbled in the recording, so treat the slide as the source). The sensible order of magnitude, he said, is "tens of thousands a month, not hundreds, not lakhs", and this will be higher in a real company with heavier traffic. Comparing the estimate with the real bill after the first full week of real use replaces assumptions with measurements. Monthly bill = cloud charges + API cost + any other costs involved.

- **Where to see it.** The GCP billing reports show cost by service (Kubernetes Engine, Cloud SQL and so on), with promotional credits and discounts visible, so you can extract and extrapolate.
- **AI spend by agent.** The project records which agent spent the AI money; a dashboard for it is possible. With companies spending heavily on AI, this breakdown matters in startups and large firms alike. Mayank noted that bigger companies have contracts and are post-paid, and some teams do not look much at the bill when speed matters.
- **Move the model into the cloud.** Calling Gemini through Vertex AI would bring the AI spend inside the same cloud account, which is the proper long-term way; a student asked about authentication, and Mayank said Vertex can be used without an API key once authenticated, but credit rules vary and may require paying, which is why he did not use it in class.
- **Model routing.** Small, mid and strong models are configured in the environment example, and each agent is assigned a model by its job (the heaviest agent gets the strong one). The model getter is a function, so any router can be plugged in. Dynamic routing at run time was not needed because he knows exactly what each agent does; he would use it only when the job difficulty is unknown in advance.

### Choosing where to run it

Mayank's rule of thumb: Cloud Run is fine for a normal backend that scales on its own with no tension after deployment; GKE is better when the application may grow a lot and you need control (parts scaled, restarted or taken down separately). A single virtual machine does not scale itself, so for work like simple cron jobs a plain Linux VM is a perfectly good choice. To add precision: AWS EC2 can also scale out automatically through Auto Scaling groups, and AWS container services (ECS with Fargate) offer a managed route, so the real decision is how much of the infrastructure you want to manage yourself. His next project will run on AWS, and he is no longer doing new work on GCP.

---

## 📣 Communication: Same Facts, Different Words

The project has five fictional stakeholders, and the slides show how information should flow among them:

| Person (role) | What they care about |
|---|---|
| The warehouse | Receives goods; affected by delays |
| Thomas (AP clerk) | Daily user; his work is being automated, so value and workload matter |
| Lena (finance manager) | Approver for payments above the limit; cares about safety and proof |
| Daniel (IT lead) | Owns the system, access and night-time alerts; cares about safety and easy undo |
| Meera (head of finance, sponsor) | Funds and approves change requests; cares about time, money and value |

Mayank drew on his experience at a large investment bank, where communication was as big a part of the job as the technical work. Main lessons from the slides:

- **Facts stay the same; words and the ask change.** For example, the public web address has no login yet. To the sponsor you say that anyone who finds the address could approve a payment as a manager, so you recommend keeping the web closed until sign-in is in place, and ask for a yes on a known piece of work. To the IT lead you talk about trusted headers and the identity-aware proxy. To the clerk you say the screen is reachable only from the test setup until sign-in arrives. This is why the deployment kept the public web switched off.
- **Right owner for each message.** The approval limit (5 lakh rupees in the demo) goes to the finance manager, not the sponsor; change requests go to the sponsor; technical requests and access go to the IT lead. A RACI-style chart (responsible, accountable, consulted, informed) says who does, who is answerable, who is consulted and who is told. Mayank noted he sees people address the wrong person often.
- **Weekly update.** Subject, the decision needed, what is done, what was measured, what is open, what is next.
- **Bad news.** State it plainly, without hiding the first attempt and without blame. His examples: a planted problem was missed (a scan was read but the order was not found), or the deploy workflow sat queued because Actions had been switched off. Say what happened, what was fixed, and how it is prevented.
- **Tough questions.** "Why isn't it 100 percent?" ("The model will improve" is a weak answer: reading a scan is never perfectly certain, which is why uncertain items stop for a person.) "Where does the data go?" (answer concretely, not "it is all secure"). "Will month end scale?" (workers scale with the queue, and the shared rate limit and peak volume are still untested.)
- **Pressure in the room.** If the sponsor says "switch it on today," avoid a bare "no" (it ends the conversation) and a blind "yes" (it carries open risk). Find the real goal behind the request, then offer a smaller yes, such as a demo on generated papers or a private run beside the clerk.

Mayank also answered chat questions here: OAuth is not needed for Cross-Exam because nothing external is being connected and a simple login or role-based access is enough; networking knowledge is system-design basics, expected to the depth the project needs.

```mermaid
flowchart TD
    A["Alert fires or request arrives"] --> B{"What is it?"}
    B -->|"API errors, database down"| D["Daniel, IT lead"]
    B -->|"Daily AI spend over budget"| M["Meera, head of finance"]
    B -->|"Prompt injection detected"| DT["Daniel reviews the guard,<br/>Thomas contacts the supplier"]
    B -->|"Payment above the limit"| L["Lena, finance manager approves"]
    B -->|"Change request or go-live decision"| M
```

---

## 🎤 Presentation: Answer First

Mayank called presentation a skill that matters even more in the age of agents, because someone has to present the findings.

- **Answer first.** The listener should know why they are in the room before they learn how anything works. Order: the decision you want, the evidence (measured, with the run and what went worse), the gap (what is still open), and the ask (one name, one answer). With one minute, give the decision and the ask; with ten, walk through all of it. Leave out the build history and tool names the listener does not use.
- **The 60-second paragraph.** Five sentences: the ask; evidence from the run (55 documents in the cloud, every planted problem type caught, about a tenth of a cent of AI cost each, and what went worse); the open item (no sign-in on the screen); and what a yes starts. Mayank read the sample aloud to show how little room there is for filler.
- **The project as a story.** Problem and stakes (at month end, thousands of papers arrive and a person compares each by hand), then the eight-step journey where each step was added for a reason. It makes a strong 30-minute review.
- **One-page brief and demo.** The demo in four moves: prepare, show the work, show the control, show the proof. If the demo breaks, know the likely causes: slow reading because of the shared request-per-minute limit (use a small batch) or no approve buttons because every shipment was already decided (reset and load a fresh batch with the make commands).
- **Options instead of yes or no.** Different people weigh the same option differently, so lay out four options and say what each stakeholder will value.
- **A path with gates.** The proposal moves forward only when the gate before it is met: sponsor-funded sign-in; hardening done; an acceptance number agreed; a number of real shipments compared in parallel; client accepts the shadow result; an owner and a backup named for each alert. The closing ask: approve the sign-in work, agree the acceptance number, name the alert owners.

---

## 🛠️ Handling: Making It Owned After Go-Live

This stage is how a project survives after launch.

- **Acceptance.** Ten orders with known answers: the system has to agree with the ground truth on the missing, stale, repeated and clean cases.
- **Go live and know how to stop.** Deploy with Terraform apply and the CI/CD workflow; verify with evaluation against ground truth; turn the public web on with the GitHub variable only once login is in place; watch cost and behaviour for the first days; and write the stop order (remove ingress, apply, destroy).
- **Runbooks.** Mayank asked who knew what a runbook is and urged everyone to learn it, since you can show runbooks on a CV and a reviewer will see quickly whether you did the project in depth. A project without handled failure paths "is not a real project", because when it fails nobody knows where to go. Teardown commands in the slides ("find the real state first": the state bucket, describe the cluster, plan a destroy) become runbook entries.
- **Support levels.** Stop-the-line (a wrong payment could go out, or the database is down) goes to the IT lead and the sponsor. Delayed work (queue backed up) goes to the IT lead, same working day, and the clerk is told the expected delay. One wrong item goes first to the clerk, then the IT lead handles it by hand and logs the paper as a test case. A wish or caution is logged for the next review as a change request.
- **Alert owners.** Each alert has a named owner. Daily AI spend above budget goes to the sponsor; API 500 errors and Cloud SQL unavailability go to the IT lead; prompt injection goes to both the IT lead (to check the guard) and the clerk (who contacts the supplier). An alert with no named owner controls nothing. For each fired alert the table lists the first check, for example logs and redeploy for API errors, and the injection-guard middleware for suspicious text.
- **Change after go-live.** Every request is triaged into three paths: a bug (fix it through the normal fix path), a change to existing behaviour (write the change down, then work on it), or a new capability (go back to research and scope it from scratch). Examples given: an executive being able to approve above the limit is a bug; raising the approval limit is a change; reading purchase orders directly from the ERP or handling several deliveries per order is a new capability.
- **New model or prompt.** Never swap it and be happy. Test, score against ground truth, compare quality, cost and time, and then ship or keep. A newer model can be cheaper per token yet use more tokens, and leaderboard claims do not always hold; prompts are version-controlled too. (Asked whether the MD could change the model after deployment: yes, but through the real checks, QA and testing.)
- **Cost control.** A daily budget alert; never pay twice for the same read (caching); a shared rate limit; a nightly quality check that records a snapshot so drift is visible; switch off what is idle (database, Redis, NAT bill even when idle); keep the teardown order written down; small model first and escalate hard cases to the strong one.
- **Handover.** The repository, runbooks and known limitations, read aloud with the client so each limitation has an owner and an accepted risk. Secrets and API keys live only in secret storage. Mayank mentioned the recent critical vulnerabilities in AI tooling (the LiteLLM one as an example) and said to keep key alerts set. Then an evaluation report and a decision report (what was decided, by whom, what is open), so a newcomer can see why it was built that way.
- **Retrospectives.** After the first week (what went wrong, did alerts fire), after the first month end, and after a full quarter (quality trend, change requests, who actually uses it).

```mermaid
flowchart TD
    N["New request after go-live"] --> Q{"What kind is it?"}
    Q -->|"It is broken or not doing what it promised"| B["Bug: fix through the normal fix path"]
    Q -->|"It should work differently"| CH["Change: write the change request, then work on it"]
    Q -->|"It should do something new"| NC["New capability: back to research and scoping"]
    N2["New model or prompt released"] --> T["Test, score against ground truth,<br/>compare quality, cost and time"]
    T --> S{"Better overall?"}
    S -->|"Yes"| SH["Ship"]
    S -->|"No"| K["Keep the current one"]
```

---

## 🧱 LangGraph Kickoff: From an Agent Loop to a Graph You Control

After the break, at about 10:00, Mayank started LangGraph. He first confirmed that everyone had run the earlier work and asked for a lot of participation from here on: he can teach LangGraph in two days or two months, and he is taking a medium-depth approach, with project-assisted learning on these frameworks after RAG. He is using LangGraph 1.x (his slide said 1.2) with Python 3.11 or later, plus LangSmith. He reminded people to keep the official documentation open when learning any framework.

### The Lang family

The official description he read out: LangGraph is a low-level orchestration framework and runtime for long-running, stateful agents; you define a workflow as a graph of shared state, nodes and edges, and you can mix deterministic steps with LLM-driven steps in the same graph.

```mermaid
flowchart BT
    LG["LangGraph<br/>Foundation: state, nodes, edges, persistence"]
    LC["LangChain<br/>create_agent, tools, middleware<br/>built on LangGraph"]
    DA["Deep Agents<br/>Batteries included: planning, file system"]
    LS["LangSmith<br/>Tracing, evaluation, deployment, Studio"]
    LG --> LC --> DA
    LS -.->|"watches all three"| LG
    LS -.-> LC
    LS -.-> DA
```

Mayank gave a kitchen analogy: LangGraph is your own kitchen where you control the smallest detail; LangChain is a premix where the ingredients are ready but you can still adjust some things (it is still made in the same kitchen); Deep Agents is a complete meal where you change almost nothing. Because LangChain's `create_agent` runs on LangGraph underneath (it builds a graph in the background), LangGraph does not need LangChain. Using LangChain first is the gentler route because it is more abstracted. A student asked whether LangGraph is an alternative to LangChain: no, LangChain is built on top of it. He also said LangGraph is used heavily in production, and that LangGraph is comparable to agent frameworks such as ADK or AutoGen, not to a cloud platform such as GCP.

### Why an agent loop is not enough

The standard agent loop (model, then a tool, then the model again, until done) is what LangChain's `create_agent` and Claude's own agent loop use. It falls short when you need:

- a step that must **always** run, deterministic and not left to the model's choice (a policy check or an audit log); in a loop you could only force this with middleware or hooks, which gets awkward;
- **parallel branches** (fan out to several nodes in one step and merge the results);
- **remember and resume** (persistence, restarting from the middle);
- **streaming** tokens and state updates as the graph runs;
- **waiting for a person** (human in the loop), where a plain loop gives no easy way to stop.

In short, the loop is *model decides everything*; a graph lets you combine rules and AI. His second analogy: a kitchen floor plan with stations and the pass; the plan says where a ticket goes next, and LangGraph is the kitchen that runs it, saving progress and able to pause and resume. A workflow is code with predetermined paths (any code you write is a workflow, he said), an agent defines its own path, and a LangGraph graph can hold both.

In the live visual demo, he ran a workflow (start, check, route, answer) and an agent graph (the model calling tools several times in a loop) in the same app.

### Where it applies (answered later in Q&A)

For any application where an agent sits beside your own functions: Cross-Exam could have been orchestrated in LangGraph, with the read-then-agent steps as nodes rather than hand-written calls.

---

## 🕸️ The Graph API: State, Nodes, Edges

The core of LangGraph is the Graph API. Mayank walked through the documentation's definitions and then a visual demonstration:

| Piece | What it is | Kitchen picture |
|---|---|---|
| **State** | A shared snapshot of the application, usually a typed schema (the "sticky note" every node can read and update) | The order ticket on the rail |
| **Node** | A function that reads state, does work and returns updates | A station: grill, pastry, packing |
| **Edge** | A fixed or conditional transition that decides the next node | The path a ticket takes |

Build order: define the state, add nodes, add edges, **compile**, then **invoke**. Nodes do the work and edges decide what runs next; nodes return only the **update**, never the whole state. Compiling checks the graph's structure. Two special tools were previewed: `Send` (dynamically invoke a node, for fan-out) and `Command` (update state while routing to the next node, including resuming after an interrupt).

**First graph (a reconstruction of the walkthrough; the official quickstart has the exact version).** He mocked the model with a function that returns an AI message saying "hello world", wired `START` to that node and the node to `END`, compiled, and invoked it with a human message "hi":

```python
from langgraph.graph import StateGraph, MessagesState, START, END

def mock_llm(state: MessagesState):
    return {"messages": [{"role": "ai", "content": "hello world"}]}

graph = StateGraph(MessagesState)
graph.add_node(mock_llm)
graph.add_edge(START, "mock_llm")
graph.add_edge("mock_llm", END)
graph = graph.compile()

graph.invoke({"messages": [{"role": "user", "content": "hi!"}]})
```

### Super-steps

LangGraph runs graphs by message passing, in the style of Google's Pregel system, in discrete **super-steps**. Nodes that run in parallel share one super-step; nodes that run in sequence use separate ones. A node becomes active when it receives input on an incoming edge; after the step, nodes with no pending message become inactive, and the run ends when every node is inactive and nothing is in transit.

### State, channels and reducers

State is stored in **channels**, one per key of the schema. By default a channel keeps the **last value** (an update overwrites). A **reducer** changes how an update is merged, for example appending to a list, which matters when parallel nodes write to the same key. State therefore has two parts: the schema declaring the channels, and optional reducers. In the demonstration (a reconstruction of the idea he showed in his app, using a typed dictionary):

```python
import operator
from typing import Annotated
from typing_extensions import TypedDict

class State(TypedDict):
    foo: int                                   # default: last value wins
    bar: Annotated[list[str], operator.add]    # reducer: updates are appended
```

Running node A and node B, and then running A several times, showed `foo` being replaced each time while `bar` kept growing. By default the input and output schema match the full state; they can be narrowed (to come later). A single state exists per graph run. State can be a `TypedDict`, a dataclass or a Pydantic model; he used `TypedDict` for simplicity and will explain the differences separately.

### An agent as a graph

Mayank then showed the standard tool-calling agent, built as a graph, first on slides and then in a notebook (Claude Sonnet at temperature 0, with three tools: multiply, add and divide):

1. Bind the tools to the model so it can choose which to call.
2. Define a state with the message list and a counter of LLM calls.
3. `llm_call` node: invokes the model with a system message plus all previous messages in the state and increments the counter.
4. `tool_node`: runs the requested tool and returns its result.
5. A conditional-edge function (`should_continue`) routes to the tool node if the model made a tool call, otherwise to the end.
6. Build the graph: add the two nodes, `START` to `llm_call`, the conditional edge, tool node back to `llm_call`, compile, and invoke.

Drawing the compiled graph showed `start → llm_call → (tool_node ↔ llm_call) → end`, exactly the agent loop expressed as a graph.

```mermaid
flowchart LR
    S(["START"]) --> L["llm_call"]
    L --> D{"should_continue:<br/>did the model call a tool?"}
    D -->|"Yes"| T["tool_node"]
    T --> L
    D -->|"No"| E(["END"])
```

Mayank closed by saying he will give notebooks that students must run before the next class, and that the visual style will continue because LangGraph is a visual framework.

---

## 🗺️ What's Next

- **Next weekend:** continue LangGraph; persistence, breakpoints and resuming, `MessagesState` versus custom state, and the remaining reducer and schema details are to come. Deep Agents is easy once LangChain and LangGraph are clear.
- **Notebooks** for LangGraph arrive in the course GitHub repository; a recording-style delivery is more likely than a project for LangGraph itself, and projects follow RAG.
- **Security and governance** will be taught separately, after LangGraph, because they relate to agents in general rather than to LangGraph.
- **Later:** evaluation (after a few more frameworks), AWS-based projects, and the January AI system-design course (evenings, tentatively about 8 to 11 pm, likely starting around 10 January; inference engineering is expected to be taught by a co-instructor, and Mayank covers the opening and the closing end-to-end projects).

---

## 💬 Live Q&A Highlights

| Question (asked by) | Answer |
|---|---|
| Why use KEDA in Kubernetes? Is it mandatory? (Rahul, chat) | It scales on events or schedules, not only CPU or memory, for example before month end; plain HPA works too, so it is not required |
| Why GKE and not Cloud Run? When GKE versus Cloud Run versus EC2? (Dinesh, Abhinav, chat) | Cloud Run for a simple self-scaling backend; GKE for large, controllable systems; a plain VM is fine for cron-type work (note that EC2 Auto Scaling groups can scale too, and ECS or Fargate are the managed AWS route) |
| How are dev, test and prod handled in CI/CD, and does infra capacity differ? (Soop, chat) | CI/CD is tied to a branch or environment, so several tracks are fine; infra can start similar and later differ (he has run lower environments on two pods with no autoscaling) |
| How was the Google cost calculated? (Vinodh, chat) | Took the 21-hour run and read cost per service from the GCP billing reports; the AI key cost is separate |
| How is routing between small and large models done, and can it be dynamic? (Murthy, Pila) | Models are set in the environment example, assigned per agent by job; the model getter is a function so a router can be added, but it is unnecessary when the job is known |
| Does the project need OAuth? Do I need networking knowledge? (chat) | No OAuth: a simple login or role-based access is enough; networking is system-design basics, expected to the depth the project needs |
| Can we change the model after deployment? (Murthy) | Yes, through real checks: test, score against ground truth, compare, then ship or keep |
| Which model is best for different tasks? (Aminas, chat) | The question has moved on to how you harness the model; harness engineering matters more than the model choice |
| Extra features to add to Cross-Exam? (Harshit Goyal) | Login first (role-based access), admin-created users and an admin dashboard, parallel agents, support for multiple invoices; the original client project later made such enhancements and he may share them |
| If an invoice is already cached and the other documents arrive later, what is reprocessed? (Harshit Goyal) | The unchanged invoice comes from the cache; only the new documents are processed, and results are recombined by PO number |
| What should we revise for the next class? (Farhan Patel) | Revise LangChain quickly from your notes, then work through the LangGraph notebooks |
| Should I join the AI system design course? Is it mandatory? (Farhan Patel, Swathi, Gopikrishnan N, Debajyoti) | Nothing is mandatory; it suits people who want to design more advanced AI systems, covers AI-specific design and projects (functional and non-functional requirements, scaling) rather than frameworks, and expects basic system-design knowledge; it runs in the evening |
| Can Vertex AI be used without API keys? (Debajyoti) | Yes once authenticated, but credits may not apply and it may cost money |
| When will LangGraph notebooks be shared? (Debajyoti) | In the course GitHub repository, expected the next day; email him if missing |
| Breakpoints inside a node? When to use message state versus custom state? (Rahul Chouhan) | Both come in upcoming classes; Deep Agents will be simple once LangChain and LangGraph are understood |
| How do we implement RBAC in Cross-Exam? (Murthy, Swathi) | First define roles from the domain; then add login, authentication tokens and headers to the API, role checks in the backend, and schema and UI changes across many files; upload the project to Claude and ask rather than expecting a fixed file list |
| Is Docker or Kubernetes always required? Is Terraform optional? (Murthy) | Not fixed: containers run in pods here, but other tools exist; you need some infrastructure-as-code tool for a proper project, Terraform being a good choice |
| How do we handle a production break, or wrong document picked? (Murthy) | Follow the normal debug lifecycle: check logs and Cloud Trace first, reproduce the upload, find why the wrong document is chosen, fix on a dev branch while production keeps running |
| How do we measure latency and predict AI cost? (Murthy) | Latency per API with Grafana or Datadog, quoting P95 and the like, since AI is only a part of the system; for cost watch the trend and alerts, since cost is cost whether it comes from AI or anywhere else |
| Can LangGraph provide agent identity, IAM, gateways and registries like GCP? (Swathi) | No: GCP is a managed platform, LangGraph is a framework (comparable to ADK); governance in LangGraph would be compliance, audit and gateway-style controls |
| How should I prepare for a security and governance interview? (Swathi) | Read about security in AI systems and know governance tooling such as LangSmith; do not overdo it |
| Is the Graph API the same as a REST API? (Venki) | No, it is LangGraph's own interface for building graphs; a node is any function that executes (a Python function, a tool or a sub-process) |
| What is a reducer? (Venki) | The rule for how a state key is updated: state is a whiteboard, the reducer says whether an update overwrites or appends |
| `TypedDict` versus Pydantic for state? Is it the same as a knowledge graph? (Venki) | Choose Pydantic when you want more validation; a knowledge graph is a different thing |
| What is a schema? (Venki) | A structure (data types, fields), for example a JSON, SQL or Pydantic schema; Mayank added that it is a basic concept to be solid on |
| Does LangSmith trace ordinary functions, and what about KubeRay? (Venki) | LangSmith traces agent steps by default; normal function timing belongs to monitoring such as Prometheus; he had not used KubeRay and would need to read about it |
| Where is LangGraph used in real applications, and is there any performance difference with LangChain? (Hardik Vora) | Anywhere AI sits beside your own functions; LangChain is built on LangGraph so performance is the same, and Cross-Exam itself could be orchestrated in LangGraph |
| My deployed app stalls at 75 percent and Flower shows two failed jobs (Vasudev N) | Check that the AI key has credit; send the error by email or share the screen next time |
| What does LangSmith do in this project, and where do logs come from? (Vasudev N) | LangSmith traces the agent calls only; logs and Cloud Trace are separate; the user name shown in the screen is a front-end label that can be changed |
| Can governance be done with middleware? (Basavanna Olekar, for two classmates) | Yes: before-model, after-model and tool-wrapping middleware plus prompts can enforce permissions, privacy and audit, and cloud roles can be passed into middleware; Mayank agreed it is another way of doing the same thing |
| How is LangGraph different from LangChain or Deep Agents, and which should I pick? (chat) | LangGraph is the lowest-level control layer; LangChain is abstracted on top; Deep Agents is higher still; use LangChain when you just need to control the model, LangGraph when you need to control the whole flow |

---

## 🔑 Key Pointers to Remember

- **Stopping is a skill.** Delete the project (simplest) or destroy inside it (keeps the ID); then disable the deploy workflow so nobody redeploys into the void.
- **Idle still costs.** Cloud SQL, Redis, NAT and requested pod CPU and memory are billed even when idle.
- **Report both numbers.** Quote the best and the worst run, against a baseline fixed before the results.
- **A stronger model is not the fix.** A code rule that makes a rare miss visible beat a model costing about 4.3 times more.
- **A developer's job ends at deployment; an FDE's does not.** Research, communication, presentation and handling decide whether it is used.
- **Facts stay, words change.** Tailor the ask to each stakeholder, and never hide bad news.
- **Answer first.** Decision, evidence, gap, ask; the 60-second paragraph is the test.
- **Every alert needs a named owner** (and a backup), or it controls nothing.
- **Triage requests:** bug, change, or new capability.
- **Test before swapping a model or prompt.**

---

## ✅ Action Items After Class

- [ ] Run the Cross-Exam project end to end three or four times, then **tear down** the cloud project and disable the deploy workflow
- [ ] Rename the project before adding it to your CV, and practise explaining the runbook, the stakeholders and the 60-second paragraph
- [ ] Do the measured / assumed / open exercise on the slides
- [ ] Read the KEDA documentation page, and the GCP billing reports for your own run
- [ ] Revise LangChain from your notes (tools, middleware, agent loop)

---

*📝 Notes compiled from the full 29 November 2026 class transcript, "Cross-Exam Wrap-Up (Teardown, After Deployment) and LangGraph Kickoff," Agentic AI 3.0 Specialization, Krish Naik Academy. The slides and repository were not available while writing, so the code samples are labelled reconstructions and exact cost figures follow the spoken numbers, some of which were unclear in the recording.*
