# 🔀 LangGraph Control Flow: Super Steps, Parallel Branches, Reducers, Joins and `defer`
### 📋 Agentic AI 3.0 Specialization | Krish Naik Academy

**🎙️ Mentor:** Mayank Aggarwal
**⏱️ Duration:** ~3 hours 55 minutes | **📅 Session:** Saturday, 12 December 2026 (fourth LangGraph class, first on control flow)


---
## Reference Material
- Github Codebase: https://github.com/mayank953/Live-Class-2026/tree/main/modules/08-langgraph
- Mayank's Summary Notes for LangGraph: 
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-11-29-closing-the-crossexam-project-starting-langgraph.md
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-05-langgraph-building-blocks-state-nodes-and-edges.md
    - https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-06-langgraph-foundations-help-desk-graph-and.md
	- https://github.com/mayank953/Live-Class-2026/blob/main/classes/2026-12-12-langgraph-control-flow-super-steps-reducers.md
---

## 📌 Session Summary

Topics covered today:

- Course housekeeping and the control-flow agenda (branches, `Send`, `Command`)
- Sequential graph refresher and the `add_sequence` shorthand
- Super steps: how LangGraph advances a run
- Watching rounds execute: parallel fan-out and fan-in with an `aggregate` list
- Experiments with `time.sleep`, node order and an extra node `E`
- Parallel writes need a reducer (`InvalidUpdateError`, all-or-nothing super steps)
- Separate keys as an alternative to a reducer; custom reducers
- Uneven branches and the three ways to join: separate edges, list edge, `defer=True`
- Fan-out, fan-in and when each join fits (food-delivery example)
- Open edge case: `defer` with deferred or unqueued nodes
- Conditional branching: routing to one node
- Conditional edges that return several nodes (runtime fan-out)
- Limiting parallelism with `max_concurrency`
- Preview of `Send`, `Command` and checkpointers
- Live Q&A

---

## 📰 Quick Updates

- **Late start.** Mayank's glasses broke overnight (he slept on them), so class began after a short delay.
- **Slides as PDFs.** He is working with his team on hosting the slide application, so for now he exported six PDFs and put them in the course repository (a `git pull` brings them). They are not interactive, so code blocks cannot be clicked, but all the content is there. The notebooks remain the primary material.
- **Revision request, again.** He asked everyone to read the notebooks before class: "I should not need to repeat." Several in-class questions were about material from the previous class.
- **Cross-Exam project.** He asked how many had tried it. He described it as difficult by design, taught from a forward-deployed-engineer perspective, and a real project from a consulting firm (PwC). His standing point: a project built from a real company's problem beats one invented from scratch.
- **System design.** Yesterday's five-hour live session ran on Krish Naik's channel; he will upload it to his own channel in a day or two. The coupon for the system design course was still active when a student asked.
- **Claude certification.** The exam levels were updated on 7 December, so he has now started on the Architect Foundation material and will produce content for it this month (details in the Q&A).
- **Notes website.** He would like help collating the class notes into a website rather than a GitHub repository, and asked for a volunteer to email him.
- **Email backlog.** Replies are late (over three weeks) because he has been travelling.

---

## 🧭 What Today's Control-Flow Section Covers

The agenda, from the official Control Flow documentation page, is: compose a sequence, run steps in parallel, start one worker per item when the count is only known at runtime (`Send`), and update state and route in one step (`Command`). Today covered sequences, parallel branches, joins and conditional branching in depth; `Send` and `Command` are for the next class. Mayank's framing: the first LangGraph classes built the vocabulary; control flow is where you master how a graph actually runs, because "the logic should follow how LangGraph runs it, not how you feel it should".

---

## ➡️ Sequential Graph Refresher

A quick warm-up, run from the official notebook. A state with two plain keys (a string `value_1` and an integer `value_2`, no reducers) goes through three nodes in a line: `step_1` sets `value_1` to "a", `step_2` appends "b" to whatever `value_1` currently is, and `step_3` sets `value_2` to 10. Invoked with `value_1` as "c", step 1 overwrites it with "a", step 2 appends "b", and step 3 sets `value_2` to 10. Each node runs in its own round and sees the previous node's result. The same graph can be built with `add_sequence`, which adds the nodes and the edges between them in one call. He called this a code refresher before the harder material.

---

## 🪜 Super Steps: How LangGraph Advances a Run

From the Graph API documentation, which describes LangGraph as running graphs in a message-passing style inspired by Google's Pregel system:

