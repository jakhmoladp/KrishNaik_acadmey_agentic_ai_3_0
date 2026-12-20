# 🛎️ LangGraph Help-Desk Project: `create_agent` as a Graph, Routing, LangSmith Tracing, Studio and Agent Chat UI
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~3 hours 45 minutes | **📅 Session:** Sunday, 6 December 2026 (third LangGraph class)

---
## Reference Material
- Github Codebase: https://github.com/mayank953/Live-Class-2026/tree/main/modules/08-langgraph
- Mayank's Summary Notes for LangGraph: 
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-11-29-closing-the-crossexam-project-starting-langgraph.md
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-05-langgraph-building-blocks-state-nodes-and-edges.md
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-06-langgraph-foundations-help-desk-graph-and.md
---

## 📌 Session Summary

Topics covered today:

- Recap: LangChain is built on LangGraph
- Rebuilding the `create_agent` loop by hand as a LangGraph graph (`bind_tools`, tool node, conditional edge)
- Comparing the hand-built graph with `create_agent` and middleware drawn with `show_graph`
- When to choose LangChain versus LangGraph
- Help-desk project: use case and design-first thinking (router, agent, rules in code, plain LLM)
- Extending `MessagesState` with `intent` and `order_id`
- LLM-as-router with structured output (Pydantic `Route`) and the routing conditional edge
- Tracker agent node with `bind_tools`, prebuilt `ToolNode` and `tools_condition`
- Deterministic refund-policy node (rules in code, no LLM)
- General-reply node and wiring the full graph
- Testing nodes in isolation, `invoke` versus `stream`
- LangSmith tracing: setup, environments, traces, latency and P50/P90/P99
- Reducing latency in a graph
- LangSmith Studio with a local Agent Server (`langgraph dev`)
- Agent Chat UI (Next.js) against the local server
- Preview of what is next (control flow, memory, human in the loop, subgraphs, capstone)
- Live Q&A

---

## 📰 Quick Updates

- **Health and timing.** Mayank was a little under the weather (it has turned cold in Bangalore) and had planned to keep the class short, but the project ran the full length. He promised to extend next weekend's class to make up for it.
- **Emails.** He said everyone who emailed would get a reply that day.
- **Hand-holding, once.** Because many people struggled with last class's material, he ran the notebook live, line by line, and said this is a one-off: he expects the notebooks to be revised before class.
- **Notebooks and slides.** The code for this class is in the course repository, in the `Langraph notebooks` folder under Foundations (the help-desk file). The slide deck is a custom app on his local machine, so he will try to export it this week; the notebooks contain everything that was shown.
- **A side tool.** He built a small app, "Claude Pulse", that shows which Claude sessions are running and pings him with a sound when a job finishes. He is thinking of open-sourcing it.
- **Whiteboard app.** A student suggested a speed slider for the animations; he will add it.
- **Recordings.** All November and December recordings are available; if one seems missing, check the chapter selection, because they are split by chapter.
- **Models used in the demo.** He used a cheap "Luna" model instead of the expensive "Sol" one, set through an environment variable (model names are as spoken in class).

---

## 🔁 Recap: LangChain Is Built on LangGraph

Mayank opened by pointing back to the first lines of the LangChain documentation: LangChain is for a highly customisable harness that is easy to tailor, and LangGraph is the low-level orchestration layer underneath. The point of the exercise was to show, in code, that LangChain's `create_agent` is just a graph.

### Rebuilding the agent loop as a graph

He took the documented "agent from scratch" example and walked through it in Colab. In plain terms:

- **State** holds the messages (appended with a reducer) and a count of LLM calls.
- **`llm_call` node** calls a model that has been bound to its tools with `bind_tools`, so the model knows which tools exist and can say "call `add` with these arguments".
- **`tool_node`** reads the last message (index `-1`), looks up each requested tool by name, invokes it, and appends a tool message carrying the tool-call ID.
- **`should_continue`** is a conditional edge: if the last model message contains tool calls it goes to the tool node, otherwise to `END`.
- The edge **from the tool node back to the LLM is fixed**: whatever tool ran, the result always goes back to the model, which decides whether more work is needed.

