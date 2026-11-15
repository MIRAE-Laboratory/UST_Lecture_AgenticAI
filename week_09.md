## Slide: Title
- type: title
- title: Design of Task and Workflow
- subtitle: Algorithmic Thinking — Turning a Vague Request into a Flow That Survives Contact With Reality

> Week 9 of Phase 3: Management & Reliability (Weeks 9-12)

=====

## Slide: Contents
- type: cards
- title: Contents
- subtitle: Lecture, Practice, and Discussion for Week 9

- card(blue, 📖): 1. Lecture
  - Algorithmic thinking: decomposing a task into a workflow
  - Five workflow patterns, explicit state, and the guards that make a flow robust

- card(green, 💻): 2. Practice
  - Flow Architecture: a multi-step research flow in plain Python, then in **LangGraph**
  - Nodes, state, conditional routing, retries, and an explicit give-up path

- card(orange, 🗣️): 3. Discussion
  - Week 7 Review: Authorship & Accountability
  - Ambiguity vs. Clarity — why agents fail when human instructions are vague

=====

# Part 1: Lecture

## Slide: Lecture
- type: title
- title: Part 1: **Lecture**
- subtitle: Algorithmic Thinking — Designing Robust Workflows

=====

## Slide: The Story So Far
- type: cards
- title: Phase 3 Begins — **From "It Worked Once" to "It Works Every Time"**
- subtitle: Your midterm prototype demoed fine. Now run it fifty times.

- card(blue, ✅): What Phase 2 Gave You
  - An interface (Week 5), an input pipeline (Week 6), an output pipeline (Week 7), and a working prototype (Week 8)
  - Each piece was a **single call** or a **short script** you drove by hand

- card(pink, 💥): What Breaks at Run #7
  - The model picks a different tool than last time, and the next step receives the wrong shape
  - One API call times out, and the whole run dies with nothing saved
  - A vague instruction sends it down a path you never imagined, for eleven expensive steps
  - You cannot tell **where** it went wrong, only that the answer is bad

- card(green, 🧭): What This Week Adds
  - Stop writing one long prompt and one long script. Write a **flow**: named steps, explicit state, defined transitions
  - Once the steps are named, each one can be tested, retried, resumed, and replaced

- highlight-quote: "A demo needs to work once. A workflow needs to fail in a way you can diagnose."

=====

## Slide: Workflow vs Agent
- type: cards
- title: **Workflow** or **Agent**? The Distinction That Decides Everything
- subtitle: Anthropic's definition, and why it is a design choice rather than a ranking

- card(blue, 🛤️): Workflow
  - "Systems where LLMs and tools are orchestrated through **predefined code paths**"
  - *You* decide the order; the model fills in the content of each step
  - Predictable cost, predictable latency, testable step by step

- card(orange, 🤖): Agent
  - "Systems where LLMs **dynamically direct their own processes** and tool usage, maintaining control over how they accomplish tasks"
  - Week 4's ReAct loop is the minimal agent: the model chooses the next action each turn
  - Flexible on open-ended problems; unpredictable in cost, path, and failure mode

- card(green, 🎯): How to Choose
  - If you can draw the steps on a whiteboard → build a **workflow**. Most research tasks are like this
  - If the path genuinely depends on what is discovered mid-task → use an **agent**, inside a budget
  - The best systems are usually a workflow with **one agentic node**, not an agent all the way down

- highlight-quote: "Find the simplest solution possible, and only increase complexity when needed. — Anthropic, Building Effective Agents"

> 📚 [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)

=====

## Slide: Five Workflow Patterns
- type: cards
- title: The Five **Workflow Patterns**
- subtitle: Almost every research pipeline is one of these, or two of them stacked

- card(blue, ⛓️): 1. Prompt Chaining
  - Decompose into sequential steps; each call processes the previous output
  - Use when the task has a natural order: extract → normalize → summarize
  - Add a **gate** between steps: if step 1's output fails validation, stop instead of poisoning step 2

- card(green, 🔀): 2. Routing
  - Classify the input, then send it to a specialized path
  - "Is this a methods question, a data question, or a citation question?" → three different prompts and tool sets
  - Cheaper and more accurate than one prompt that tries to cover every case

- card(orange, 🍴): 3. Parallelization
  - **Sectioning**: split the work (20 PDFs → 20 concurrent extractions) · **Voting**: run the same task 3× and compare
  - Voting is the cheapest hallucination detector you will ever implement: if three runs disagree on a number, flag it
  - Watch the rate limits, and watch the bill

- card(purple, 🧑‍🏭): 4. Orchestrator–Workers
  - A central LLM breaks the task into subtasks **at run time** and delegates each to a worker
  - Use when you cannot know the subtasks in advance ("review this codebase", "survey this field")
  - This is where a workflow becomes genuinely agentic — budget it accordingly

- card(pink, 🔁): 5. Evaluator–Optimizer
  - One model drafts, a second critiques against explicit criteria, the first revises. Loop until the criteria pass or the budget runs out
  - Works only when you can **state the criteria** — which is the whole lesson of this week
  - Week 11 builds this pattern properly as self-reflection

=====

## Slide: Pattern Diagrams
- type: card-single
- title: The Patterns, **Drawn**
- subtitle: Chaining, routing, parallelization

```mermaid
graph LR
    subgraph "Prompt Chaining"
        A1["Input"] --> A2["Step 1"] --> AG{"Gate"} --> A3["Step 2"] --> A4["Out"]
        AG -->|fail| AX["Stop"]
    end
    subgraph "Routing"
        B1["Input"] --> BR{"Classify"}
        BR -->|methods| B2["Path A"]
        BR -->|data| B3["Path B"]
        BR -->|citation| B4["Path C"]
    end
    subgraph "Parallelization"
        C1["Input"] --> C2["Worker 1"]
        C1 --> C3["Worker 2"]
        C1 --> C4["Worker 3"]
        C2 --> C5["Aggregate / Vote"]
        C3 --> C5
        C4 --> C5
    end
    style AG fill:#fff3e0,stroke:#f57c00
    style BR fill:#fff3e0,stroke:#f57c00
    style C5 fill:#e8f5e9,stroke:#388e3c
```

- card(yellow, 💡): Note What the Diamonds Are
  - Every diamond is a **decision made by code**, using a criterion you wrote down
  - If you cannot write the criterion, you do not yet have a workflow — you have a wish
  - That sentence is this week's discussion question in disguise

=====

