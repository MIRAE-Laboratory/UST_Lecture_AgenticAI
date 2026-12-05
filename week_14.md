## Slide: Title
- type: title
- title: Human in the Loop (HITL)
- subtitle: Safety, Audit, and the "Stop" Button

> Week 14 of Phase 4: Collaboration & Future (Weeks 13-16)

=====

## Slide: Contents
- type: cards
- title: Contents
- subtitle: Lecture, Practice, and Discussion for Week 14

- card(blue, 📖): 1. Lecture
  - The autonomy spectrum — **HITL vs HOTL**: approve first, or watch and intervene
  - Three checkpoint patterns: approval, review, intervention
  - Designing "Stop" buttons, audit logs, and approval UX

- card(green, 💻): 2. Practice
  - Add a **human approval gate** (HITL) + an **on-the-loop mode with rollback** (HOTL)
  - Audit log + stop button + resume from checkpoint

- card(orange, 🗣️): 3. Discussion
  - Week 13 — Leadership of conflicting agents (8 responses)
  - Course reflection + path forward

=====

# Part 1: Lecture

## Slide: Lecture
- type: title
- title: Part 1: **Lecture**
- subtitle: Safety & Audit — Designing the "Stop" Button

=====

## Slide: Why HITL
- type: cards
- title: Why **Human in the Loop** Now?

- card(blue, 🚗): An Everyday Story First
  - Imagine self-driving cars with NO brake pedal — would you ride in one?
  - Probably not. Even if the AI is 99% safe, the **1% needs a human override**
  - Your AI agents are the same: at some point, **somebody needs a brake pedal**

- card(orange, 📚): The Story So Far in This Course
  - Week 4: agent acts via tools · Week 9: a workflow chains those actions
  - Week 11: agent reflects on itself
  - Week 12-13: agents remember and form teams
  - Each addition gave more autonomy — at some point YOU stop being supervisor and start being a passenger

- card(red, ⚠️): The Week 13 Class Consensus
  - 12 out of 12 responses agreed: humans MUST be in the loop somewhere
  - The real disagreement was about **WHERE** (Gyeongsu vs Hulk)
  - This week: actually build the checkpoints you argued about

- card(green, 🎯): The Practical Question
  - Make every step require approval → cost + speed explode
  - Remove all approval → irreversible mistakes become invisible
  - **HITL design = picking the RIGHT checkpoints, not adding all or none**

=====

## Slide: The Autonomy Spectrum
- type: card-single
- title: The **Autonomy Spectrum** — Think of Driving a Car

```mermaid
graph LR
    A[🚗 Manual<br/>You drive everything<br/>every turn, every brake] --> B[👨‍🏫 In the Loop<br/>Driving instructor<br/>OKs every move] --> C[🛞 On the Loop<br/>Cruise control<br/>you watch, take over if needed] --> D[🛣️ Over the Loop<br/>Highway autopilot<br/>you check in occasionally] --> E[🤖 Full Auto<br/>Robotaxi<br/>no human in vehicle]

    style A fill:#fff3cd
    style B fill:#cce5ff
    style C fill:#d4edda
    style D fill:#ffe5cc
    style E fill:#f8d7da
```