```mermaid
flowchart LR
    S(["START"]) --> L["llm_call<br/>model with bound tools"]
    L --> C{"should_continue<br/>tool call in last message?"}
    C -->|"Yes"| T["tool_node<br/>run tool, append tool message"]
    C -->|"No"| E(["END"])
    T --> L
```

In the live run he asked "add 3 and 4": the first model call returned a tool call for `add`, the tool message came back with 7, and a second model call produced the final answer, so two LLM calls in total. (He first printed the raw model reply to show the tool-call arguments and call ID, and fixed a `temperature` error by dropping that argument, since the model did not support it.)

### The same thing from `create_agent`

He then imported `create_agent` from `langchain.agents`, passed a model and the same three tools (add, multiply, divide) and called `show_graph`. The picture had `start`, `model`, `tools` and `end`, with conditional edges, matching what had just been built by hand. He noted that LangChain also has an option to return a tool's output straight to the user, which in graph terms simply makes the tool-to-model edge conditional.

Takeaway: the agent loop was always a graph; LangChain hides it. This is why people who learn LangGraph in an hour "never have the confidence": seeing the abstraction removed is what builds it.

### Middleware is graph structure too

To show that middleware just changes the graph, he drew agents created with different built-in middleware (a model-call limit, then a tool-call limit, a custom logging middleware, and others). The nodes appeared before and after the model; with a call-limit middleware there was a conditional edge to `END` once the limit was reached; and adding tools to the agent changed the drawn graph again. His exercise for students: take every LangChain agent you have written and call `show_graph` on it.

He also answered several in-flow questions here (see the Q&A table): the system prompt comes from the code you write; a response format is sent to the model as part of the request (not a code-level trick); an agent has one state, not several.

### LangChain or LangGraph?

| Situation | His guidance |
|---|---|
| Simple agent loop | `create_agent` in LangChain |
| Complex loops, extra nodes before/after the model, other agents in between, fine control over routing and state | LangGraph |
| A graph with no model call at all | Possible, but he would then use plain Python |
| Using both in one project | Fine, if you have a good reason for each |

LangChain is easier to learn first because it hides detail, "like learning to cook with ready ingredients before starting from raw material". He also said a graph cannot be changed inside `create_agent`, while in LangGraph you can add a node anywhere.

---

## 🛎️ The Help-Desk Project

Mayank was explicit that this is a "project-assisted learning" example, not a full end-to-end project (those come later), so some business logic is deliberately simple. The use case is a food-delivery support desk (FoodieDesk) that receives three kinds of message:

| Message | What it needs | Kind of step |
|---|---|---|
| "Where is my order FD2041?" | Look the order up and answer with real data | **Agent** with tools |
| "FD2041 is late, I want a refund" | The same rules applied identically every time | **Rules in code**, no model |
| "Do you deliver after midnight?" | A short answer, no order data | **Plain LLM call**, no tools |

His central argument: one `create_agent` with one big prompt could answer all three, but it might apply refund rules differently each time or route a request to the wrong place. A graph sends each message to the right station. This is a case LangChain "can't easily handle", because you cannot change its graph.

The design came from the official "Thinking in the Graph API" page (he recommends reading it in full): break the process into discrete nodes, describe the decisions and transitions, and connect everything through shared state.

```mermaid
flowchart LR
    S(["START"]) --> CL["classify<br/>LLM router, structured output"]
    CL --> R{"route_by_intent"}
    R -->|"track_order"| TO["track_order<br/>agent step"]
    R -->|"refund"| RP["refund_policy<br/>rules in code"]
    R -->|"other"| GR["general_reply<br/>plain LLM"]
    TO --> TC{"tools_condition"}
    TC -->|"tool call"| TN["tools<br/>ToolNode"]
    TC -->|"no tool call"| E(["END"])
    TN --> TO
    RP --> E
    GR --> E
```

### Design table (who reads and writes what)

- **classify** (LLM step) writes `intent` and `order_id`; it adds nothing to the chat messages.
- **track_order** (agent step) reads the messages and writes messages (model replies and tool calls).
- **tools** (prebuilt tool node) reads the last message's tool calls and writes tool messages.
- **refund_policy** (code) reads the order ID and writes a message.
- **general_reply** (LLM, no tools) reads messages and writes a message.

A design point he made: customer-level data such as a customer ID belongs in the runtime config, not in state; state only holds what nodes read and write.

### State: extending `MessagesState`