- Execution advances in discrete **super steps**.
- **Nodes that run in parallel share one super step; nodes that run in sequence use separate super steps.**
- A node becomes **active** when it receives input on an incoming edge.
- After a super step, nodes with no pending messages become inactive.
- The run ends when every node is inactive and no message is still in transit.

Mayank's plain-words version: everything that is ready in a round runs together; writes are applied when the round ends; then the next round starts. In his kitchen picture, every station that has a ticket cooks, and the results go back on the ticket together at the end of the round. He stressed not to map this onto DSA graph traversal (BFS or DFS): "super step" is simply LangGraph's word for a round of execution.

```mermaid
flowchart LR
    S(["START"]) --> A["A<br/>super step 1"]
    A --> B["B<br/>super step 2"]
    A --> C["C<br/>super step 2"]
    B --> D["D<br/>super step 3"]
    C --> D
    D --> E(["END"])
```

### Watching the rounds

To make this visible, he built the graph live in a fresh Colab notebook. The state is a `TypedDict` with one key, `aggregate`, a list with the `operator.add` reducer; each node prints what it received and appends its own letter. The graph is `START` to A, A to B and C, B and C to D, D to `END`, and it is invoked with an empty list.

```python
# Reconstruction of the live demo (not copied from the notebook)
import operator
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    aggregate: Annotated[list, operator.add]

def make_node(letter):
    def node(state: State):
        print(f"Adding {letter} to {state['aggregate']}")
        return {"aggregate": [letter]}
    return node

builder = StateGraph(State)
for name in "ABCD":
    builder.add_node(name, make_node(name))
builder.add_edge(START, "A")
builder.add_edge("A", "B")
builder.add_edge("A", "C")
builder.add_edge("B", "D")
builder.add_edge("C", "D")
builder.add_edge("D", END)
graph = builder.compile()
graph.invoke({"aggregate": []})
```

Output: A sees an empty list; **B and C both see only A**; D sees A, B and C; the final list is A, B, C, D. His point: B and C are in the same round, so C does not receive B's output, even though both appended to the same list afterwards. When a student asked "does C get A and B?", he walked the question through again and showed that neither does.

### Experiments he ran

- **Sleeping nodes.** He added `time.sleep` (2 seconds, then 5) to B. D still waited for both B and C before running, and the final order stayed A, B, C, D: a slow node holds up its super step.
- **An extra node `E` after C** (asked by Yashwanth). D and E ended up in the same super step after B and C, so E has no dependency on B; the deciding question is always which super step a node belongs to.
- **Does node name or edge order change the result order?** A student (Vigneshwar) suggested it might be alphabetical by node name. Mayank tried renaming nodes and changing the order of `add_edge` calls; the order in the list did not change in his test. He said it is not simply alphabetical, that the logic may have changed in a recent LangGraph version, and promised to find out what the ordering is based on. (Treat it as an open point.)

---

## ⚠️ Parallel Writes Need a Reducer

The next experiment was the most important one. He defined a state with a single key, `results`, a plain list with no reducer, and two nodes, `lookup_order` and `lookup_rider`, that both run after the same start and both return a value for `results`. Invoking it fails with an error of this form:

> `At key 'results': Can receive only one value per step. Use an Annotated key to handle multiple values.`

Why: with no reducer, two writes in the same super step to the same key are ambiguous, and LangGraph refuses to pick. Students' natural idea, "let the last node to finish win", is not how LangGraph treats it ("if you want that, write your own reducer"). Adding `Annotated[list, operator.add]` fixed it: both results were combined.

The rules he drew out:

| Situation | Result |
|---|---|
| Two parallel nodes write the same key, no reducer | Error |
| Same key, with a reducer such as `operator.add` | Writes are combined |
| Parallel nodes write **different** keys (for example `results` and `results_2`) | Fine, no reducer needed |
| A branch raises an exception | **The whole super step is all-or-nothing**: none of that step's updates are applied |

A reducer is a binary function: the left argument is the current value in state and the right is the node's update. `operator.add` and `add_messages` are common ones, and you can write your own; ask the documentation or an AI assistant if a built-in does not suit. He also reminded the class that the earlier `MessagesState` and `add_messages` examples were exactly this idea. The reasoning behind LangGraph's strictness: graphs get complicated, and the framework needs combined results to be deterministic.

---

## 🔗 Uneven Branches and the Three Ways to Join

This was the centrepiece, and Mayank said it took him many experiments to explain because the documentation describes it briefly (and, in his view, not clearly). The graph:

- A fans out to **B** and **C**.
- **B** continues to **B2**; C does not.
- Both **B2** and **C** lead into **D**.

So the two branches are different lengths. The question: how many times does D run, and what does it see? He built three versions with the same nodes and a `join` switch in his build code (that `join` was only an ordinary Python variable in the notebook, used to choose which edges to add):