- card(yellow, 💡): The Driving Analogy in One Line Each
  - **In the loop** = student driver with instructor (slowest, safest)
  - **On the loop** = cruise control (you're watching, ready to brake)
  - **Over the loop** = you set the destination, autopilot drives (you check periodically)
  - **Full auto** = robotaxi (you're a passenger, no controls)

- card(green, 🎯): The Key Insight — Mix Modes Per Action
  - Same trip can be: cruise control on highway + manual in parking lot
  - Your AI app: **strict approval for "send email" / autopilot for "search papers"**
  - HITL isn't ONE setting for the whole app — it's a choice **per action type**

=====

## Slide: Concrete Examples
- type: cards
- title: Where You've Already Lived on This Spectrum

- card(blue, 💳): "In the Loop" — Bank Transfer Over $1,000
  - Bank app asks: "Confirm: send $5,000 to John Doe?"
  - Nothing happens until you click YES
  - High stakes + irreversible → approve every single one

- card(green, 📺): "On the Loop" — Netflix Autoplay
  - Next episode starts automatically (10-sec countdown)
  - You can hit "Cancel" — but if you do nothing, it plays
  - Low stakes + reversible → default to action, give you override

- card(orange, 🌡️): "Over the Loop" — Home Thermostat
  - You set "keep room at 22°C"
  - System runs heating/cooling automatically all day
  - You only check the temperature occasionally; intervene only on weird readings

- card(red, 🤖): "Full Auto" — Spam Filter
  - You never see spam emails to approve their deletion
  - Mistakes happen (real mail in spam folder), but cost is low
  - Reviewing each one would defeat the entire purpose

=====

## Slide: HITL vs HOTL
- type: cards
- title: **HITL vs HOTL** — Approve First, or Watch and Intervene?
- subtitle: The two most useful points on the spectrum, side by side

- card(blue, 🛂): HITL — Human-IN-the-Loop
  - The agent **stops and waits** — nothing happens without a human click
  - Human is a **gate**: approval comes BEFORE the action
  - Cost: every decision interrupts a human → doesn't scale to high volume
  - Use when: **irreversible, high-stakes, or legally accountable** actions

- card(green, 🛞): HOTL — Human-ON-the-Loop
  - The agent **proceeds by default**; the human monitors and can intervene
  - Human is a **supervisor**: dashboards, alerts, stop buttons — attention only on exceptions
  - Cost: a missed alert becomes an incident → needs good monitoring + **rollback**
  - Use when: **frequent, reversible, time-sensitive** actions

- card(orange, ⚖️): Choosing Between Them — Per Action, Not Per App
  - Two questions: **Is it reversible? How often does it happen?**
  - Rare + irreversible → HITL (approve first)
  - Frequent + reversible → HOTL (watch, intervene on exception)
  - Today's practice builds **both**: an approval gate (HITL) and an on-the-loop mode with rollback (HOTL)

=====

## Slide: Three Checkpoint Types
- type: cards
- title: Three Kinds of Human Checkpoint — **The Restaurant Analogy**

- card(blue, ✋): 1. Approval Gate — **Before the chef cooks**
  - Waiter reads your order back: "Steak, medium-rare, no garlic — correct?"
  - Kitchen doesn't start until you confirm
  - For AI: "Agent wants to send this email — Send / Cancel / Edit?"
  - **Use when**: action is irreversible OR expensive (sending money, deleting files)

- card(orange, 👁️): 2. Review — **After the meal arrives**
  - You eat → you check the bill → "wait, I didn't order this dessert"
  - The action already happened, but you can complain / correct / refund
  - For AI: agent runs, you read logs later, flag mistakes for next run
  - **Use when**: action is cheap and reversible (search a paper, draft a summary)

- card(red, ⛔): 3. Intervention — **Mid-cooking, you smell burning**
  - Chef is in the middle of preparing → you run in and yell "STOP!"
  - Whatever was being made gets halted; you decide if it's salvageable
  - For AI: long task is running → user clicks "Stop" → it pauses cleanly
  - **Use when**: tasks take a long time and conditions might change mid-way

- highlight-quote: "Before / After / During — every real system uses all three at different points. The skill is matching the right one to the right action."

=====

## Slide: Designing Stop Buttons
- type: cards
- title: Designing Stop Buttons — **The Elevator vs The Plug**

- card(red, ❌): Bad Stop Button — **Pulling the Plug**
  - Imagine yanking your laptop's power cord mid-write
  - You lose your document; the file is corrupted; restart from scratch
  - In AI: kills the call mid-stream, leaves half-written outputs, no record
  - Worse: next run has no idea what happened

- card(green, ✅): Good Stop Button — **The Elevator Emergency Stop**
  - Elevator finishes reaching the next floor, THEN stops safely
  - Doors open, you can step out, system knows exactly where it is
  - Anyone can press "Resume" and the elevator continues normally
  - In AI: **stop at the next safe boundary** (end of current step, not mid-step)

- card(orange, 🔑): Four Properties of a Good Stop Button
  - **Safe boundary**: finishes the current step, then halts (no orphaned state)
  - **State-saved**: remembers what was done — like a video game save point
  - **Resumable**: a "Resume" button picks up where you stopped
  - **Logged**: the stop itself is recorded (when + who + why)

- highlight-quote: "Pulling the plug is fast. Pressing the elevator stop button is safe. Build the second one."

=====

## Slide: The Audit Log
- type: cards
- title: The Audit Log — **The Airplane Black Box**

- card(blue, ✈️): The Analogy
  - Every commercial flight has a "black box" that records EVERYTHING
  - Pilot inputs, sensor readings, every alarm, every decision
  - **When something goes wrong**, investigators replay it
  - Same for AI agents: log what happened so you can replay it later

- card(green, 📓): What to Record (the 5 W's)
  - **What** did the agent do or propose?
  - **When** did it happen? (timestamp)
  - **Who** decided? (agent X, or human Y who approved)
  - **Why**: what inputs led to this action? (prompt, retrieved context)
  - **Outcome**: what was produced or what did the human decide?

- card(orange, 🎯): What the Log Buys You
  - **"Why did it do that last Tuesday?"** → you can actually answer
  - **Pattern spotting**: "I rejected this kind of suggestion 5 times" → fix the prompt
  - **Trust**: users believe the system because they can SEE the history
  - **Compliance**: collaborators / regulators can verify the process

- card(red, ⚠️): What NOT to Log
  - Passwords, API keys, personal info — sanitize before writing
  - Avoid logging gigabytes of redundant context — store references instead
  - The log itself needs a retention policy (delete after N days)

=====

## Slide: Approval UX
- type: cards
- title: How to Ask the Human — **Three Familiar UI Patterns**

- card(blue, ⏸️): Inline (blocking) — **Like a Pop-up Confirmation**
  - "Are you sure you want to delete this file?"
  - You can't continue until you click Yes or No
  - Best for: **rare, important decisions** (1-2 per session)
  - Bad for: every search query (you'd quit the app in frustration)

- card(green, 📬): Async (queue) — **Like Your Email Inbox**
  - Requests pile up in a list; you review when convenient
  - Maybe a notification: "5 items waiting for your approval"
  - Best for: **flows that take hours/days**, multi-person teams
  - Example: code reviewers approving pull requests overnight

- card(orange, 📊): Batch (dashboard) — **Like Grading Assignments**
  - "Here are 50 things to approve. Approve all / reject 3 / edit 2"
  - You see them side-by-side, spot patterns quickly
  - Best for: **routine high-volume** (50+ similar decisions at once)
  - Example: moderating social media posts

- card(red, 💸): The Hidden Cost of Asking
  - Every approval click = ~30 seconds of human attention
  - 100 approvals/day = ~50 minutes of focused work
  - **Pick the cheapest UI for the decision** — but don't skip the decision

=====

## Slide: The Checkpoint Tradeoff
- type: cards
- title: The Tradeoff — **More Safety Costs More Speed**

- card(red, ⚖️): Gyeongsu's Critique (from Week 12)
  - "If we have to babysit the system at every step, we lose all the benefits of automation"
  - Too many checkpoints → app becomes useless (you'd just do it yourself)

- card(orange, 🪧): "Approval Theater" — The Trap to Avoid
  - This is when users **click "approve" without reading**
  - Like quickly clicking "Accept Cookies" on every website without thinking
  - The checkpoint exists on paper, but nobody actually checks anything
  - **Result**: you pay the speed cost AND get no safety benefit

- card(green, 🎯): Four Questions to Decide Where Checkpoints Go
  - **Can you undo it?** No → approval needed (sending email, deleting data)
  - **What's the cost if wrong?** High → approval; low → maybe auto
  - **Is the AI confident?** Routine task it's seen 1,000 times → auto; novel → human
  - **Will you check the log later?** If yes, you can let it run and review

- card(blue, 👍): A Reasonable Default Rule
  - Routine, reversible actions → **on the loop** (review samples)
  - Irreversible or novel actions → **in the loop** (approval before)
  - Physical or financial real-world consequences → **never fully auto**

=====

## Slide: Real-World Patterns
- type: cards
- title: HITL **in the Wild** — Patterns You've Already Used

- card(blue, 💳): Online Shopping Checkout
  - Browse + add to cart → automatic (no approval needed)
  - Final payment step → **always asks you to confirm**
  - Irreversible (charging the card) gets the approval gate

- card(orange, 🏥): Medical AI for Tumor Screening
  - AI scans 1,000 X-rays overnight, flags 20 as suspicious (auto)
  - Radiologist reviews ONLY the 20 flagged ones the next morning (in the loop)
  - Final diagnosis decision = always human
  - The "flag → human reviews only the flagged" pattern, at hospital scale

- card(green, 🔬): Lab Experiments (Your Field!)
  - AI suggests an experimental setup → you double-check before running
  - Experiment runs autonomously → you review the data afterward
  - If results look weird → you intervene (re-run, adjust, debug)
  - **All three checkpoint types in ONE workflow**

- card(red, ⚛️): Nuclear Plant Operations
  - Monitors run automatically, dashboards show health
  - Routine adjustments → automated
  - Anything affecting reactor → requires multiple human signoffs
  - **Same plant uses ALL FOUR levels** of the autonomy spectrum

=====

## Slide: Lecture Summary
- type: cards
- title: Lecture Summary — **HITL & HOTL**

- card(blue, 🎚️): The Spectrum
  - Full manual ↔ in-the-loop ↔ on-the-loop ↔ over-the-loop ↔ full auto
  - **HITL** = gate before the action; **HOTL** = monitor + rollback after
  - Pick a different point per action, not per system

- card(green, ✋): Three Checkpoint Types
  - **Approval gate** (before), **Review** (after), **Intervention** (during)
  - Designed correctly, each adds safety without killing speed

- card(orange, 📓): The Plumbing
  - Stop button = checkpoint-aware + state-preserving + resumable + auditable
  - Audit log = action / inputs / output / decision / actor / time
  - These are the **engineering** that makes "humans in the loop" actually work

=====

# Part 2: Practice

## Slide: Practice
- type: title
- title: Part 2: **Practice**
- subtitle: A Human Approval Gate (HITL) + an On-the-Loop Mode (HOTL)

=====

## Slide: Practice Overview
- type: cards
- title: Practice Overview — **What We'll Build**

- card(blue, 🎯): The Goal — Adding a "Confirm Order" Step
  - Remember the restaurant analogy? We'll add the waiter's confirmation
  - Take Week 13's Proposer-Reviewer pipeline
  - After the Reviewer critiques → **pause and ask the human**
  - "Should we revise based on this critique, or is the critique wrong?"

- card(green, 📁): Standalone Project — `practices/week14/`
  - `team.py` — the Week 13 roles, **copied in** so this project runs alone
  - `oversight.py` — audit log + state machine (the "kitchen status board")
  - `app.py` — a complete Streamlit app: approval gate (HITL) + on-the-loop mode (HOTL)

- card(orange, ⚡): Why THIS Specific Spot?
  - The critique → revise boundary is **short** but **high-value**
  - User reads ONE critique → makes ONE decision → big effect on the final answer
  - **Best ratio of approval cost vs decision impact** in the whole stack
  - You don't want to approve every word — but this one is worth it

=====

## Slide: Audit Log
- type: practice
- title: Step 1 — **Audit Log Module** (`oversight.py`)
- subtitle: Append-only record of every action + decision

```python
# oversight.py
import json, time
from pathlib import Path

# Anchor to this file's folder — works no matter where streamlit is launched from
LOG_PATH = Path(__file__).parent / "audit.jsonl"


def log_event(event_type, **fields):
    """Append one event to the audit log (JSON Lines format)."""
    record = {"ts": time.time(), "type": event_type, **fields}
    with LOG_PATH.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")
    return record


def load_log(limit=50):
    """Read the most recent N events (newest first)."""
    if not LOG_PATH.exists():
        return []
    lines = LOG_PATH.read_text(encoding="utf-8").splitlines()
    return [json.loads(line) for line in lines[-limit:][::-1]]
```

- card(yellow, 💡): Why JSON Lines (`.jsonl`)?
  - Append-only — safe to write while reading
  - One event per line — easy to grep, tail, parse
  - Industry standard for audit trails / structured logs

=====

## Slide: Approval State Machine
- type: practice
- title: Step 2 — **Approval States** (`oversight.py`)
- subtitle: Track where the flow is + what the user decided

```python
# Add to oversight.py
from enum import Enum

class FlowState(str, Enum):
    IDLE = "idle"
    PROPOSED = "proposed"           # Round 1 done, waiting for nothing
    CRITIQUED = "critiqued"         # Round 2 done, waiting for human decision
    APPROVED_REVISION = "approved"  # Human said "go ahead and revise"
    REJECTED = "rejected"           # Human said "stop, this critique is wrong"
    REVISED = "revised"             # Round 3 done
    STOPPED = "stopped"             # User clicked Stop


def init_state():
    """Initialize a fresh flow state dict."""
    return {
        "state": FlowState.IDLE,
        "topic": "",
        "proposal": "",
        "critique": "",
        "revision": "",
        "human_note": "",
    }
```

- card(yellow, 💡): Why an Explicit State Machine?
  - Streamlit reruns the whole script on every click — you need persistent state
  - The states give the UI a clear "what should I show / which buttons are enabled"
  - This is the core pattern for ANY interactive multi-step agent UI

=====

## Slide: The Gated Workflow
- type: practice
- title: Step 3 — **UI: Gated Workflow** (`app.py`, standalone)
- subtitle: Run Round 1+2 automatically; pause; resume after human decision

```python
# app.py — Run:  streamlit run app.py
import os, time
import streamlit as st
from dotenv import load_dotenv
from google import genai
from team import run_role
from oversight import log_event, load_log, init_state, FlowState

load_dotenv()
client = genai.Client(api_key=os.environ.get("GOOGLE_API_KEY"))
model = os.environ.get("LLM_MODEL", "gemini-3.1-flash-lite")

if "hitl" not in st.session_state:
    st.session_state.hitl = init_state()
flow = st.session_state.hitl

st.title("🛂 HITL Team — Human Approval Gate")

hotl_mode = st.toggle("🛞 On-the-loop mode — auto-approve, intervene only if needed")

topic = st.text_input("Research topic", value=flow["topic"], key="hitl_topic")

# === Stage A: Start (Round 1 + Round 2 auto-run) ===
if flow["state"] == FlowState.IDLE:
    if st.button("▶️ Start (Propose + Critique)", disabled=not topic):
        flow["topic"] = topic
        flow["proposal"] = run_role(client, model, "proposer",
                                    task=f"Propose a hypothesis about: {topic}")
        log_event("propose", text=flow["proposal"])

        flow["critique"] = run_role(client, model, "reviewer",
                                    task="Review the hypothesis above.",
                                    history=f"[Proposer]: {flow['proposal']}")
        log_event("critique", text=flow["critique"])

        flow["state"] = FlowState.CRITIQUED
        st.rerun()
```

=====

## Slide: Approval Gate UI
- type: practice
- title: Step 4 — **Approval Gate UI** (continue in `app.py`)
- subtitle: Show proposal + critique, wait for human decision

```python
# === Stage B': HOTL — proceed by default, log it, human intervenes later ===
if flow["state"] == FlowState.CRITIQUED and hotl_mode:
    log_event("decision", choice="auto_approve", mode="hotl")
    flow["state"] = FlowState.APPROVED_REVISION
    st.rerun()

# === Stage B: HITL — show critique, wait for human decision ===
if flow["state"] == FlowState.CRITIQUED:
    st.subheader("🟦 Proposal")
    st.write(flow["proposal"])
    st.subheader("🟧 Critique")
    st.info(flow["critique"])

    flow["human_note"] = st.text_area(
        "Optional note to the Proposer (will be passed to Round 3)",
        value=flow["human_note"],
    )

    col1, col2, col3 = st.columns(3)
    if col1.button("✅ Approve — proceed to revise"):
        log_event("decision", choice="approve", note=flow["human_note"])
        flow["state"] = FlowState.APPROVED_REVISION
        st.rerun()
    if col2.button("❌ Reject — discard critique"):
        log_event("decision", choice="reject", note=flow["human_note"])
        flow["state"] = FlowState.REJECTED
        st.rerun()
    if col3.button("⛔ Stop"):
        log_event("decision", choice="stop")
        flow["state"] = FlowState.STOPPED
        st.rerun()
```

- card(yellow, 💡): Three Buttons = Three Decisions
  - **Approve**: critique is useful, run Round 3 with it
  - **Reject**: critique is wrong, stop here (or restart)
  - **Stop**: I'm done, save the audit trail and exit cleanly

- card(yellow, 🛞): The HOTL Branch (Stage B')
  - With the toggle ON, the gate doesn't wait — it **auto-approves and logs it**
  - The human's control moves from "approve first" to "**rollback after**" (next step)
  - Reversible step + full audit trail = safe to run on-the-loop

=====

## Slide: Resume + Final + Log View
- type: practice
- title: Step 5 — **Resume, Show Final, View Audit Log**

```python
# === Stage C: Apply human decision ===
if flow["state"] == FlowState.APPROVED_REVISION:
    history = (f"[Proposer]: {flow['proposal']}\n"
               f"[Reviewer]: {flow['critique']}\n"
               f"[Human note]: {flow['human_note']}")
    flow["revision"] = run_role(client, model, "proposer",
        task="Revise your hypothesis using the critique + human note. 2-3 sentences.",
        history=history)
    log_event("revise", text=flow["revision"])
    flow["state"] = FlowState.REVISED
    st.rerun()

if flow["state"] in (FlowState.REVISED, FlowState.REJECTED, FlowState.STOPPED):
    st.subheader(f"Final state: {flow['state'].value}")
    if flow["revision"]:
        st.success(flow["revision"])
    # HOTL intervention: the human can roll back AFTER the auto-approved action
    if flow["state"] == FlowState.REVISED:
        if st.button("↩️ Rollback — return to the gate and decide manually"):
            log_event("rollback", from_state=str(flow["state"]))
            flow["revision"] = ""
            flow["state"] = FlowState.CRITIQUED
            st.rerun()
    if st.button("🔄 New Run"):
        st.session_state.hitl = init_state()
        st.rerun()

# === Audit log viewer (always visible) ===
with st.expander("📓 Audit Log (recent 50 events)"):
    for ev in load_log():
        st.markdown(
            f"`{time.strftime('%H:%M:%S', time.localtime(ev['ts']))}` "
            f"**{ev['type']}** — {ev.get('choice', ev.get('text', ''))[:120]}"
        )
```

- card(yellow, 💡): The Resume Pattern
  - State is stored in `session_state` → Streamlit reruns don't lose progress
  - Each button click changes state + calls `st.rerun()`
  - For multi-session resume, swap `session_state` for a database — same pattern

- card(yellow, ↩️): Rollback = HOTL's Safety Net
  - In HOTL mode the action already ran — intervention means **undo + re-decide**
  - This only works because the step is reversible and every event is in the audit log
  - Irreversible steps (send, publish) must stay HITL — no rollback exists for those

=====

## Slide: Practice Checklist
- type: card-single
- title: ✅ **Week 14 Practice Checklist**

### Stage 1 — Build the Oversight Module
1. - [ ] Create `oversight.py` with `log_event()`, `load_log()`, `FlowState`, `init_state()`
2. - [ ] Test logging by calling `log_event("test", x=1)` → check `audit.jsonl` was created
3. - [ ] Make sure the file appends (run twice — should have 2 lines)

### Stage 2 — Wire the Gated UI
4. - [ ] Write `app.py` — the complete standalone app (Steps 3, 4, 5 above)
5. - [ ] Run end-to-end: enter topic → see proposal + critique → click Approve → see revision
6. - [ ] Open the audit log expander — are all events recorded?

### Stage 3 — Test Each Decision Path
7. - [ ] Run the flow, click **Approve** → does the human note actually appear in the revision?
8. - [ ] Run again, click **Reject** → does the flow stop cleanly without running Round 3?
9. - [ ] Run again, click **Stop** mid-flow → does the audit log capture the stop event?

### Stage 4 — HOTL Mode
10. - [ ] Turn ON 🛞 on-the-loop mode → the gate auto-approves; check the `auto_approve` event in the log
11. - [ ] Click **↩️ Rollback** on a revision → you're back at the gate; decide manually this time
12. - [ ] Compare the two audit trails: HITL run vs HOTL run — which is longer? which was faster?

### Stage 5 — Reflect
13. - [ ] Look at your audit log after 3-4 runs. Could you reconstruct what happened without your memory?
14. - [ ] In YOUR capstone: which actions deserve HITL (approve first), and which HOTL (watch + rollback)? Why?

=====

# Part 3: Discussion

## Slide: Discussion
- type: title
- title: Part 3: **Discussion**
- subtitle: Leadership Frameworks + Course Reflection

=====

## Slide: Week 13 Discussion Recap
- type: cards
- title: Week 13 — **Leadership of Conflicting Agents**
- subtitle: 8 responses — the class converged on a routing pattern, then three students went further

- card(green, 📊): The Vote
  - **Iron Man — delegate to a Reviewer Agent (1)**: Minh
  - **Hulk — verify at every intersection (3)**: Qasim
  - **Cap, modified (2)**: Khine · **1+2**: Seong su · **1+3**: Azzahra
  - **Reframed the question**: Jemal, Najwa, Rustam

- card(blue, 🤝): The Routing Pattern (Khine, Azzahra, Jemal)
  - Agents handle the **routine** work and log minor conflicts
  - A real conflict **auto-escalates to a named human** — with both sides' sources
  - Humans check the **critical** steps, not every step
  - "Use the tools, but keep the responsibility human" — Khine

- card(red, 🔥): Three Insights Worth Keeping
  - Conflict between agents is **signal, not noise**
  - Don't average a disagreement away — **escalate it with evidence**
  - Audit the **designers and their assumptions**, not just the outputs

=====

## Slide: Three Takeaways
- type: cards
- title: Three Takeaways from **Your Responses**

- card(blue, 🔬): Conflict Is a Diagnostic — Jemal
  - Two agents disagree on CO₂ uptake? Maybe one source used TGA, the other mass gain — **a real methodological difference**
  - Iron Man's master AI would compress that into one number and erase it; Hulk's overrides at every turn cause **alert fatigue**
  - A good lab head: let agents settle minor issues, escalate data/method disputes to one named person, and **spot-check even agreed outputs** — similar models share blind spots

- card(orange, ⚖️): Can an Agent Govern Agents? — Minh vs Seong su
  - Minh (lone Iron Man): delegate governance to a **top Reviewer Agent** with structured voting/scoring — fast and objective
  - Seong su's counter: today's agents **follow the user's direction**; they don't independently challenge intent
  - A Reviewer Agent can rank options, but goal-setting and the final call stay human

- card(purple, 🧭): Audit the Designers — Rustam
  - Human standards of right/wrong are not fixed — they evolve across generations and cultures
  - So oversight must examine **the intentions and assumptions behind the system**, not merely its outputs
  - Is there an "SI unit" for truth? Probably not — so **governance itself must be continuously re-evaluated**, never frozen

- highlight-quote: "Our responsibility is not to assume that humans are always right and AI must simply follow us, but to create a system where both human decisions and AI-generated conclusions can be questioned." — Rustam

=====

## Slide: Connection to Today
- type: cards
- title: How This Connects to **Today's Practice**
- subtitle: The approval gate IS where the architectures meet code

- card(blue, 🛂): Jemal's Escalation Routing, In Three Buttons
  - **Approve**: a minor/routine call → let the agents proceed
  - **Reject**: a real data/method disagreement → the named human decides, with both sides in view
  - **Stop**: irreversibility kicking in → halt cleanly
  - Your 3 buttons are a tiny instance of the class's routing pattern

- card(orange, 🧭): Rustam's Audit, In the Audit Log
  - The log records YOUR decisions too — not just the agents'
  - "I rejected the same kind of critique 5 times this week" → time to question your own rubric, or update the Reviewer's prompt
  - Auditing the designer's assumptions, made concrete

- card(red, ⏸️): Khine's Critical Checkpoints, In the Stop Button
  - Check the critical steps, not every step — the gate sits only where it matters
  - For irreversible actions (publishing, sending), put approval BEFORE the action, not after
  - The stop button preserves state, so a conservative halt costs nothing

=====

## Slide: Course Reflection
- type: cards
- title: Looking Back — **What Changed?**

- card(blue, 📅): Where You Started (Week 1)
  - "What is agentic AI? How is it different from ChatGPT?"
  - Mostly conceptual; you'd never built one

- card(green, 🛠️): Where You Are Now (Week 14)
  - You can build: RAG systems, multi-agent teams, self-evaluating pipelines, HITL gates
  - You can DEBATE: architectures, evaluation, leadership, oversight tradeoffs
  - You have working code you wrote yourself across 14 weeks

- card(orange, 🧭): The Real Skill You Acquired
  - Not the specific code patterns (those will be obsolete in 18 months)
  - But the **disposition**: decompose tasks, measure quality, design tradeoffs, place humans where they matter
  - And the **vocabulary** to discuss these systems with rigor

- highlight-quote: "The patterns will change. The way of thinking won't."

=====

## Slide: Path Forward
- type: cards
- title: **Path Forward** — Where to Go Next

- card(blue, 🎓): If You Want to Go Deeper
  - **Anthropic's Building Effective Agents** — the most practical overview in the field
  - **MCP (Model Context Protocol)** — connect agents to external tools cleanly
  - **Agent Skills** — reusable, shareable agent capabilities

- card(green, 🔬): For Your Research
  - Take ONE pattern from the course → apply to ONE recurring task in your lab
  - Add an approval gate at the riskiest step
  - Measure: did it actually save time AND maintain quality?

- card(orange, 👥): Keep the Discussion Going
  - The level of dialogue you reached in Weeks 11-13 is the goal — keep it up
  - Find or build a small community to debate architectural decisions
  - The patterns you've learned are starting points, not destinations

- card(red, ⚠️): The Trap to Avoid
  - "I'll wait until the perfect framework / model / tool exists"
  - The framework you build for YOUR problem will always beat the generic one
  - Start small. Ship something. Iterate.

=====

## Slide: Discussion Questions
- type: card-single
- title: 🗣️ **Week 14 Discussion Questions** (UST LMS)

> Visit: **UST LMS → Class → Discussion**

1. After building today's approval gate, **where in your own midterm/capstone project** would you add an approval step — and where would adding one be approval theater? Be specific about the boundary.
2. Looking back at the **whole semester**, which week's pattern do you think you'll actually USE in your research, and which one was interesting but you won't reach for? Honest reflection — no wrong answers.

=====

## Slide: Recommended Resources
- type: card-single
- title: Where to Go Next

HITL & Audit
> 📚 [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
> 📚 [LangGraph — Human-in-the-Loop Workflows](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
> 📄 [Constitutional AI — Self-Critique with Human-Defined Rules (2022)](https://arxiv.org/abs/2212.08073)
&nbsp;

Production Patterns
> 📚 [Temporal — Durable Workflow Orchestration](https://temporal.io/)
> 📚 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
&nbsp;

Anthropic Free Online Courses
> 🎓 [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)
> 🎓 [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
> 🎓 [Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills)

=====

## Slide: Wrap-Up
- type: cards
- title: Wrap-Up of **Week 14**

- card(blue, 📖): Lecture
  - Autonomy spectrum (manual ↔ auto); three checkpoint types (approval / review / intervention); stop buttons need checkpoint-aware + state-preserving + auditable design; audit log captures what / when / by whom / decision

- card(green, 💻): Practice
  - Built a **human approval gate** (HITL: Approve / Reject / Stop with a note channel) plus an **on-the-loop mode** (HOTL: auto-approve + rollback); audit log records every event in JSONL

- card(orange, 🗣️): Discussion
  - Week 13 (8 responses): the routing pattern (routine → agents, conflicts → a named human with evidence, critical steps checked); conflict as diagnostic signal (Jemal), Reviewer-Agent governance vs human final call (Minh vs Seong su), audit the designers (Rustam); today's three-button gate is a tiny instance of these frameworks

**Next week:** Your tools stop being yours alone — **MCP**: one open standard so the agent you built plugs into everyone else's, and the trust question that comes with it.
