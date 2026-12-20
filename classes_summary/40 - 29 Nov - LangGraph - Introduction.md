# 🧭 Start of LangGraph
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~3 hours 50 minutes | **📅 Session:** Sunday, 29 November 2026
**🧩 Project:** First LangGraph session

---
## Reference Material
- Github Codebase: https://github.com/mayank953/Live-Class-2026/tree/main/modules/08-langgraph
- Mayank's Summary Notes for LangGraph: 
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-11-29-closing-the-crossexam-project-starting-langgraph.md

---

## 📌 Session Summary
**These notes are the second part of the session covering the introduction of LangGraph.**

Topics covered:

- LangGraph kickoff: the Lang family and why an agent loop is not enough
- Graph API core ideas: state, nodes, edges, super-steps and reducers
- First look at a LangGraph agent graph (tools, conditional edge) in a notebook
- Live Q&A

---

## 📰 Quick Updates

- **His new teaching app.** The LangGraph slides were drawn in a self-built whiteboard-style application (images, drawing on top of diagrams, dark mode, focus mode, an icon pack), made over about three weeks with his team using Claude. He is considering releasing it as a product and cannot share it as is; the slides will be shared.
- **Material to come.** Jupyter notebooks for LangGraph will be pushed to the main course GitHub repository (he said "by tomorrow", and to email him if they do not appear). He asked everyone to run them before the next class so that class time is not spent on basics. He also asked for a volunteer to raise a pull request with notes and transcripts, which had lapsed during the project classes.
- **Coupons.** Dictation-tool coupons were again not available; a discount code for the January system-design course will be looked at the following week (remind him).
- **Other plans.** He is writing a book on agentic AI (with a publisher, half done), and has a planned video on harness engineering where he builds his own Claude-Code-style agent.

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
| When will LangGraph notebooks be shared? (Debajyoti) | In the course GitHub repository, expected the next day; email him if missing |
| Breakpoints inside a node? When to use message state versus custom state? (Rahul Chouhan) | Both come in upcoming classes; Deep Agents will be simple once LangChain and LangGraph are understood |
| Can LangGraph provide agent identity, IAM, gateways and registries like GCP? (Swathi) | No: GCP is a managed platform, LangGraph is a framework (comparable to ADK); governance in LangGraph would be compliance, audit and gateway-style controls |
| How should I prepare for a security and governance interview? (Swathi) | Read about security in AI systems and know governance tooling such as LangSmith; do not overdo it |
| Is the Graph API the same as a REST API? (Venki) | No, it is LangGraph's own interface for building graphs; a node is any function that executes (a Python function, a tool or a sub-process) |
| What is a reducer? (Venki) | The rule for how a state key is updated: state is a whiteboard, the reducer says whether an update overwrites or appends |
| `TypedDict` versus Pydantic for state? Is it the same as a knowledge graph? (Venki) | Choose Pydantic when you want more validation; a knowledge graph is a different thing |
| What is a schema? (Venki) | A structure (data types, fields), for example a JSON, SQL or Pydantic schema; Mayank added that it is a basic concept to be solid on |
| Does LangSmith trace ordinary functions, and what about KubeRay? (Venki) | LangSmith traces agent steps by default; normal function timing belongs to monitoring such as Prometheus; he had not used KubeRay and would need to read about it |
| Where is LangGraph used in real applications, and is there any performance difference with LangChain? (Hardik Vora) | Anywhere AI sits beside your own functions; LangChain is built on LangGraph so performance is the same, and Cross-Exam itself could be orchestrated in LangGraph |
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
- **LangGraph = the lowest-level layer of the Lang family;** LangChain and Deep Agents are built on it, and LangSmith watches all three.
- **Graph = state + nodes + edges;** nodes return partial updates, edges decide what runs next, reducers decide how updates merge.
- **Use LangGraph when you need always-run steps, parallel branches, persistence, streaming or human-in-the-loop.**

---

## ✅ Action Items After Class

- [ ] Run the Cross-Exam project end to end three or four times, then **tear down** the cloud project and disable the deploy workflow
- [ ] Rename the project before adding it to your CV, and practise explaining the runbook, the stakeholders and the 60-second paragraph
- [ ] Do the measured / assumed / open exercise on the slides
- [ ] Read the KEDA documentation page, and the GCP billing reports for your own run
- [ ] Revise LangChain from your notes (tools, middleware, agent loop)
- [ ] Open the LangGraph documentation (Graph API) alongside the notebooks, and run them before the next class
- [ ] Practise the first graph (`START → node → END`) and the state-with-reducer example until the "sticky note" idea is clear
- [ ] Brush up on schemas, `TypedDict` versus Pydantic, and basic system design if you plan to join the January course
- [ ] If you can, volunteer a pull request with the class notes and transcripts for the course repository

---

*📝 Notes compiled from the full 29 November 2026 class transcript, "Cross-Exam Wrap-Up (Teardown, After Deployment) and LangGraph Kickoff," Agentic AI 3.0 Specialization, Krish Naik Academy. The slides and repository were not available while writing, so the code samples are labelled reconstructions and exact cost figures follow the spoken numbers, some of which were unclear in the recording.*