| Join type | How the edges are added | `defer` | How often D runs, and what it sees |
|---|---|---|---|
| **Separate edges** | `add_edge("B2", "D")` and `add_edge("C", "D")` | False | **Twice.** The first D (triggered by C) sees A, B, C. The later D (triggered by B2) sees A, B, C, B2 and appends its own letter |
| **List edge** | `add_edge(["B2", "C"], "D")`: one edge from a list of nodes | False | **Once**, after both B2 and C have finished; D sees A, B, C, B2 |
| **`defer=True`** on D | Separate edges as above, but D added with `defer=True` | True | **Once**, after every branch has finished; same output as the list edge |

Walking through the separate-edges run super step by super step:

```mermaid
flowchart LR
    S1["Step 1<br/>A"] --> S2["Step 2<br/>B and C<br/>both see A"]
    S2 --> S3["Step 3<br/>B2 sees A, B, C<br/>D (from C) sees A, B, C"]
    S3 --> S4["Step 4<br/>D (from B2)<br/>sees A, B, C, B2"]
```

Things he stressed:

- **B2 receives A, B and C**, not just A and B, although B2 has no edge from C. The reason is the super-step barrier: B and C run in the same super step, their writes are applied together at its end, and only then does B2 run in the next one. "This is not a typical graph; it is how LangGraph defines it."
- State is one shared object that accumulates changes; the second D sees whatever earlier D and B2 steps have added.
- The documentation also says: a list-form edge is **not** shorthand for separate `add_edge` calls; they behave differently. A list edge means a single edge from several nodes, so D waits for all of them; `defer=True` means D itself waits until pending work is done, even though the edges are separate. He thinks the "defer" and "list" results look identical but are fundamentally different constructs, and that in practice you will mostly use `defer=True` with separate edges, but should be able to explain both in an interview.
- He reported a "100 percent failure rate" when he gives candidates this exact graph in interviews, and told students to unlearn any "it should work like this" instinct and read the run instead.

A more precise statement of the two waiting rules, from the documentation: a list-form edge runs D once, after all listed nodes have completed; if one of them never runs (for example, a conditional edge does not select its branch), D never runs and no error is raised. `defer=True` postpones the node until no tasks are pending anywhere in the graph, not only in the branches that feed it. So "wait for the branches before D" is the practical effect in this example, and the two constructs differ in what happens when a branch is skipped or when other, unrelated work is still running.

### When to use which (his examples)

- **Separate edges, no defer:** cooking a burger, a dosa and a biryani for different orders, then delivering. Deliver each as soon as it is ready; you do not want to wait for everything. The same applies when each branch should trigger its own notification.
- **List edge or `defer=True`:** when the last step needs all the results first (for instance, a single combined notification, or a summary that uses everything).
- **Branches of equal length:** if both branches have the same length they share one super step and join naturally, so you do not need to defer (a student, Gopikrishnan, checked this and Mayank agreed).

Fan-out is one node splitting into many; fan-in is many converging into one.

---

## 🧪 An Open Edge Case: `defer` with Deferred or Unqueued Nodes

The `defer` discussion continued through the open floor. Basavanna Olekar had challenged the "B2 sees C's output" explanation earlier in class (arguing, from the documentation wording, that a deferred node only waits for work that is queued or running). At the end of class he returned with his own test and said both of them were partly right:

- His graph: A fans out to B and C; B continues through B2 and B3, C through C2 and C3; B3 and C3 both feed D.
- When he made D, C2 and C3 all `defer=True`, D did **not** wait for C3: in his run a deferred node waited only for non-deferred work.
- He also pointed out that a node which was never queued at runtime (a conditional edge did not select it, or it is paused for a human-in-the-loop interruption) cannot be waited for, so a static picture of the graph can mislead. If only some branches contain deferred nodes, D can run several times without waiting.
- His takeaway: separate fan-out and fan-in edges are the more transparent and reliable pattern, and `defer` can have surprising consequences in complex graphs.

Mayank's response: it is plausible (deferred nodes not waiting on other deferred nodes "kind of makes sense"), but he would not generalise from one case and wanted to run it himself; he asked Basavanna to email the code and said he would go through it that day. He added that a graph can be made as complex as you like, so every complex graph must be tested run by run, and that he will not take the class deep into such cases ("I want to make you capable of understanding it yourselves"). Treat this as **open**: the super-step explanation above holds for the class examples, but behaviour with several deferred or conditionally skipped nodes should be verified by running it.

---

## 🧭 Conditional Branching

