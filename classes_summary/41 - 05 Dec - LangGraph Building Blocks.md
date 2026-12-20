# 🕸️ LangGraph Building Blocks: State, Nodes, Edges, Reducers and Conditional Routing
### 📋 Agentic AI 3.0 Specialization (Agent Ops) | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~3 hours 35 minutes | **📅 Session:** Saturday, 5 December 2026 (second LangGraph class)

---
## Reference Material
- Github Codebase: https://github.com/mayank953/Live-Class-2026/tree/main/modules/08-langgraph
- Mayank's Summary Notes for LangGraph: 
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-11-29-closing-the-crossexam-project-starting-langgraph.md
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-05-langgraph-building-blocks-state-nodes-and-edges.md
---

## 📌 Session Summary

Topics covered today:

- Where the batch stands and the road map ahead (RAG, A2A, observability, other frameworks)
- Recap of the Lang family and why `create_agent` is just a graph
- The three building blocks of a graph: state, nodes, edges
- Defining state with `TypedDict` (and dataclass or Pydantic alternatives)
- Nodes as plain functions that return partial updates
- `StateGraph`, `add_node`, `START`, `END` and normal edges
- The `add_sequence` shortcut and what `compile` checks
- `invoke` versus `stream` (and the v1 versus v2 stream format)
- Reducers and how state updates merge (`operator.add`)
- Conditional edges, routing functions and path maps
- Conditional entry points and the other edge types
- Loops and the recursion limit
- What a node can receive: state, config (`RunnableConfig`) and runtime
- Visualising a graph (`show_graph`, PNG and Mermaid)
- Preview of subgraphs, human in the loop, control flow and a help-desk project
- Live Q&A

---

## 📰 Quick Updates

- **Start time.** After a student pointed out that a fifth of the audience joins late, Mayank agreed to start sharp at 8:00 from the next class (he usually sits waiting anyway).
- **Recordings.** A student could not play November recordings in the learning app; the suggestion was to try the Brave browser, and otherwise email support. Mayank confirmed all sessions up to 29 November are available (the app has three sections, so check the next folder).
- **Notebooks.** The LangGraph notebooks are in the course GitHub repository under the `Langraph notebooks` folder (the Foundations section). He fixed a path issue during the break and pushed missing files. The environment uses `uv` (`uv sync` from the project file); until the right environment was selected, one cell failed with "no module named langgraph". He expects people to run the notebooks before class, because they were written after executing the code and explain everything step by step.
- **Slides.** The slide deck cannot be shared as a link: it is a custom app on his local machine, and Netlify and Vercel credits have run out. He is working out a way to host or export it.
- **Extra classes.** He plans additional morning classes in the last week of December (excluding 25 December), about three hours each, possibly starting at 7:00 for people who go to the office. Next day's class may run about four hours. Concerns should be emailed.
- **Other courses and content.** The AI system design course opens next month; a long live session (8 to 9 hours) on AI system design may happen later that week, and a coupon is to follow. Content for the Claude certification path will wait until the exam changes on 7 December; he plans to cover all five exams and may interview a friend who has taken them.
- **Opportunities.** His agency has two projects coming up (a real business use case with dashboards for a company, and a Grok-style application for themselves). He may hire a couple of people on a paid freelance basis, not full-time, and will offer references from the batch first.
- **How his teaching app was built.** He built the diagramming app with Fable first, switching to Opus, with part of the coding done in Codex.
- **WhisperFlow coupon.** The referral link he shared had expired for one student; a fresh one is promised for the next class (a new sign-up ID may be needed to get the free months).

---

## 🧭 Where the Batch Stands and What Comes Next

Mayank put the batch at about 50 percent complete and walked through the road map:

```mermaid
flowchart LR
    A["Agent basics"] --> B["LangChain in depth"]
    B --> C["MCP, architecture to design"]
    C --> D["Two projects:<br/>Meridian AI, Cross-Exam"]
    D --> E["LangGraph<br/>now, 2 to 3 more classes"]
    E --> F["RAG with an advanced project<br/>from about mid December"]
    F --> G["From January: A2A, monitoring,<br/>observability, evaluation"]
    G --> H["Other frameworks, project-assisted:<br/>Claude and OpenAI agent SDKs, ADK, CrewAI, AutoGen"]
```