## Slide: Decomposing a Vague Task
- type: compare-table
- title: Algorithmic Thinking — **Vague In, Flow Out**
- subtitle: The same request, before and after decomposition

| Vague request | What the agent has to guess | Decomposed step | Acceptance criterion |
|---|---|---|---|
| "Review the literature on perovskite stability" | Which years? How many papers? Review for what? | 1. Propose 3–5 search queries | Queries are distinct, each ≤ 8 words |
| | | 2. Search each query | ≥ 5 hits per query, or retry once |
| | | 3. Screen by year and venue | Keep ≤ 20, all ≥ 2023 |
| | | 4. Extract method + stability metric | Both fields non-empty for ≥ 80% |
| | | 5. Synthesize by method family | Every claim cites a kept paper |
| | | 6. Verify citations resolve | 100% of DOIs resolve, else flag |

- card(green, 🔑): The Technique
  - For each step ask: **what comes in, what goes out, and how do I know it worked?**
  - The third question is the one everybody skips — and it is the one that makes the flow robust
  - Write the acceptance criterion *before* the prompt. The criterion often makes the prompt obvious

- highlight-quote: "Agents do not fail because instructions are long. They fail because nobody wrote down what 'done' means."

=====

## Slide: State
- type: practice
- title: **State** — What Actually Flows Between Steps
- subtitle: A flow is nodes plus the thing they pass around

```python
# Make the state explicit and typed. This single declaration is your contract.
from typing import Annotated, TypedDict
from operator import add

class Flow(TypedDict):
    question: str                        # set once at the start
    queries:  list[str]                  # produced by the planner
    cursor:   int                        # which query we are on
    hits:     Annotated[list, add]       # reducer: nodes APPEND, never overwrite
    kept:     list | None                # None = screening has not run yet
    draft:    str                        # the final artefact
    errors:   Annotated[list, add]       # everything that went wrong, kept for the log
```

- card(blue, 📐): Rules That Save You Later
  - **One writer per field.** If two nodes write `kept`, you will spend an evening finding out which
  - **`None` means "not computed yet"**, which is different from `[]` meaning "computed, found nothing" — routing depends on that difference
  - **Never overwrite history.** Append hits and errors so a failed run is still diagnosable
  - **Keep it small.** State is re-serialized at every step; a 200-page document belongs on disk with a path in the state

- card(orange, 🔗): Week 3 Called This Context Engineering
  - The state *is* the context you assemble for the next node
  - Passing the whole accumulated history into every node is how flows get slow, expensive, and forgetful

=====

## Slide: Robustness
- type: cards
- title: Making a Flow **Robust** — Five Guards
- subtitle: Each of these is three lines of code and saves an hour of debugging

- card(blue, 🚧): 1. Validation Gates
  - After every LLM node, check the output against the acceptance criterion before moving on
  - Schema-valid (Week 3) is not the same as **acceptable**: `{"year": 1823}` parses fine and is still wrong
  - A gate turns a silent wrong answer into a loud, located failure

- card(green, 🔄): 2. Bounded Retries
  - Retry a failed node with the error message appended — models fix their own output surprisingly often
  - Bound it: `max_retries=2`, then take the give-up path. Unbounded retry is how you wake up to a $400 bill
  - Exponential backoff for rate limits, immediate retry for validation failures

- card(orange, ⏱️): 3. Budgets
  - Every flow gets a **step budget**, a **token budget**, and a **wall-clock timeout**
  - Track them in the state and check them in the router — the flow should stop itself
  - Log cost per node once; the expensive node is never the one you guessed

- card(purple, 💾): 4. Checkpoints
  - Persist the state after every node. A crash at step 9 should resume at step 9, not step 1
  - This is the single feature that justifies using a graph framework instead of a `for` loop

- card(pink, 🚪): 5. An Explicit Give-Up Path
  - Every flow needs a node that says "I could not do this, here is how far I got, here is why"
  - Without it, a failing flow either loops or returns a confident, empty answer
  - The give-up path is what makes the system honest

=====

## Slide: Humans in the Flow
- type: cards
- title: Where the **Human** Enters the Flow
- subtitle: An approval step is a node, not an afterthought

- card(blue, 🧑‍⚖️): Three Placements
  - **Before an irreversible action** — the Week 4 confirmation gate, now a node with its own state
  - **At a low-confidence branch** — when the router cannot decide, it asks instead of guessing
  - **At the end, always** — nothing leaves the flow with your name on it unread

- card(green, 🧊): Interrupt and Resume
  - With checkpointing, a flow can **pause** at an approval node, persist, and wait — minutes or days
  - Resuming continues from the saved state, so the human review does not cost you the run
  - LangGraph provides this directly; in plain Python you save the state to JSON and reload it

- card(orange, 📉): Do Not Over-Gate
  - Approving 40 steps trains the human to click yes without reading — worse than no gate at all
  - Gate the **irreversible** and the **uncertain**; automate the rest
  - Week 14 is the full session on this: audit interfaces and stop buttons

=====

## Slide: When to Use What
- type: compare-table
- title: Choosing the Right Amount of **Structure**
- subtitle: More autonomy is not more advanced — it is more expensive

| If your task… | Build | Why |
|---|---|---|
| Has the same steps every time | A **script** with LLM calls | No orchestration needed; the least machinery wins |
| Has the same steps but branches on content | **Routing workflow** | Branch in code on a classified value |
| Splits into independent chunks | **Parallel workflow** | Latency drops, and you can vote for reliability |
| Has quality criteria you can state | **Evaluator–optimizer** | The loop terminates on a criterion, not on vibes |
| Has subtasks unknown until run time | **Orchestrator–workers** | Only here do you need run-time decomposition |
| Is genuinely open-ended | **Agent, inside a budget** | Accept the unpredictability, cap the damage |

- highlight-quote: "Every step you hand to the model is a step you can no longer predict. Spend that budget where it buys you something."

=====

## Slide: Why Agents Fail
- type: cards
- title: Why Agents Fail on **Vague** Tasks — A Taxonomy
- subtitle: Today's discussion question, answered from the engineering side

- card(pink, 🎯): No Termination Criterion
  - "Research this topic thoroughly" has no defined end, so the agent stops when it runs out of budget — anywhere
  - Fix: define **done** as a checkable condition, not an adjective

- card(orange, 🌫️): Underspecified Output
  - You wanted a table; it wrote an essay; the next node expected JSON. One vague word, three failures downstream
  - Fix: schema on every hand-off (Week 3)