He then returned to conditional edges, this time in the parallel setting. A `Branch` state holds the `aggregate` list (with the add reducer) plus a `which` key, and the nodes A, B and C each append their letter.

1. **Route to one node.** The routing function is typed to return `Literal["B", "C"]` and simply returns `state["which"]`. With `which` set to "C" the run goes A then C. He had to fix a small mistake (the value must be passed in the input state) and then showed the same graph taking the other path. The class name `Branch` is just a name, not a LangGraph concept.
2. **Route to several nodes at once.** The routing function is allowed to return a **sequence of node names**, for example B and C, or C and D. The nodes chosen run in parallel in the same super step, then the graph continues. With `which` set to C and D, B is skipped; with B and C, D is skipped.

```mermaid
flowchart LR
    S(["START"]) --> A["A"]
    A -.->|"which = B"| B["B"]
    A -.->|"which = C"| C["C"]
    A -.->|"which = D"| D["D"]
    B --> E(["END"])
    C --> E
    D --> E
```

A dotted edge is conditional, so which edges are used depends on runtime state; several can fire together. A node that is never selected simply does not run, and a node with no connecting edge is never started (he showed this to Venki).

He said most people assume a conditional edge can only return one node, which is why he wanted to show this. He added that a business rule (for example, premium users going to different branches) is the typical real use, and that the routing logic itself is ordinary code.

---

## 🎚️ Limiting Parallelism: `max_concurrency`

You can limit how many nodes run at the same time with `max_concurrency`, passed as a **top-level key in the config** (not under `configurable`) when you invoke the graph. The output does not change, only how many nodes execute at once. He has not needed it himself, but it is useful to know that it exists.

---

## 🗺️ What's Next

- **Tomorrow:** continue LangGraph control flow, with `Send` (a worker per item when the count is known only at runtime, as in map-reduce) and `Command` (update state and route together). He wants to move quicker so the batch can start RAG.
- **Checkpointing and memory** come after this (a student asked what a checkpoint is; he deferred it to the next class), followed by subgraphs and human in the loop, and then RAG.
- **Content to come on his channel:** the system design session, the Claude certification material, and an FDE course.

---

## 💬 Live Q&A Highlights

| Question | Answer |
|---|---|
| What is the use of super steps? (Hardik Vora) | It is LangGraph's own term for a round of execution; there is nothing extra to do |
| Is the node-to-super-step mapping static or dynamic? (Venki) | It follows from the edges and from which nodes are active at runtime; run the examples to see it |
| Why do B and C both receive only A? (several students) | They run in the same super step, so neither sees the other's write; D, in the next step, sees A, B and C |
| Conditional between A and B or C so that only one runs? (Gaurav) | Yes, route with a conditional edge; it depends on your logic |
| What if C has another node E? (Yashwanth) | Ask whether it shares a super step with the other nodes; run it and read the output (D and E ran together) |
| Is the order B then C alphabetical or by edge order? (Vigneshwar) | Not alphabetical in his test; he said he would check what it depends on |
| What if a C2 step exists? (Murthy) | Same reasoning: look at which super step each node falls in |
| Does the reducer already exist in the state? (Gopal) | Yes, the reducer is attached to the key |
| Will B2 run before C? (Gopal) | No; B and C share a super step |
| Can I use two keys instead of a reducer? (Rahul Chouhan) | Yes, parallel writes to different keys do not conflict; he ran it live |
| What other reducers exist besides `operator.add`? (Sandeep) | Default reducers exist and you can write a custom one (see the Graph API docs) |
| Explain a reducer with an example (Murthy) | Covered in the last class and again in today's error demo; revise the notebook |
| What is a checkpoint? (Susmit) | Next class |
| Explain fan-out, fan-in and defer (Murthy) | Fan-out is one node to many, fan-in is many to one; `defer` is shown in the join examples |
| Do I need to write the code line by line? (Sai Deep) | No, the code comes from the notebooks he prepared |
| Why does B2 receive A, B and C? (Hardik Vora, Shanky) | B and C are in one super step, so their writes are applied before B2 runs; this is by design |
| Why use a list edge when `defer` also avoids a double run? (Shanky) | They are different constructs; in his experience you will mostly use `defer=True` with separate edges |
| Why does swapping `["B2","C"]` to `["C","B2"]` not change the output? (Hardik Vora) | What matters is which super step triggers the target, not the order inside the list; an AI assistant gave the same answer |
| What does `Literal` do in the router? (Hardik Vora) | It is only a type hint of the allowed return values |
| Is `join` a LangGraph type? (Rahul Chouhan) | No, just a variable in his notebook that picks which edges to add |
| Please explain the "multiple nodes" slide again (Vasudev N) | A conditional edge can return a list of nodes, which then run in parallel |
| Is the system design course coupon still valid? (Vasudev N) | He checked and it was still active (about 15 percent off) |
| Is the Claude Architect Foundation exam hard, and how to prepare for 2 January? (Harshit Goyal) | He started on the material after the 7 December update; it is conceptual (capabilities, model and context selection); his Claude Code video overlaps; he suggested using the Christmas break |
| How should I prepare for a job built entirely on AWS services such as Bedrock? (Yogita Patil) | AWS is a future project; ask colleagues which services earlier projects used and revise only those, plus YouTube research |
| Which Claude certification track is better, developer or architect? (Yogita Patil) | He will cover levels and who should take which; from a technical side the architect track is good, and architects still code with AI |
| How do I choose a model among OpenAI, Anthropic and others? (Yogita Patil) | Models are all good now; describe your use case to an assistant, or use an independent comparison site (he showed a model "intelligence index" with per-use-case benchmarks) |
| Other ways to control tokens besides a max-token parameter? (Yogita Patil) | Prompt caching, summarization and custom middleware, as covered in earlier classes |
| Can AWS models be used from plain Python? (Yogita Patil) | Yes; anything can also be done in ordinary Python, not only with pre-built components |
| Equal-length branches: is `defer` needed? (Gopikrishnan N) | No, they run in the same super step; different lengths are where it matters |
| Can state get messy in complex graphs? (Gopikrishnan N) | Yes, the state is single and shared by all nodes; real use cases will make the handling clearer |
| Will the system design course help with infrastructure work, and will it cover MCP? (jaypal singh) | It is project-based, not LLD or HLD teaching; infra and MCP topics come up inside the projects |
| Where do branches start, and what are fan-out and fan-in? (Venki) | Fan-out is one to many, fan-in many to one; `Branch` was just a class name; dotted lines are conditional and may fire several nodes |
| Can I give a Mermaid diagram to ChatGPT to get code? (Venki) | Fine for learning, but he prefers students to follow the class material; graph questions in interviews test explaining and coding vanilla LangGraph |
| Does `defer` wait for deferred or unqueued nodes? (Basavanna Olekar) | Left open: Mayank would test his example and not generalise (see the edge-case section) |