- LangChain was given the biggest chunk because depth in one framework makes later frameworks easy ("like languages": the better you know one, the better you understand the next).
- RAG is taught as an applied topic, with a separate in-depth project; RAG evaluation (such as RAGAS) belongs there. The later framework projects will use AWS and Azure where it fits. A2A is a separate protocol that LangChain can support but which gets its own treatment.
- The course will finish in roughly February to March (about 8 to 9 months in all), and the content is never really "complete".
- **His main advice:** do not wait for the course to end. Revise, put the projects on your CV, and start interviewing; you will be surprised how much you know. "The concepts are not the moat; the depth is."

---

## 🔁 Recap: The Lang Family and `create_agent`

Mayank revisited last class briefly. LangGraph is the foundation where you control everything; LangChain sits on top, with prefabricated pieces snapped together by `create_agent`; Deep Agents is the nearly ready-made layer above; and LangSmith is a separate application that lets you inspect each of them (a student asked, and he confirmed it is not built on LangChain).

Points he stressed:

- `create_agent` is itself a LangGraph graph: a loop between the model and its tools, plus middleware. This is the "agent harness": a model alone is not the deal-breaker any more, because models are close in ability. Claude Code is his example, since it works well with Sonnet, Haiku, Opus or even third-party models.
- A **workflow** runs steps one after another; an **agent** loops between model and tools. LangGraph can hold both in one graph.
- Because LangChain is built on LangGraph, installing LangChain always installs LangGraph, and versions are normally kept in step.
- Both are used in companies; move to LangGraph when you need more control and dependencies between steps. It is not "faster", it is only that LangChain is easier to learn.
- Why state is explicit in LangGraph: it is where checkpoints and the remembered values live (the same idea existed in LangChain).

---

## 🧱 The Three Building Blocks

From the Graph API documentation, a graph is built from **state**, **nodes** and **edges**. Mayank kept the kitchen picture from last time:

| Piece | Meaning | Kitchen picture |
|---|---|---|
| State | A shared snapshot of the application, usually a typed schema | The order ticket on the rail, which every station can read and write |
| Node | A function that reads state, does work and returns updates | A station: grill, pastry, packing |
| Edge | A fixed or conditional transition that decides the next node | The path the ticket takes |

He expected nodes and edges to be comfortable for anyone who has met graphs (BFS, DFS, directed and undirected graphs) in data structures. The recipe is: define state, add nodes, add edges, **compile**, then **invoke**.

The running example was a small restaurant order graph, built step by step in the notebook with a visual `show_graph` helper after every change so that the diagram grew as the code did.

### State