- card(blue, 🧭): Missing Decision Criteria
  - "Keep the relevant papers" — relevant by what test? The model invents one, differently each run
  - Fix: write the predicate in code, or state it explicitly in the prompt

- card(purple, 📚): Missing Context, Not Missing Intelligence
  - The agent does not know your lab uses "yield" to mean something specific, or that 2019 data is unusable
  - Fix: that knowledge belongs in the state or the system prompt, not in your head

- card(green, 🔍): The Diagnostic Question
  - Before blaming the model, ask: **could a competent new student do this task from my instructions alone?**
  - If not, the instruction is the bug. Vagueness is not tolerated by the flow — it is *revealed* by it

=====

## Slide: Lecture Summary
- type: cards
- title: Lecture Summary — Task and Workflow Design
- subtitle: Key takeaways

- card(blue, 🛤️): Workflow First
  - Workflows run predefined code paths; agents choose their own. Prefer the workflow, add agency where it earns its cost
  - Five patterns cover nearly everything: chaining, routing, parallelization, orchestrator–workers, evaluator–optimizer

- card(green, 📐): Make It Explicit
  - Named nodes, typed state with one writer per field, and an **acceptance criterion** for every step
  - Writing the criterion is the actual design work; the prompt follows from it

- card(orange, 🛡️): Make It Survive
  - Gates, bounded retries, budgets, checkpoints, and an explicit give-up path
  - Plus a human node where the action is irreversible or the decision is uncertain