---

## 🔑 Key Pointers to Remember

- **A run advances in super steps.** Parallel nodes share one; sequential nodes use separate ones.
- **Writes are applied at the end of a super step,** so parallel nodes see the same state, not each other's output.
- **A node becomes active when an incoming edge delivers input.** The run ends when no node is active and nothing is in flight.
- **Two parallel nodes writing one key need a reducer,** or LangGraph raises "can receive only one value per step". Writing to separate keys also works.
- **A super step is all-or-nothing.** If one branch fails, none of that step's updates are applied.
- **Separate edges into D mean D runs once per triggering super step.** With uneven branches it can run twice.
- **A list edge makes D wait for all listed nodes;** `defer=True` postpones D until pending work is done. They look alike in the output, but they are different constructs.
- **A list edge never fires D if one listed node was not selected,** and no error is raised.
- **A conditional edge can return several nodes,** which run in parallel in one super step.
- **Pick the join by the use case:** deliver as soon as each item is ready (no wait), or combine everything at the end (list or defer).
- **Unlearn "it should work like this":** read the actual run, and rerun when unsure.
- **Cap parallelism with `max_concurrency` in the top-level config.**

---

## ✅ Action Items After Class

- [ ] Rebuild the A, B, C, D `aggregate` graph yourself and predict each node's input before running
- [ ] Reproduce the "can receive only one value per step" error, then fix it with `operator.add`, and again with two separate keys
- [ ] Build the uneven-branch graph in all three join forms (separate edges, list edge, `defer=True`) and note how many times D runs and what it sees
- [ ] Add a conditional edge that returns several nodes, and test it with each combination
- [ ] Try `max_concurrency` in the invoke config
- [ ] Read the Control Flow and Graph API pages (super steps, reducers, defer) in the LangGraph documentation
- [ ] Revise reducers, `MessagesState` and `add_messages` from the previous classes
- [ ] Email Mayank a reproducible example if you find a `defer` behaviour that contradicts the class
- [ ] Download the PDF slides from the repository (`git pull`)

---

*📝 Notes compiled from the full 12 December 2026 class transcript, "LangGraph Control Flow," Agentic AI 3.0 Specialization, Krish Naik Academy. The notebooks were not available, so code samples are reconstructions of what was built live, and a few spoken names in the recording were garbled.*