The state class extends LangGraph's ready-made `MessagesState` (which already has an annotated `messages` key with the `add_messages` reducer) and adds two keys, `intent` and `order_id`. He stressed this as basic inheritance, and used it as an interview example: you may use AI to write code, but you should be able to answer "where did `messages` come from?" (it is inherited) and why reusing the prebuilt class is good practice (no repeated logic, and messages are already handled). `MessagesState` and Pydantic's `BaseModel` are not comparable things: one is LangGraph's built-in state class, the other is Pydantic's base class for data models.

A reconstruction from the walkthrough (not copied from the notebook):

```python
from langgraph.graph import MessagesState

class HelpDeskState(MessagesState):
    intent: str
    order_id: str | None
```

### Data and tools

A small dictionary stood in for the order database: three orders with customer, restaurant, status, rider, ETA, total, minutes late and a damaged flag. Mayank noted that in a real system this would be SQL, Redis or similar, and that in LangGraph swapping it is easy because the tool is only a function. Two `@tool` functions were defined, `get_order_status` (upper-cases the ID and returns its status) and `get_rider_location` (rider and ETA minutes), and tested directly first, because tools are plain functions underneath.

### The router node: LLM with structured output

The `classify` node asks a model for a structured answer instead of free text. It uses a Pydantic model for the result, with the intent restricted to three values via `Literal` (track order, refund or other) and an optional order ID, then calls the model's structured-output wrapper:

```python
# Reconstruction from the walkthrough
class Route(BaseModel):
    intent: Literal["track_order", "refund", "other"] = Field(description="...")
    order_id: str | None = Field(default=None, description="The order ID, if given")

router_model = model.with_structured_output(Route)

def classify(state: HelpDeskState):
    route = router_model.invoke([("system", router_prompt), *state["messages"]])
    return {"intent": route.intent, "order_id": route.order_id}
```

He tested the node on its own first with "FD2041 arrived late, refund please" and got the intent `refund` with the order ID. A routing function then reads `state["intent"]` and returns `track_order`, `refund_policy` or `general_reply`. An angry message still routes properly because the model reads meaning, not keywords. He mentioned a very fast classifier model (what he called JEF/System-1 models, covered in an earlier video) as a better fit for this role than a general LLM; the class used the general model for simplicity.

### The tracker agent node

Here he bound the tools to a separate `tracker_model` only for this node. This is a benefit of the graph: every model call carries the descriptions of whatever tools are bound, so binding tools only where they are needed keeps other calls cheaper and gives different tools in different places. The node invokes the model with a tracker prompt; if a tool call is needed, the conditional edge sends the graph to the tool node.

### The refund-policy node: rules in code

No model. The rules he read out, in order:

1. No order ID: ask for it.
2. Order damaged and total above the auto-refund limit (300): needs a manager's review (he said you could call a person via Slack or a function here).
3. Order damaged and total at or below the limit: refund the total to the wallet.
4. 45 minutes late or more: 20 percent wallet credit.
5. Otherwise: not eligible.

The limit is a constant that would normally come from the environment. Because this is just a function, he tested it by calling it with a hand-made state, with no graph and no model. The rules read the order record, not the customer's own claim about lateness (the demo order was 50 minutes late in the data, so the customer received 20 percent, 128 in this example).

### The general-reply node

An LLM with no tools and a short friendly system prompt. He said a real version would use RAG or a document source, and that it asks for an order ID if it needs order data.

### Wiring it together

Reconstructed from the walkthrough (node names as spoken):

```python
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode, tools_condition

builder = StateGraph(HelpDeskState)
builder.add_node("classify", classify)
builder.add_node("track_order", track_order)
builder.add_node("tools", ToolNode(tools))
builder.add_node("refund_policy", refund_policy)
builder.add_node("general_reply", general_reply)

builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route_by_intent)       # returns the next node name
builder.add_conditional_edges("track_order", tools_condition)    # "tools" or END
builder.add_edge("tools", "track_order")                         # fixed: results always go back
builder.add_edge("refund_policy", END)
builder.add_edge("general_reply", END)

help_desk = builder.compile()
```