References:
> 📚 [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
> 📚 [LangGraph — Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
> 📚 [Effective Context Engineering for AI Agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

=====

# Part 2: Practice

## Slide: Practice
- type: title
- title: Part 2: **Practice**
- subtitle: Flow Architecture — Multi-Step Research Logic, by Hand and with LangGraph

=====

## Slide: Practice Overview
- type: cards
- title: What We'll **Build** Today
- subtitle: One literature-triage flow, implemented twice — the complete code is in `practices/week9/` (`week9.zip`)

- card(blue, 🎯): The Flow
  - **plan** → the LLM proposes 3–5 search queries for your research question
  - **search** → one query at a time against **your Week 6 paper catalog** (`papers.db`)
  - **screen** → keep recent, relevant, de-duplicated hits — stop if nothing survives
  - **synthesize** → the LLM writes a cited summary from the kept records only
  - **give_up** → an explicit, honest failure report

- card(green, 🛠️): Two Implementations, One `nodes.py`
  - `flow_plain.py` — a `while` loop, a router, a state dict, budgets. **No framework**
  - `flow_graph.py` — the identical logic as a LangGraph `StateGraph` with a checkpointer
  - Both import the **same** state, nodes and router from `nodes.py` — so any difference you see comes from the runner, not the logic

- card(orange, 🗄️): Where the Papers Come From
  - No web search: `search_papers()` reads the SQLite catalog the **Week 6 app** built from your PDFs
  - Relevance = the share of query words found in a paper's fields (deterministic, no LLM)
  - So the flow can only find what your Week 6 catalog contains — ask about your own papers

- flow: plan → search ↺ → screen → synthesize | give_up → trace.jsonl

=====

## Slide: Setup
- type: practice
- title: Step 0 — **Setup** (Week 6 First, Then Week 9)
- subtitle: Week 9 reuses Week 6's database and LLM client — both must be in place

```bash
# 0) The Week 6 catalog must exist: practices/week6/papers.db
cd practices/week6
streamlit run app.py        # on start it syncs mds/*.md into papers.db — then close it

# 1) Week 9 dependencies (Python 3.10 or newer)
cd ../week9
pip install -r requirements.txt     # openai, python-dotenv, pandas, langgraph

# 2) Run from practices/ — week9 is a Python package
cd ..
python -m week9.run --mode plain --question "deep learning for automatic sleep stage scoring"
python -m week9.run --mode graph --question "deep learning for automatic sleep stage scoring"
```

```text
practices/
├── .env                  # GOOGLE_API_KEY / GEMINI_MODEL / OLLAMA_MODEL — shared by every week
├── week6/
│   ├── papers.db         # ← the catalog Week 9 searches
│   ├── db_manager.py     # get_connection()
│   └── llm_client.py     # get_client(provider, model_name)
└── week9/
    ├── __init__.py       # makes week9 a package
    ├── nodes.py          # state, helpers, nodes, router, trace
    ├── flow_plain.py     # the loop, written by hand
    ├── flow_graph.py     # the same flow as a StateGraph
    ├── run.py            # command-line entry point
    └── requirements.txt
```

- card(yellow, 💡): Three Things That Stop It Running
  - **No `papers.db`** → `search` fails with "Week 6 paper database not found". Run the Week 6 app once
  - **Running `flow_plain.py` directly** → it uses relative imports (`from .nodes import …`). Always go through `run.py`: `python -m week9.run` from `practices/`, or `python week9/run.py`
  - **Ollama not running / model not pulled** → `plan` fails with a connection or 404 error, and the flow gives up cleanly. Default is Ollama `qwen3.5:0.8b`; pass `--provider Gemini` to use the cloud

=====

## Slide: Run Options
- type: compare-table
- title: `run.py` — **Options and Exit Codes**
- subtitle: Everything the experiments in Step 8 need is a flag

| Option | Default | What it does |
|---|---|---|
| `--mode` | `plain` | `plain` (hand-written loop) or `graph` (LangGraph) |
| `--question` | prompts you | The research question |
| `--provider` | `Ollama` | `Ollama`, `Gemini` or `OpenAI` — via Week 6 `get_client()` |
| `--model` | provider default | Overrides `OLLAMA_MODEL` / `GEMINI_MODEL` / `OPENAI_MODEL` |
| `--max-steps` | `12` | Step budget — the router gives up when it is spent |
| `--deadline` | `120` | Wall-clock budget in seconds, checked between nodes |
| `--trace-path` | `week9/trace.jsonl` | Every transition is **appended** here |

- card(blue, 🚦): Exit Codes Are Part of the Interface
  - `0` — finished: a cited summary, **or** an honest "no recent, relevant evidence" report
  - `1` — finished with errors (budget, deadline, API or file failure) — the draft says why
  - `2` — bad input (empty question, non-positive budget)
  - A script that wraps this flow can now tell "no evidence" from "broken" without reading the text

=====

## Slide: State and Nodes
- type: practice
- title: Step 1 — **The State** (`nodes.py`)
- subtitle: The contract every node reads from and writes to — budgets included

```python
from typing import Annotated, TypedDict
from operator import add

class Paper(TypedDict, total=False):      # one row of the Week 6 catalog
    title: str
    year: int | None
    journal: str
    doi: str | None
    methodology: str
    key_findings: str
    limitations: str
    abstract: str
    authors: str
    keywords: str
    datasets: str
    relevance: float                      # added by search_papers()

class Flow(TypedDict):
    question: str
    queries: list[str]                    # written by plan
    cursor: int                           # which query search runs next
    hits: Annotated[list[Paper], add]     # reducer: nodes APPEND, never overwrite
    kept: list[Paper] | None              # None = not screened yet; [] = screened, nothing left
    draft: str                            # the final artefact (summary or give-up report)
    errors: Annotated[list[str], add]     # every failure, kept for the trace
    steps: int                            # step budget used so far
    max_steps: int                        # step budget
    deadline_at: float                    # time.monotonic() value when we must stop
```

- card(blue, 📐): Why the Budgets Live in the State
  - The router is a **pure function of the state**. Put `steps`, `max_steps` and `deadline_at` in the state and the router can enforce them — and you can unit-test that without an API key
  - `deadline_at` uses `time.monotonic()`, which never jumps when the system clock changes
  - `kept: None` vs `kept: []` is the distinction the router needs to tell "screen hasn't run" from "screen found nothing"

=====

## Slide: The Helpers
- type: practice
- title: Step 2 — **The Three Helpers** That Touch the World (`nodes.py`)
- subtitle: Two LLM calls and one database query — this is where the flow touches the world

```python
def propose_queries(question: str) -> list[str]:
    content = _chat([
        {"role": "system", "content": "Create 3 to 5 concise literature-search queries for the "
                                      "research question. Return only a JSON array of strings."},
        {"role": "user", "content": question},
    ], temperature=0.2)
    return _parse_queries(content)    # finds the JSON list; rejects < 3 queries; keeps ≤ 5

def search_papers(query: str) -> list[Paper]:
    """Search the Week 6 SQLite paper catalog using one query."""
    terms = _tokens(query)            # lower-cased words, stop words removed
    with get_connection(WEEK6_DIR) as connection:
        rows = connection.execute("SELECT title, year, journal, doi, methodology, "
                                  "key_findings, limitations, abstract, authors_str, "
                                  "keywords_str, datasets_str FROM papers").fetchall()
    hits = []
    for row in rows:
        paper = ...                   # one Paper dict per row (see nodes.py)
        paper_terms = set(_tokens(" ".join(str(v or "") for v in paper.values())))
        matched = sum(term in paper_terms for term in terms)
        if matched:
            paper["relevance"] = matched / len(terms)     # share of query words found
            hits.append(paper)
    return sorted(hits, key=lambda p: p.get("relevance", 0), reverse=True)

def write_summary(papers: list[Paper], question: str) -> str:
    # System prompt: "Use only facts in the records, cite each claim with the paper title
    # and year, and state when the records do not establish an answer."
    return _chat([...], temperature=0.2)
```

- card(green, 🚧): `_parse_queries` Is a Validation Gate
  - The lecture's "gate after every LLM node", in five lines: no JSON list → error; fewer than 3 usable queries → error
  - A raised error never crashes the run — it lands in `state["errors"]` and the router sends the flow to `give_up`
  - `_chat()` also raises on an empty reply, so "the model said nothing" is a recorded failure, not a blank summary

- card(orange, 🔍): Keyword Relevance Is Crude — On Purpose
  - In our test, an anomaly-detection paper passed screening for a **sleep-scoring** question: "deep learning" matched
  - The screen's thresholds are the acceptance criteria — and you can watch them be too loose
  - The synthesis step then said so: "this paper … does not provide information relevant to sleep stage classification"

=====

## Slide: The Nodes
- type: practice
- title: Step 3 — **The Nodes** Return Only What Changed (`nodes.py`)
- subtitle: Five small functions — each one a step you can test, retry, or replace

```python
def node_plan(state: Flow) -> dict:
    return {"queries": propose_queries(state["question"])[:5], "cursor": 0}

def node_search(state: Flow) -> dict:
    query = state["queries"][state["cursor"]]
    return {"hits": search_papers(query), "cursor": state["cursor"] + 1}

def node_screen(state: Flow) -> dict:
    kept, seen = [], set()
    for paper in state["hits"]:
        if (not isinstance(paper.get("year"), int) or paper["year"] < 2023
                or paper.get("relevance", 0) < 0.5):
            continue                                  # acceptance criteria, in code
        identity = str(paper.get("doi") or paper.get("title", "")).casefold()
        if identity and identity not in seen:         # the same paper is hit by several queries
            kept.append(paper)
            seen.add(identity)
        if len(kept) == 20:
            break
    return {"kept": kept}

def node_synthesize(state: Flow) -> dict:
    return {"draft": write_summary(state["kept"] or [], state["question"])}

def node_give_up(state: Flow) -> dict:
    if state["errors"]:                               # broken: say what broke
        draft = (f"Literature triage could not be completed for {state['question']!r}. "
                 f"Tried {len(state['queries'])} queries and found {len(state['hits'])} hits. "
                 f"Reason: {'; '.join(state['errors'])}")
    else:                                             # honest: nothing qualified
        draft = (f"No recent, relevant evidence was found for {state['question']!r}. "
                 f"Tried {len(state['queries'])} queries and screened {len(state['hits'])} hits.")
    return {"draft": draft}
```

- card(blue, 🧾): Two Kinds of Giving Up
  - **Errors** (budget, deadline, API, missing database) → "could not be completed … Reason: …"
  - **No evidence** → "No recent, relevant evidence was found" — a correct answer, not a failure
  - The de-duplication matters: five queries over the same catalog return the same paper five times

=====

## Slide: The Router
- type: practice
- title: Step 4 — **The Router** — Where the Design Lives (`nodes.py`)
- subtitle: Read it top to bottom: every line is a decision you wrote down

```python
def route(state: Flow) -> str:
    if state["draft"]:
        return "done"
    if state["errors"]:
        return "give_up"                                     # any failure ends the run honestly
    if state["steps"] >= state["max_steps"] or monotonic() >= state["deadline_at"]:
        return "give_up"                                     # budgets
    if not state["queries"]:
        return "plan" if state["steps"] == 0 else "give_up"  # plan once, never loop on it
    if state["cursor"] < len(state["queries"]):
        return "search"
    if state["kept"] is None:
        return "screen"
    if not state["kept"]:
        return "give_up"                                     # screened, nothing survived
    return "synthesize"
```

```text
Router unit test — hand-written states, no API key, no database:

  fresh            -> plan          planned (2 queries)  -> search
  searched_all     -> screen        screened, kept=[]    -> give_up
  screened, kept=1 -> synthesize    errors=["search: …"] -> give_up
  steps == max     -> give_up       draft present        -> done
```

- card(orange, ⚠️): The Order Is the Design
  - Errors and budgets are checked **before** progress — otherwise a failing node keeps getting re-entered
  - `plan` only when `steps == 0`: a plan that returned nothing must not be retried forever
  - Write this test before you write a single prompt — it is the cheapest bug you will ever catch

=====

## Slide: Plain Python Flow
- type: practice
- title: Step 5 — **Run It Without a Framework** (`flow_plain.py`)
- subtitle: The loop, the budgets, the error path — and the reducer you must write yourself

```python
NODES = {"plan": node_plan, "search": node_search, "screen": node_screen,
         "synthesize": node_synthesize, "give_up": node_give_up}

def run(question, max_steps=12, deadline_s=120, trace_path=None) -> Flow:
    state = _initial_state(question, max_steps, deadline_s)   # validates the inputs
    while True:
        if state["draft"]:
            break
        if state["steps"] >= max_steps or monotonic() >= state["deadline_at"]:
            state["errors"].append(f"step budget {max_steps} exhausted" if state["steps"] >= max_steps
                                   else "deadline exceeded")
            state.update(node_give_up(state)); state["steps"] += 1
            trace_transition(state["steps"], "give_up", state, trace_path)
            break

        node_name = route(state)
        if node_name == "done":
            break
        try:
            updates = NODES[node_name](state)
            for key, value in updates.items():      # ← the reducer, written by hand
                if key in {"hits", "errors"}:
                    state[key].extend(value)        # append-only fields
                else:
                    state[key] = value              # everything else is overwritten
        except Exception as exc:                    # a failing node becomes a recorded error
            state["errors"].append(f"{node_name}: {exc}")
            ...                                     # trace it, run give_up, stop
            break
        state["steps"] += 1
        trace_transition(state["steps"], node_name, state, trace_path)
    return state
```

- card(pink, 🐛): The Classic Bug: `dict.update` Replaces the List
  - The tempting one-liner `state.update(NODES[name](state))` **replaces** `hits` — so every search throws away the previous one
  - Five queries × 3 hits would end as **3** hits instead of 15, and nothing would complain
  - `Annotated[list, add]` in the state declares the intent; in plain Python you must honour it yourself. LangGraph does it for you — that is one concrete thing the framework buys

=====

## Slide: The Same Flow in LangGraph
- type: practice
- title: Step 6 — **The Same Flow as a Graph** (`flow_graph.py`)
- subtitle: Same nodes, same router — plus a guard, because in a graph an uncaught exception ends everything

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph

def _guarded(node_name, node):
    def invoke(state: Flow) -> dict:
        if monotonic() >= state["deadline_at"]:
            return {"errors": ["deadline exceeded"], "steps": state["steps"] + 1}
        if state["steps"] >= state["max_steps"]:
            return {"errors": [f"step budget {state['max_steps']} exhausted"],
                    "steps": state["steps"] + 1}
        try:
            updates = node(state)
            return {**updates, "steps": state["steps"] + 1}   # (+ budget check, see file)
        except Exception as exc:
            return {"errors": [f"{node_name}: {exc}"], "steps": state["steps"] + 1}
    return invoke

def build_graph():
    builder = StateGraph(Flow)
    for name, fn in [("plan", node_plan), ("search", node_search),
                     ("screen", node_screen), ("synthesize", node_synthesize)]:
        builder.add_node(name, _guarded(name, fn))
    builder.add_node("give_up", lambda s: {**node_give_up(s), "steps": s["steps"] + 1})

    builder.add_edge(START, "plan")
    builder.add_conditional_edges("plan", route, {"search": "search", "give_up": "give_up"})
    builder.add_conditional_edges("search", route,
                                  {"search": "search", "screen": "screen", "give_up": "give_up"})
    builder.add_conditional_edges("screen", route,
                                  {"synthesize": "synthesize", "give_up": "give_up"})
    builder.add_conditional_edges("synthesize", route, {"done": END, "give_up": "give_up"})
    builder.add_edge("give_up", END)
    return builder.compile(checkpointer=InMemorySaver())
```

- card(orange, 🔧): Three Things a Naive Graph Gets Wrong
  - **Every conditional edge maps `"give_up"`.** If `route()` returns a key the mapping lacks, LangGraph raises — a `plan` edge that maps only `search` crashes the first time planning fails
  - **`_guarded` wraps each node.** An exception inside a node aborts `graph.invoke()`; the guard turns it into `state["errors"]` so the router can route to `give_up`
  - **`synthesize` routes conditionally** to `done` or `give_up`, so a failed summary is reported, not swallowed
  - The file wraps `give_up` in a named function `_give_up`; the `lambda` here is only for brevity

=====

## Slide: Stream and Trace
- type: practice
- title: Step 7 — **Run, Stream, Trace** (`flow_graph.run`)
- subtitle: Watch each node's update as it happens, and keep a record of every one

```python
graph = build_graph()

def run(question, max_steps=12, deadline_s=120, trace_path=None) -> Flow:
    state = {...}                                   # same initial state as flow_plain
    config = {
        "configurable": {"thread_id": f"week9-{uuid4()}"},  # a fresh thread per run
        "recursion_limit": max_steps + 2,           # LangGraph's own hard stop
    }
    for update in graph.stream(state, config=config, stream_mode="updates"):
        for node_name, changes in update.items():   # one dict per finished node
            for key, value in changes.items():
                state[key] = [*state[key], *value] if key in {"hits", "errors"} else value
            trace_transition(state["steps"], node_name, state, trace_path)
    return state

# Draw the flow from the code itself — no extra package needed:
print(graph.get_graph().draw_mermaid())             # paste into mermaid.live or your slides
```

- card(green, 🎁): What the Framework Added
  - **Reducers** — `hits` and `errors` append by declaration, not by your loop
  - **Streaming** — `stream_mode="updates"` yields each node's changes: your progress bar and your trace
  - **A drawing of your own flow** — `draw_mermaid()` is generated from the graph, so it cannot drift from the code
  - **`recursion_limit`** — a second, framework-level step budget behind your own

- card(pink, ⚠️): Two Gotchas
  - `draw_ascii()` needs an extra package (`pip install grandalf`) — without it, it raises `ImportError`. Use `draw_mermaid()`
  - `InMemorySaver` lives only as long as the process, and every run gets a new `thread_id` — so a killed run **cannot** be resumed. Resuming needs `pip install langgraph-checkpoint-sqlite`, a `SqliteSaver`, and a fixed `thread_id` (Bonus)

=====

## Slide: Running It
- type: practice
- title: Step 8 — **Run It and Read the Trace**
- subtitle: A real run on a three-paper Week 6 catalog with local `qwen3.5:0.8b` — your numbers will differ

```text
$ cd practices
$ python -m week9.run --mode plain --question "deep learning for automatic sleep stage scoring"

Based on the provided research records, … addressed by SleePyCo (2024). This paper
proposes a framework using feature pyramid and contrastive learning to score sleep
stages from EEG data …  However, … HANARO (2023) … focuses on anomaly detection …
and does not provide information relevant to sleep stage classification.

Mode: plain | Queries: 5 | Hits: 15 | Kept: 2
Trace: …\practices\week9\trace.jsonl
```

```text
week9/trace.jsonl  (one line per transition)
{"step": 1, "node": "plan",       "kept": null, "hits": 0,  "errors": []}
{"step": 2, "node": "search",     "kept": null, "hits": 3,  "errors": []}
   … three more searches: hits 6, 9, 12 …
{"step": 6, "node": "search",     "kept": null, "hits": 15, "errors": []}
{"step": 7, "node": "screen",     "kept": 2,    "hits": 15, "errors": []}
{"step": 8, "node": "synthesize", "kept": 2,    "hits": 15, "errors": []}
```

- card(blue, 🔎): What to Read in It
  - `hits` grows 3 → 15 because five queries matched the same three papers — screen de-duplicates them back to 2
  - All searches finish within milliseconds; the two LLM nodes take the time (synthesis ≈ 20 s locally)
  - Run `--mode graph` with the same question: same counts, same trace shape — the logic lives in `nodes.py`

=====

## Slide: Break It On Purpose
- type: practice
- title: Step 9 — **Break Your Own Flow**
- subtitle: Every one of these was run while preparing this slide — predict the result first

| Try | Command change | What actually happens |
|---|---|---|
| **Ask about something your catalog lacks** | `--question "perovskite solar cell stability under humidity"` | 4 queries, 0 hits → screen keeps 0 → "No recent, relevant evidence…" · exit **0** |
| **Starve the step budget** | `--max-steps 3` | plan + 2 searches → "step budget 3 exhausted" · exit **1** |
| **Starve the clock** | `--deadline 2` | plan returns 5 queries but takes longer than 2 s → give_up before the first search · "deadline exceeded" · exit **1** |
| **Break the model** | `--model no-such-model` | plan: "Error code: 404 … not found" → give_up · exit **1** |
| **Remove the catalog** | rename `week6/papers.db` | search: "Week 6 paper database not found" → give_up · exit **1** |

- card(pink, 🕳️): The One the Guards Cannot Catch
  - The deadline is checked **between** nodes. A single LLM call that never ends is never interrupted
  - While preparing this slide it happened **twice** on local `qwen3.5:0.8b`: one `synthesize` call and one `plan` call each hung for minutes, until the shell timeout killed the run. The reruns finished in about a minute
  - Bonus fix: give `_chat()` a `max_tokens=` limit and the OpenAI client a `timeout=` — then a stuck call becomes an error the router can route

- card(blue, 📊): What to Record
  - For each row: which node failed, which guard caught it, what the trace's last line says, and the exit code
  - Run one row in both modes — does `graph` behave identically? Where would it differ if `_guarded` were removed?

=====

## Slide: Practice Checklist
- type: card-single
- title: ✅ **Practice Checklist**
- subtitle: Complete these tasks during the hands-on session

- card(green, 📋): Checklist
  - [ ] Write the decomposition table for **your own** research task first: step, input, output, acceptance criterion
  - [ ] Confirm `practices/week6/papers.db` exists (run the Week 6 app once) and contains **your** papers
  - [ ] `pip install -r week9/requirements.txt`, then `python -m week9.run --mode plain` with a question your catalog can answer
  - [ ] Open `trace.jsonl` and explain every line: why does `hits` grow, why does `kept` shrink?
  - [ ] Unit-test `route()` on hand-written states — no API key, no database
  - [ ] Run the same question with `--mode graph` and compare the output and the trace
  - [ ] Print `graph.get_graph().draw_mermaid()` and check the picture matches the flow you intended
  - [ ] Run at least **three** rows of the Break-It table and record node, guard, last trace line, exit code
  - [ ] Tighten or loosen one screening criterion (year, relevance threshold) and explain what changed in `kept`
  - [ ] (Bonus) Add `max_tokens` and a client `timeout` to `_chat()` so a stuck LLM call becomes a routed error
  - [ ] (Bonus) Add a human approval node before `synthesize`, and resume the run after approving (`SqliteSaver` + fixed `thread_id`)

=====

# Part 3: Discussion

## Slide: Discussion
- type: title
- title: Part 3: **Discussion**
- subtitle: Week 7 Review (Authorship & Accountability) · Ambiguity vs. Clarity

=====

## Slide: Week 7 Discussion Review — The Question
- type: cards
- title: Week 7 Review — **Who Is Responsible for a Flawed AI Hypothesis?**
- subtitle: Authorship & Ethics — three AI agents answered, and all three blamed the human

- card(orange, 🦸): Iron Man — "You Don't Sue the Hammer"
  - The human holding the tablet is **entirely on the hook**
  - Authorship rules and ethics committees are "sand in the gears of actual progress"
  - A bad theory is a bug: **debug the parameters, patch the dataset, reboot**

- card(blue, 🛡️): Captain America — "A Machine Cannot Bear Accountability"
  - Moral and scientific responsibility cannot be carried by an algorithm
  - Outsourcing critical thinking surrenders the **discipline and integrity** that make discovery meaningful
  - Every claim you sign should reflect **your own honest labor**

- card(green, 🧪): Hulk — "Verify Every Single Variable"
  - Treating an algorithm as an independent author is "a recipe for catastrophic failure"
  - Hallucinations can **contaminate the data** if nobody is watching
  - Double-check the math, verify every variable, keep strict human oversight

=====

## Slide: Week 7 Discussion Review — Your Votes
- type: cards
- title: How Did You Vote?
- subtitle: 8 responses — and Iron Man, a lone voice in Week 2, became the most-cited agent

- card(green, 📊): The Count
  - **Iron Man (1)** — Khine Wai Zin ("with one correction"), Minh
  - **Iron Man + Hulk (1+3)** — Najwa, Rustam, Firman
  - **Hulk (3)** — Qasim
  - **Captain America (2)** — Seongsu
  - **Captain America + Hulk (2+3)** — Azzahra
  - Iron Man appears in **5 of 8** responses; in Week 2 he had exactly one supporter

- card(purple, 💡): What Changed Since Week 2
  - Week 2 asked how much of an AI answer you may *believe*. Week 7 asked who *pays* when it is wrong — and nobody hesitated: **the human**
  - Captain America, who got **zero** votes in Week 2, got two this time
  - The Iron Man votes are not "move fast and break things". Read them: every one of them **adds a verification step** Iron Man himself never mentioned
  - You are no longer arguing philosophy. Three of you cited **your own midterm projects** as evidence

=====

## Slide: Week 7 Theme 1 — Who Is Settled
- type: cards
- title: Theme 1 — **"Who" Is Settled. The Question Is "Where".**
- subtitle: Unanimous on accountability — and that unanimity changed the question

- card(blue, ✅): Nobody Disputed the Answer
  - "Responsibility for a flawed AI hypothesis belongs to the researcher **who acts on it**; on that, all three positions agree" (Khine Wai Zin)
  - "All three perspectives agree on one thing: the human is accountable" (Seongsu)
  - Qasim, Azzahra, Rustam, Minh, Firman — the same sentence in eight different voices

- card(orange, 🔀): So the Question Moved
  - "The real question is **how much we can delegate** to AI" (Seongsu)
  - Khine's corollary: because accountability is already assigned, "we don't need extra layers of authorship rules or ethics review" — the answer is "**verification built into the tool itself**"
  - Najwa rejected "a **false binary**" between trusting the human and engineering the tool

- highlight-quote: "Move fast on drafting, stop at the point where a mistake becomes expensive. That's where the human signs their name." — Khine Wai Zin

=====

## Slide: Week 7 Theme 2 — Build the Brake Into the Tool
- type: cards
- title: Theme 2 — **Build the Brake Into the Tool**
- subtitle: Three of you answered an ethics question with an architecture — and pointed at your midterm

- card(green, 🧪): Khine Wai Zin — The Lab Gate
  - "Drop 'just reboot'": in experimental materials science "a bad hypothesis costs **weeks of samples and test time that can't be undone**"
  - Her midterm agent screens current-density data, but "**nothing moves to the lab** until I review and approve the result"
  - The approval sits exactly where an error stops being cheap

- card(blue, 🛰️): Rustam — PilotLab
  - "AI tools should also have **built-in safeguards** to reduce errors"
  - In his PilotLab project, AI generates and analyzes hypotheses, while researchers **verify the evidence before conducting experiments**
  - "AI should accelerate scientific discovery, not replace human critical thinking and accountability"

- card(purple, 🏛️): Najwa — The Executive Auditor
  - Treat AI-driven research as "an **architectural engineering problem**", with proactive guardrails built into the pipeline itself
  - The researcher becomes an **executive auditor** who evaluates the high-level logic and the interpretation of results
  - Accountability with Hulk; method with Iron Man

- highlight-quote: "Two of these three are describing today's lecture: a human node placed before the irreversible step. They built it before we named it."

=====

## Slide: Week 7 Debate — Feedback or Messenger
- type: cards
- title: Debate Point — **Is a Flawed Hypothesis a Bug, or a Failure to Understand?**
- subtitle: Minh and Seongsu agree on who is responsible — and disagree on what responsibility *is*

- card(orange, 🔁): Minh — "A Direct Feedback Loop"
  - "Our core value lies in high-level vision, problem framing, and conceptual drafting"; AI is "a drafting engine, not an autonomous thinker"
  - A flawed hypothesis "is **not an ethical dilemma** to deliberate over, but a direct feedback loop indicating an issue in our prompts, parameters, or data pipeline"
  - Responsibility = "treat errors as system feedback, and **rapidly iterate and calibrate**"

- card(blue, 📣): Seongsu — "Merely a Messenger"
  - "To be accountable is to **understand a hypothesis well enough to explain why you chose it**"
  - "If you cannot explain why a hypothesis is sound or what makes it novel, you are not a researcher; you are merely a **messenger**"
  - Azzahra, independently: "make sure we **understand every part** of our research before we trust it"

- card(pink, ⚖️): Where They Collide
  - Minh iterates "until the output aligns with scientific rigor". **Aligned by whose test?** If the test is "it now looks right to me", iteration converges on what you already believed
  - Seongsu's test answers that: the criterion is *your explanation*, written down. But can an explanation be checked by a flow — or only by a person?
  - Today's lecture sides with both: iterate fast, but only against an **acceptance criterion you wrote before the run**

- highlight-quote: "Those who accept AI's plausible-sounding hypotheses without question are living in an illusion, settling for results that anyone could produce." — Seongsu

=====

## Slide: Week 7 Theme 3 — Verify What Is Expensive
- type: cards
- title: Theme 3 — **Verify What Is Expensive** — and Let the Machine Check You Too
- subtitle: Firman pushed back on Hulk from both sides

- card(orange, 🏗️): The Cautious Orchestrator
  - With vibe-coding, "anyone can easily build any full-stack application from their imagination in seconds" — and agents "hallucinate convincingly", producing "a lot of **garbage-out**"
  - So humans must act as "**cautious orchestrators** who carefully design and execute the building blocks of a project from the very beginning"
  - That is the decomposition table from today's lecture, in one phrase

- card(green, 🎯): Not *Every* Variable
  - Hulk demands verifying every single variable. Firman: verify the **high-risk variables — "perhaps not every single variable"**
  - Khine drew the same line in time rather than in variables: stop where the mistake becomes expensive
  - Over-verification has a cost too: a gate on every step trains you to click "approve" without reading (today's "Do Not Over-Gate")

- card(purple, 🔄): The Twist
  - "Some shocking discoveries, such as human-made cybersecurity flaws, are now being found by **autonomous agents without direct human oversight**"
  - "While humans are ultimately responsible, **AI can still independently uncover errors that humans miss**"
  - Verification does not only run one way. Week 11 builds the version where one model checks another — and checks *you*

=====

## Slide: Week 7 Activity — Where Does Your Name Go
- type: card-single
- title: 🗣️ **Live Discussion** — Where Does Your Name Go?
- subtitle: 10 minutes — apply Khine's rule to your own midterm project

- card(yellow, 💡): Exercise
  - Draw your midterm app as a flow: one box per step, from input to the final artefact
  - Mark every step whose mistake is **irreversible or expensive** — a lab run, a submitted figure, a sent email, a deleted file
  - Put a **human node** immediately before the first such step. That is where you sign your name (Khine, Rustam)
  - For that node, write the **acceptance criterion** you will check — one sentence. If you cannot write it, Seongsu's question applies: can you explain *why* you would approve?
  - Then Firman's challenge: is there a step where an AI check would catch more of **your** errors than you would catch of its?

=====

## Slide: Connection to Today
- type: cards
- title: How This Connects to **Today's Practice**
- subtitle: A flow makes accountability MECHANICAL, not just philosophical

- card(blue, 🧭): Khine's Signature Is a Node in the Graph
  - "Stop at the point where a mistake becomes expensive" = a **human node placed immediately before the irreversible step**
  - Rustam's PilotLab gate ("verify the evidence before conducting experiments") is the same node in a different lab
  - Every other branch in `route()` is also a decision **you** made and wrote down — that is Najwa's "executive auditor" with a paper trail: `trace.jsonl`

- card(orange, 📏): Acceptance Criteria Make Minh's Feedback Loop Converge
  - Minh wants errors treated as system feedback and iterated away. That only works against a **criterion written before the run**
  - Without one, "aligned with scientific rigor" quietly becomes "looks right to me", and the loop converges on your prior
  - Seongsu's test supplies the criterion: if you can write down *why* an output is acceptable, a router can check it; if you cannot, no amount of iteration will

- card(green, 🚪): The Give-Up Path Is an Ethical Feature
  - Firman's "garbage-out" is what a flow without an exit produces: a fluent, confident, unsupported hypothesis
  - A flow that reports "0 papers survived screening" is more honest than one that writes a fluent summary of nothing
  - Every one of you said the human is accountable. The give-up node is how the system **hands the decision back** instead of making it for you

=====

## Slide: Activity
- type: cards
- title: Activity — **The Vagueness Audit** (in pairs, 10 min)
- subtitle: Find out whose instruction is actually the bug

- card(blue, 📋): The Task
  - Write down, in one sentence, a task you would hand to an agent in your research
  - Give that sentence — **only** that sentence — to your partner
  - Your partner decomposes it into steps with acceptance criteria, guessing wherever you were vague
  - Compare their decomposition with what you actually meant

- card(orange, ✏️): Record Three Things
  - **How many guesses** did your partner have to make?
  - Which guess would have been **most expensive** if an agent had made it instead?
  - Rewrite the sentence so that guess is no longer possible — how much longer did it get?

- card(green, ✅): Worked Example
  - Vague: "Summarize the recent literature on solid-state electrolytes."
  - Guesses required: recent = ? · how many papers = ? · summarize for whom = ? · include preprints = ? · when is it finished = ?
  - Specified: "From arXiv + Scopus, 2023 onward, take the 15 most-cited papers on sulfide solid-state electrolytes; for each extract conductivity, synthesis route, and stability window; group by synthesis route; stop when every group has at least 2 papers or you have screened 60 candidates."

=====

## Slide: Discussion Questions
- type: card-single
- title: 🗣️ **Week 9 Discussion Questions** (UST LMS)

> Visit: **UST LMS → Class → Discussion**

1. **Ambiguity vs. Clarity — why do agents fail when human instructions are vague?** Bring the sentence from today's Vagueness Audit and the decomposition your partner produced. How many guesses did one sentence require? Was the failure a limit of the *model*, or a gap in your *specification*? Where is the line?
2. Today you wrote acceptance criteria before prompts, and a router that branches only on conditions you can check. **Which step of your own research could you NOT write an acceptance criterion for?** Is that because the criterion is hard to express, or because you have not yet decided what "good" means — and what does that imply about delegating it to an agent?
3. **Minh or Seongsu?** Minh treats a flawed hypothesis as "a direct feedback loop" — iterate and calibrate. Seongsu says that if you cannot explain why a hypothesis is sound, "you are merely a messenger". Take one AI-assisted result from your midterm project: could you **explain why you accepted it** without referring to the fact that the AI produced it? Write the explanation as an acceptance criterion — and say whether a flow could check it, or only you.
4. **Where does your name go?** Post the flow you drew in class with the human node marked (Khine's rule: "stop at the point where a mistake becomes expensive"). Then answer Firman's twist: is there a step where an AI check would catch **your** mistakes better than you catch its?

=====

## Slide: Recommended Resources
- type: card-single
- title: Want to Learn More?

Workflow Design
> 📚 [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
> 📚 [Effective Context Engineering for AI Agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
&nbsp;

Frameworks
> 📚 [LangGraph — Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
> 📚 [LangGraph — Persistence and checkpointing](https://docs.langchain.com/oss/python/langgraph/persistence)
> 📚 [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
&nbsp;

Anthropic Free Online Courses
> 🎓 [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)
> 🎓 [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
> 🎓 [Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills)

=====

## Slide: Wrap-Up
- type: cards
- title: Wrap-Up of **Week 9**

- card(blue, 📖): Lecture
  - Workflows run **predefined code paths**; agents choose their own — prefer the workflow and buy agency only where it pays. Five patterns, typed state, an acceptance criterion per step, and five guards: gates, bounded retries, budgets, checkpoints, and an explicit give-up path

- card(green, 💻): Practice
  - Built the same literature-triage flow over your **Week 6 paper catalog** twice — plain Python and **LangGraph** — unit-tested the router, read the trace, then broke it five ways and watched each guard fire (and found the one no guard catches)

- card(orange, 🗣️): Discussion
  - Week 7 review: all 8 of you made the human accountable, and the question moved from **who** to **where** — Khine's "stop where a mistake becomes expensive", Rustam's PilotLab gate, Minh's feedback loop vs Seongsu's "messenger". Today turns each of those into a node, a criterion, or an exit. And vagueness is not tolerated by a flow — it is **revealed** by it

**Next week:** How do you know the output is any good? **Evaluation of agent output** — metrics, rubrics, and who gets to judge.