State is what the graph remembers while it runs: one shared ticket every node can read and write. It is defined once as a class: a `TypedDict` (his default, and the documentation's first choice; dataclass and Pydantic work too, and are used when you need defaults or validation). In the notebook, the order had three string keys: customer, item and status, starting as a "new" salad order. A `TypedDict` is only a description for type checkers; at runtime the state is an ordinary Python dictionary, read with square brackets. State holds plain keys and values, not business objects. Which keys to include is a design decision that becomes easier through projects.

### Nodes

A node is a plain Python function (sync or async) that receives the whole state and returns a dictionary of only the keys it changed, or an empty dictionary when nothing changed. It can call a model, a tool or an API, or just compute; a node can even create an agent inside itself, which is how LangChain and LangGraph coexist. In the example, `take_order` returns the status "taken" and `cook` returns the status "cooking" the item.

(The documentation also lets a node return a `Command`, which updates state and routes at once; Mayank said it comes later with control flow.)

Rules he demonstrated by running the cells:

- The node name must be **unique**; adding the same name twice raises an error.
- `START` and `END` are reserved names and cannot be used for nodes.
- If you omit a name, the function name is used.
- A function that is never connected is simply not executed (an orphan node), so connect everything; an edge that points to a node that does not exist, or a graph with no edge from `START`, is caught at compile time.

### Edges, `START` and `END`

`START` is a virtual node that delivers the user input; `END` is the terminal one. The entry point is simply a normal edge from `START` to the first node. He drew the graph after each `add_edge` call so that the audience could see the flow appear: an edge between two nodes means data can move and they can run one after another. A note he made twice: you add an edge *between* nodes; you do not "add a node as an edge". A node loop is also possible, as long as a limit is set (below). A "common node" that updates state after every other node is a valid pattern; the state is shared, so there is no confusion.

### `add_sequence`, the shortcut

For a straight line of nodes, `add_sequence([take_order, cook])` adds the nodes and the edges between them in one call (you still add the edge from `START`). It is a convenience, not a new idea; the explicit form was kept for teaching.

### Compile, `invoke` and `stream`

You must compile the graph before invoking or streaming it, as with any code: structural problems are caught here, not at run time. `invoke` takes the starting state and returns the **final state** (in the example the status ended as "cooking salad", having passed through "taken"). `stream` runs the same graph but shows what **each node returned, one node at a time**, which is what you want for progress and for debugging. Either way the final state is the same.

He then showed the `version` argument of `stream`: with v1 you get the raw per-node output; with v2 each chunk also carries a **type** (what kind of event, for example an update) and a **namespace** (`ns`), plus the payload under `data`. The namespace only becomes useful with subgraphs, where it says which subgraph produced the update. He recommends v2, noting that "version" here is the format of the stream, not the LangGraph version. (In the official documentation, v2 streaming requires LangGraph 1.1 or later, and each part has `type`, `ns` and `data` keys.)

```mermaid
sequenceDiagram
    participant U as Caller
    participant G as Compiled graph
    participant N as Nodes
    U->>G: invoke(initial state)
    G->>N: take_order then cook
    N-->>G: partial updates merged into state
    G-->>U: final state only
    U->>G: stream(initial state)
    G->>N: take_order then cook
    N-->>U: update from take_order
    N-->>U: update from cook
```

---

## ➕ Reducers: How Updates Merge

By default, an update to a key **replaces** the old value (the last value wins), which is why the status simply kept being overwritten. A **reducer** changes how a key is merged. State therefore has two parts: a schema declaring the keys (channels), and optional reducers saying how each key's updates combine. Nodes return partial updates; LangGraph applies them through each key's reducer.

The notebook example (reconstructed from the walkthrough; the official Graph API page has the same pattern) used one overwritten number and one appended list:

```python
import operator
from typing import Annotated
from typing_extensions import TypedDict

class State(TypedDict):
    foo: int                                  # no reducer: replaced on every update
    bar: Annotated[list[str], operator.add]   # reducer: new items are added to the list
```

Node A returns `foo` as 1 and an item for `bar`; node B returns `foo` as 2 and its own item. Starting from `foo` 0 and `bar` containing "start", running A then B gives `foo` 2 and `bar` growing with each node's item; without the reducer, `bar` would just be B's value. His interactive diagram let people run node A or B repeatedly: running A again leaves `foo` at 1 (replaced) while `bar` keeps growing. He put a quiz to the chat ("what is the final value of foo after running B again?") and was disappointed by the many wrong answers; the point is that overwrite and append behave differently per key.

(Precisely, `operator.add` on two lists concatenates the new list onto the existing one.) Reducers matter most when parallel nodes write to the same key, since something must say how to combine their results. Each key has its own independent reducer. Whether a node can "append or replace" is therefore decided by the reducer, not by the node.

---

## 🔀 Conditional Edges and Routing

A conditional edge replaces a fixed next step with a decision. A **routing function** receives the current state and returns the name of the next node. In the example, `route_order` returns either `make_dessert` or `cook` (annotated with `Literal` so that only those values are allowed): if the word "dessert" appears in the order item it returns `make_dessert`, otherwise `cook`.

```mermaid
flowchart LR
    S(["START"]) --> T["take_order"]
    T --> R{"route_order<br/>conditional edge"}
    R -->|"item is a dessert"| D["make_dessert"]
    R -->|"anything else"| C["cook"]
    D --> E(["END"])
    C --> E
```

Mayank's view: this is ordinary `if`/`else` that you already write in code; LangGraph's value is that it manages state and execution around that logic in a framework instead of leaving you to wire it by hand. Practical points:

- The routing function is **an edge**, not a node. It is added with `add_conditional_edges`, not `add_node`, so it does not appear as a box in the drawn graph. (Mallika suggested drawing conditional edges as diamonds like a flowchart; he kept the tool's native drawing so that it matches what LangGraph itself renders.) Not every function is a node: it depends on how it is added to the graph.
- It can return any number of destinations (three, four, and so on) and can be based on any logic, including calling a model.
- **Path map.** Instead of returning node names, the routing function can return a simple label, and a dictionary (the path map) translates labels to nodes: for example "main" goes to `cook` and "sweet" goes to `make_dessert`. This is useful when the same function (say, `check_refund`) is reused in several places, so you do not have to change it to return a different node name each time. He compared it to a traffic signal. A path map is optional if the function already returns exact node names.
- Use either static edges or dynamic routing from a given node; do not mix them, because mixing can run both paths (he noted this again before the `Command` topic).

### Conditional entry point

The decision can also be made at the very start: `add_conditional_edges(START, route, ...)` chooses the first node, for example to take, modify or delete an order.

### The edge types, side by side

| Edge type | How it is added | Use |
|---|---|---|
| Normal edge | `add_edge(a, b)` | Fixed next step |
| Sequence | `add_sequence([...])` | Straight line of nodes in one call |
| Entry point | `add_edge(START, first_node)` | Where the graph starts |
| Conditional edge | `add_conditional_edges(node, route)` | Routing function returns the next node |
| Conditional with path map | the same plus a label-to-node dictionary | Reusable routers |
| Conditional entry point | `add_conditional_edges(START, route)` | Choose the first node |
| Edge to `END` | `add_edge(node, END)` or the router returns `END` | Finish |
| Loop | a conditional edge that returns the same node | Repeat until a condition |

---

## 🔄 Loops and the Recursion Limit

A conditional edge may return the node it came from, which makes a loop. In the notebook, an `increment` node adds one to a counter and a `keep_going` branch returns `increment` while the counter is below 3 and `END` otherwise; invoked from 0, it runs three times and then stops. Mayank also pointed out that the routing function in the restaurant graph could have returned `take_order` when the item was empty, which would loop back to ordering.

```mermaid
flowchart LR
    S(["START"]) --> I["increment"]
    I --> K{"keep_going:<br/>counter below 3?"}
    K -->|"Yes"| I
    K -->|"No"| E(["END"])
```

Loops need a safety net. When he made the loop condition "below 100" but invoked with a recursion limit of 5, the run stopped with an error saying the recursion limit of 5 was reached without hitting a stop condition, and that it can be increased with the `recursion_limit` config key. For precision: the limit counts the number of steps in a run (super-steps), not the number of times one particular node may run. The same error is also how you discover accidental infinite loops.

---

## 🎒 What a Node Can Receive: State, Config and Runtime

Nodes always receive the **state** as the first argument, but they can also ask for two more things:

- **Config** (a `RunnableConfig`): configuration for the run, such as the thread ID, tags, metadata, recursion limit, maximum concurrency and any custom values under `configurable`. Mayank's summary: it is just configuration, specific to the whole running graph.
- **Runtime:** a runtime object with the **context** (for example a customer name), the store, a stream writer, execution info and related helpers (such as server info, heartbeat and the previous return value for a thread).

His reasoning for the split: not everything a run needs belongs in the graph state. A customer name that does not change during a run can be passed as runtime context instead of "polluting" state, which is why the example invokes with an empty customer in state but supplies "Mayank" through the runtime context (declared with a `context_schema` when the graph is built). The notebook showed one node using config and another using runtime, wired with `add_sequence`, and an async version run with `ainvoke`. He added that LangChain agents get the same runtime and config because they run on LangGraph, and recalled the earlier classes on runtime and middleware. Config and runtime are separate objects, and neither is part of the state.

---

## 🖼️ Visualising the Graph

A `show_graph` helper (defined at the top of the notebook) draws the compiled graph as a PNG or prints it as Mermaid text, using the framework's own drawing. It is mainly for development: you see how the graph was actually assembled, whether the edges are what you intended, and you can put the diagram in your own documents. It does not change how the graph runs, and it is a one-way tool from code to picture. Mermaid text from a chatbot is a different thing, though it uses the same diagram language.

---

## 🧪 One Last Example and What Is Coming

To close, he rebuilt the documentation's hello-world graph: a mock model node that always returns an AI message "hello world", `START` to that node to `END`, compile and invoke (the same pattern as the previous class). Still to come, per Mayank: subgraphs (where namespaces matter), human in the loop, the `Command` function, parallel execution (calling two nodes at once) and the control-flow patterns, and a **help-desk project** (complaint, refund and other specialist desks routed by a graph).

---

## 🗺️ What's Next

- **Tomorrow:** continue LangGraph (possibly a longer class); more control flow, subgraphs, human in the loop and the project.
- **Then RAG** (a long project, from around mid-December), followed in January by A2A, observability and monitoring, evaluation and the other agent frameworks.
- **Extra holiday-week classes** in the last week of December, if the batch is comfortable with it.
- **Content from Mayank:** an AI system design live session, Claude certification content after 7 December, and replies to the many emails he owes.

---

## 💬 Live Q&A Highlights

| Question (asked by) | Answer |
|---|---|
| Which is used in larger projects, LangChain or LangGraph? (Rakesh, chat) | Both; move to LangGraph when you need more control and dependencies between steps |
| Is A2A supported by LangChain? (chat) | A2A is a separate protocol that LangChain can support; it will be taught separately |
| Why do we create state explicitly in LangGraph? (chat) | State is where checkpoints and remembered values live; it existed in LangChain too |
| Is RAG a sub-part of agents, and does the design course clash with this one? (Shanky, Anju) | RAG is applied in agent systems and gets its own project later; the design course runs at night IST, so there is no clash |
| Can I create a loop between nodes? (chat) | Yes, with a limit on how many steps the loop may run |
| What happens to a node that is never connected? (chat) | An unconnected node is never executed; a graph with no edge from START or an edge to a missing node fails at compile time |
| Do I have to give a node name? (chat) | No; the function name is used by default, but names must be unique |
| What does `version="v2"` mean in `stream`? What are type and ns? (chat; Mayank addressed Priya and Vivek) | v2 returns a typed event (type, namespace, data) instead of the raw update; the namespace says which subgraph an event came from, which matters later |
| Can a common node update state, and do nodes only return dictionaries? (Vigneshwar) | Yes to a shared update node; nodes return a dictionary of updates (or a `Command`, covered later) |
| Can a node update or append state? (chat) | The reducer decides: replace by default, append or anything else if you define it |
| What is the difference between config and runtime? What goes where? (chat; Mayank addressed Priya) | Config is run-wide configuration (thread ID, tags, recursion limit); runtime carries run-specific context, store and stream writer; neither lives in the state |
| Why is `route_order` not shown in the graph? Is it a node? Why a conditional edge at all? (Murthy, Deepika and others) | It is an edge's routing function, not a node, so it is drawn as the edge, not as a box |
| Can we return something other than a dictionary from a node? (chat) | Normally a dictionary of updates; a `Command` is the other option, covered later |
| Can I use LangGraph for Cross-Exam, and where to use it in projects? (Rahul Chouhan, Hardik Vora) | Yes, orchestration like Cross-Exam could be a LangGraph graph; use it where several agent calls, plain functions and logic depend on each other, such as help desks with specialist desks sharing state; for a simple agent, LangChain is enough |
| How does LangGraph decide which node runs next? (avinash singh) | You define it: edges and routing functions in your own code, much like graph problems in data structures; it can contain subgraphs inside a main graph |
| Does LangGraph lower token cost since it is code heavy? (Hardik Vora) | No: LLM calls cost the same either way; the benefit is control, state sharing and structure |
| Is the thread ID only for tracking? Why is customer blank in state but set in context? (Hardik Vora) | Thread ID and tags go in config; the customer is passed through runtime context rather than state because it does not change during the run (he said he would revisit the notebook example) |
| Would async nodes be more efficient? (Hardik Vora) | Only if steps can run in parallel without depending on each other; the example only shows the syntax |
| Why default to LangGraph, and when is it a poor fit? (Venki) | It handles everything but adds complexity; for a simple single agent, LangChain is better, and the only real downside is the extra work |
| Does state mean the chat session history? (Venki) | State is whatever schema you define for the shared data (for example order and status); it can hold messages, but it is not automatically the chat history |
| Is LangSmith built on LangChain, and are versions in sync? (Venki) | LangSmith is a separate application; LangChain uses LangGraph internally, so versions normally move together |
| Is the graph visualisation for analysis only, or can I generate code from a diagram? (Venki, Hardik Vora) | Mainly for seeing how the code you wrote is structured during development; the graph executes either way |
| How do I use Claude Code for impact analysis on a large legacy Java code base and MCP? (Rashim Pathak) | Give Claude Code the repositories with good context and ask for impact analysis; do not rely on chunking each function; ask for flow charts of the code instead |
| Which tools for code-base questions, and show where config is passed (Basavanna Olekar) | Kiro, Cursor, Claude all work with folder access; Claude did better for him. On config: Mayank showed the thread ID and tags passed at invoke time |
| Can I prepare for the Architect Foundations certification this month? (Rajeswari) | Yes, about 70 to 80 percent of the concepts (MCP, multi-agent, harness) are covered; his own content waits for the 7 December exam update |
| Do I need to implement the Cross-Exam flow in LangGraph? (Rahul Chouhan) | Not necessarily; use LangGraph when there is multi-step logic with agents and plain functions; for simple logic it is overkill |

---

## 🔑 Key Pointers to Remember

- **A graph is state, nodes and edges.** State is the shared ticket, nodes are functions, edges decide what runs next.
- **Nodes return partial updates,** only the keys they changed; an empty dictionary means no change.
- **Without a reducer an update replaces the value.** A reducer such as `operator.add` appends instead; it matters most with parallel nodes.
- **Names must be unique, and `START` and `END` are reserved.**
- **Compile before you run;** it catches missing nodes and missing entry points.
- **`invoke` gives the final state; `stream` gives each node's update.** Prefer the v2 format for typed events.
- **A routing function is an edge, not a node.** Use a path map to translate labels into node names.
- **Do not mix static and dynamic edges from the same node.**
- **Loops need a limit.** The recursion limit caps the total steps and raises an error if there is no stop condition.
- **Config is for run-wide settings, runtime is for run-specific context,** and neither is part of state.
- **`create_agent` is a graph;** LangGraph is for when you need control, not for every use case.
- **Do not wait for the course to end;** projects, depth and interviews now.

---

## ✅ Action Items After Class

- [ ] Run the LangGraph Foundations notebooks yourself (`uv sync`, then each cell) before the next class
- [ ] Rebuild the order graph from scratch: define state, add nodes, add edges, compile, invoke and stream
- [ ] Run the reducer example and predict the final values before running node B twice
- [ ] Add a conditional edge with a path map to a graph of your own, then add a loop and trigger the recursion limit on purpose
- [ ] Read the Graph API documentation page and the config and runtime reference pages
- [ ] Revise `TypedDict` versus dataclass versus Pydantic, and the middleware and runtime classes in LangChain
- [ ] Email Mayank any concern about the extra holiday-week classes
- [ ] Update your CV with the projects and start applying to interviews

---

*📝 Notes compiled from the full 5 December 2026 class transcript, "LangGraph Building Blocks," Agentic AI 3.0 Specialization (Agent Ops), Krish Naik Academy. The slides and notebooks were not available while writing, so the two code samples are reconstructions of what was walked through and some students' names in the Q&A were garbled in the recording.*