The prebuilt `tools_condition` returns `"tools"` when the last message has tool calls and `END` otherwise, which is the "should I continue" check from the hand-built agent. The `tools` to `track_order` edge is fixed here, but he pointed out you could make it conditional, as in LangChain's return-the-tool-output option. He also described, without building it, a conditional edge that sends the flow back to the start if the messages list is empty (taking care to avoid endless loops), or back to an "ask for order ID" step if the router finds no ID.

### Running it

He wrote a small `ask(text)` helper that invokes the graph and prints the intent, order ID and final message, then ran the three messages:

- **"Where is my order?"** became intent `track_order`; the agent called the order-status and rider-location tools and answered (the rider was about 6 minutes away).
- **The refund message** became intent `refund` with the order ID, took the code path, and returned the 20 percent wallet credit.
- **"Do you deliver after midnight?"** gave intent `other`, no order ID, and a generic answer.

Printing the whole message list showed the human message, the AI tool-call message, the tool messages, and the final AI message. Streaming showed the same flow node by node: `classify` wrote the intent and order ID, and each of the other nodes only wrote messages.

### Design lessons he drew out

- **Fewer LLM calls is better.** Rules in code are faster, cheaper and more predictable than an agent, so three agents for three tasks would hurt performance. "The fewer the LLM calls and the fewer the moving parts, the faster, cheaper and more deployable your app."
- **A node is just a function.** What happens inside (an LLM call, an agent, plain code) does not matter to the graph.
- **Why bother with LangGraph when code could do it?** You could write all of this in code, but you would then be managing the state and shared data yourself; for first-time learners the framework hides a lot of that.
- Multiple Pydantic classes with one structured-output call: the wrapper takes a single schema (a union would be a design choice for another day).

---

## 🔭 LangSmith Tracing

With the graph working, Mayank connected it to LangSmith to show observability.

**Setup** (in `.env`): the LangSmith API key, tracing switched on, and an agent identifier plus an environment name. LangSmith's newer agent-based workspaces ask you to create an agent first and then send traces to it; he used a `cross-exam` agent he had already created. His first attempt failed because the template placeholder for the agent ID was still in the file, and the kernel needed a restart so the new variables were loaded. A second hiccup: traces appeared empty until he realised the run was recorded under a new **`local`** environment (the environment value is just an identifier, such as production or local) rather than the default view.

**What the traces showed.** Each run appeared as a trace with every node as a span: `classify` (including the chat-model call that took about 1.4 seconds), the near-instant rule-based and tool nodes, the tracker agent, the final answer, the exact inputs and outputs, tool-call IDs and metadata. Because a LangGraph node that is a plain function is still a node, even non-LLM nodes send traces automatically; ordinary Python functions outside a graph need to be wrapped for tracing (or use another tool such as Prometheus or Grafana).

**Latency and percentiles.** The dashboard computes latency percentiles automatically; nothing needs configuring.

| Metric | Meaning |
|---|---|
| P50 | Half of requests finish faster than this time |
| P90 | Nine in ten finish faster |
| P99 | 99 of 100 finish faster; the slowest one in 100 takes longer |

His restaurant analogy: if P99 is 10 minutes, then 99 of 100 orders are done within 10 minutes and one takes longer; if P50 were an hour, you would not go there. In his run, P50 started around 0.04 seconds and P99 around 1.2 seconds, then moved to about 4 seconds as more model-heavy calls arrived, because the first nodes (rules) take almost no time while any model call takes more than a second. Refund requests are fast; track-order requests are slower since they call tools. The values come from real measurements, not from a threshold anyone sets; under the hood it is like wrapping a function in start and end timers, done by a hook. Which percentile matters (P90, P95 or P99) depends on the service; he once worked on a service that tracked P90 and another that tracked P99, and a big gap between them (for example P90 at 2 seconds and P99 at 10 minutes) is a warning sign.

**Improving latency**: how he would answer this in an interview.

1. Trace first: run 100 to 150 calls and read the dashboard; split the project into parts and find where the time goes.
2. Avoid LLM calls wherever possible: an `if/else` check or small classifier (or a very fast model) in front of the router; the refund step already costs nothing.
3. Run independent calls in parallel (async) when they do not depend on each other.
4. Prompt caching helps a little when the provider supports it (for example Anthropic's cache-control directive), but the model itself runs on the provider's server so the framework cannot speed it up.
5. Streaming is pointless here: at about 4 seconds, and for a chat support bot, people want the whole answer, not line-by-line output.

Other points: LangSmith is not built on OpenTelemetry (he believes it is its own framework, and said he would double-check); it does not track GPU consumption for self-hosted models (it can track cost if you tell it, and inference time); it also works with other frameworks (Claude SDK and Strands are listed as compatible, and a function wrapper accepts any callable), but not with low-code tools such as Microsoft Copilot. OpenTelemetry will get its own treatment in a bigger project in January or February, because several students reported being asked about it in interviews.

---

## 🖥️ LangSmith Studio with a Local Server

Mayank ran the graph through a local development server and opened LangSmith Studio against it.

1. A `langgraph.json` file in the project names the graph (`help_desk`, pointing to the help-desk file), its dependencies and the environment file.
2. `uv run langgraph dev` starts the server (a FastAPI-style service) on **localhost port 2024**, with API docs at `/docs`, plus the Studio UI.
3. Studio (a web UI) connects to the server through a `baseUrl` pointing at the local address; the browser must allow a hosted page to reach localhost.

In Studio he picked the `help_desk` graph, saw the graph drawn, sent "hi" and then the order question in a new thread, and watched the state at each step. Studio can also interrupt before or after a node, resume from earlier threads and inspect state. The same graph that he ran in the notebook is now a service.

```mermaid
flowchart LR
    subgraph A["1. Cloud tracing"]
        G1["Graph in notebook"] --> LS["LangSmith cloud<br/>stores traces"]
    end
    subgraph B["2. Local Agent Server"]
        G2["langgraph dev<br/>localhost:2024"] --> ST["Studio UI<br/>reads from the base URL"]
    end
    subgraph C["3. Agent Chat UI"]
        G3["Same server on 2024"] --> CH["Chat interface<br/>graph name = help_desk"]
    end
```

**Troubles he hit live** (left in on purpose, he said, so students would see the same problems): Studio could not reach the local server until he reset the browser's permission for local network access; the Studio traces view stayed empty even though threads worked; he suspected his laptop's lockdown mode, a browser ad-blocker and Safari's block on localhost (Safari is documented as blocking localhost connections to Studio, which needs a tunnel). Later, a quick check (and a pointer from Hardik) suggested the likely cause: the traces were going to the project/agent name set in the shared `.env` (still `cross-exam`), not to a separate one for the local run, so the fix is a distinct agent ID or project for local runs. He said he would fix it and report back, and that he prefers to understand what changed in the tools rather than ask an AI assistant to patch it.

**Sequence of what runs where** (his coloured diagram, in words):

- First, the agent ran locally and sent its traces to the LangSmith cloud, where the UI read them.
- Then, he started the local Agent Server so that the Studio UI could read from the base URL on his machine instead of from the cloud.
- **A precision on "local":** the server and the saved threads are local, but with tracing switched on the run traces still go to LangSmith (which is why the API key is still needed); the official guidance is that with `LANGSMITH_TRACING=false` no data leaves the local server. The Studio page itself is hosted by LangSmith and reaches your machine through the `baseUrl`.
- A caution he gave: connecting a web page to localhost is not secured, so you should not leave this open in an unrestricted environment; companies normally block such URLs.

---

## 💬 Agent Chat UI

Agent Chat UI is a Next.js application, published by the LangChain team (archived on GitHub at the time, but still usable), that gives a ChatGPT-style interface to any LangGraph server whose state has a messages key. You can clone it (`npx create-agent-chat-app`), or use the hosted copy:

1. Enter the deployment URL (`http://localhost:2024`).
2. Enter the graph or assistant ID, which is the graph name from `langgraph.json` (`help_desk`).
3. A LangSmith key is not needed for a local server.

He then chatted with the help desk ("where is my order", "FD2041", and so on) and saw the intent, tool calls and the rider-location answer, exactly as before. This is the neat way to demo an agent, rather than a terminal. He tied the idea together as **your graph as a service**: LangGraph can serve any compiled graph, and any client (Studio, the chat UI, the SDK) can call it. Deploying means running that server on a real machine. One student asked how a distributed set-up with queues or Kafka between nodes fits in; he said that is system design and scaling and is separate from LangGraph.

---

## 🗺️ What's Next

- **Next weekend (extended class):** control flow, memory, human in the loop, subgraphs and a final capstone project, all in LangGraph. He expects to finish LangGraph in about two or at most three more classes.
- **Then RAG,** as announced, followed by observability and monitoring in depth in a bigger project (OpenTelemetry in January or February).
- **Microsoft frameworks.** When he covers Microsoft's stack he will use the newer Microsoft Agent Framework and not AutoGen, since AutoGen is no longer being developed; he has older AutoGen recordings for anyone who wants them.
- **LangSmith integration** will be revisited properly in a later module, and he will fix the local trace display.
- More example projects (refund desk, memory desk, resolution engine, parallel flows) are coming.

---

## 💬 Live Q&A Highlights

| Question (asked by) | Answer |
|---|---|
| Where does the system prompt come from, and where is the response format sent? (chat) | You write the system prompt; the response format goes to the model in the request (not a code-level trick) |
| Does the tool node pass tool ID and arguments to the LLM? (chat) | The model produces the tool name and arguments; the tool node runs the tool and returns a tool message with the ID |
| Can a graph have multiple states? (chat) | No, a single state |
| Can I see how `model_with_tools` is defined? (Hardik Vora) | It is the model with `bind_tools(...)`, covered in depth in the LangChain classes |
| Can I use AI in interviews, and must I remember every function? (Abhinash) | Using documentation or AI is fine, but you should know what a function like `bind_tools` does and how; syntax is secondary |
| What is the difference between `@tool` and a plain function? (Karthikey) | The decorator lets you add description and schema; revisit the LangChain tools class |
| Why is there no simple edge from the tool node to the model? (Priya) | There is a fixed edge here; you could make it conditional, as with LangChain's return-tool-output option |
| Can LangChain create a cyclic loop? (chat) | Yes, but you cannot change its graph; LangGraph lets you add nodes before or after |
| Can an end node connect to another node? (chat) | No, `END` finishes the graph |
| Can graphs exist without any model call, and could Cross-Exam be nodes? (chat) | Yes to both, but without a model he would prefer plain Python |
| Can I use middleware with LangGraph, and is the concept different? (chat) | Same concept; middleware is just extra nodes before and after the agent, which you add as nodes yourself |
| Can I use both LangChain and LangGraph in one project? (chat) | Yes, with a good reason for each |
| Is a model with Sol or Luna names costly? (chat) | The "Sol" one is expensive; Luna was used to keep cost down |
| Can the router ask for a missing order ID? (Suman, Kalyani) | Yes, add an edge back to an ask step or to the start; the same applies to a pre-billing check |
| How do I call a manager for approval? (Murthy) | Any function you like (Slack, a call); LangGraph does not limit this |
| Is this a multi-agent setup? (chat) | No |
| Should the refund path use a refund tool and check status first? (chat) | Ideally yes; this is a learning project, the full version comes later |
| Can I use `MessagesState` versus `BaseModel`? (Sunny) | They are not comparable: one is LangGraph's state class, the other is Pydantic's model class |
| Can multiple Pydantic classes go to one structured-output call? (Yogesh) | A single schema per call; covered in the structured-output class |
| Do we need to stream here? (Suman) | Not really; at about 4 seconds, whole answers are better for a support chatbot |
| Is percentage the same as percentile? (Mallika) | No; revise it, P50 and P99 are computed automatically |
| Is LangSmith set up for other frameworks and Copilot-like tools? (Priya, chat) | It supports many code frameworks; low-code tools like Copilot are not supported; wrap an entry point with its function API |
| What is the environment field for? (chat) | Just an identifier such as production or local |
| Can LangSmith show GPU use or OpenTelemetry? (chat) | No for GPU; it is not built on OpenTelemetry (he would verify) |
| Prompt caching with LangGraph? (chat) | Yes where the provider supports it, set when building the call; LangGraph is only the harness |
| Do we still need the LangSmith key when running locally? (Harshit) | Yes; tracing still goes through LangSmith unless switched off |
| Is the thread ID only for tracking, and why is the customer blank in state but set in context? (Hardik Vora) | Thread ID and tags go in config; the customer comes through runtime context, so it varies per run without living in state; he agreed to look again |
| Would async nodes be faster? (Hardik Vora) | Only when steps are independent; the notebook example only showed the syntax |
| Why `MessagesState` and not just my own? Where does `messages` come from? (Rahul Chouhan) | It is inherited from the built-in class; use it wherever you pass messages |
| Can metrics from tracing guide improvement, and how can sub-agents run in parallel? (Rahul Chouhan) | Metrics show time and cost per step; sub-agents can run asynchronously only if their output is not needed by the next step; advanced projects will do it properly |
| Are Studio and Agent Chat UI used to run from the terminal? (Gopikrishnan N) | No, LangGraph serves your graph as a service (like a FastAPI server) and the UIs call it; it can be deployed to a server |
| How do I share LangSmith traces within a team workspace? (jaypal singh) | Use a shared workspace with keys scoped to it; project-based access is likely a paid feature he cannot confirm |
| Who sets the 10-minute number in P99, and is P99 always the goal? (Venki) | Nobody sets it; it is measured from real calls, and which percentile matters depends on the service |
| Is LangSmith Studio for seeing the graph? (Venki) | Studio also draws the graph, but its purpose is debugging and testing runs; you can draw the graph without it |
| Which cloud and data region should I pick when signing up? (Venki) | Any works for now; pick the one closest to your services later |
| Is the LLM router a node or function, and could I use a prompt router? (Venki) | It is a node that calls a model with structured output; he suggested a fast classifier model and sent a video |
| Will AutoGen or Microsoft Agent Framework be covered? (Venki) | Microsoft Agent Framework yes, AutoGen no (recordings exist) |
| Should a video-meeting transcription app use a voice agent? (Hardik Vora) | No; use a speech-to-text model (such as OpenAI Whisper), and an agent only if you want to query the transcript; store video in object storage such as S3, not Postgres |
| Is Whisper the same as WhisperFlow? (Chirag) | No: Whisper is a model; WhisperFlow is an application |
| Will startups survive when large LLM labs add these features? (Chirag) | Mostly a market and timing question; big labs may add them, but niche products can still do better |
| How do I answer interviewers who ask which frameworks I used? (Hardik Vora) | Do not lead with a framework; describe the use case and how you solved it |

---

## 🔑 Key Pointers to Remember

- **`create_agent` is a graph:** an LLM node, a tool node, a conditional edge, and a fixed edge from tools back to the model.
- **Use `show_graph` on everything** you build in LangChain; middleware and tools change the drawn graph.
- **Choose by need:** `create_agent` for a simple loop; LangGraph when you need to add nodes, routing or control.
- **Design first:** decide which steps need an agent, which need rules in code and which need a plain LLM call.
- **Prefer code to LLMs** wherever logic is deterministic (refund rules): faster, cheaper, consistent.
- **Extend `MessagesState`** rather than rewriting it, and be able to explain why `messages` is there.
- **An LLM router uses structured output;** the routing function then maps the intent to a node name.
- **Bind tools only where needed.** Smaller tool lists make each model call cheaper.
- **Test each node alone** before wiring the graph; a node is just a function.
- **Traces plus percentiles** show where latency lives; trace first, then optimise (avoid LLM calls, parallelise, small classifier).
- **P99 is measured, not set,** and the best percentile depends on the service.
- **A compiled graph can be a service:** `langgraph dev` serves it on port 2024 for Studio and Agent Chat UI.
- **Do not sell frameworks in interviews;** sell the problem you solved.

---

## ✅ Action Items After Class

- [ ] Run the help-desk notebook yourself, node by node, before the next class
- [ ] Call `show_graph` on one LangChain agent and on one with middleware; compare with the hand-built graph
- [ ] Add a missing-order-ID loop (ask again) to the help-desk graph
- [ ] Create a LangSmith account, an agent and a `local` environment; confirm traces appear
- [ ] Run `langgraph dev` with a `langgraph.json` and open Studio and Agent Chat UI
- [ ] Revise percentile and percentage, and P50 versus P99
- [ ] Revise structured output, `MessagesState`, tools and middleware from the LangChain classes
- [ ] Read "Thinking in the Graph API" in the LangGraph documentation
- [ ] Review the Cross-Exam and Meridian notes while waiting for the slides

---

*📝 Notes compiled from the full 6 December 2026 class transcript, "LangGraph Help-Desk Project, Observability, Studio and Agent Chat UI," Agentic AI 3.0 Specialization, Krish Naik Academy. The repository and notebooks were not available, so the code samples are reconstructions of what was walked through, and some spoken names in the recording were garbled.*
