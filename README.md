# Negotiate, Then Solve

**Flarre AI Innovation Challenge 2026: proposal and working code**

> **What if AI could negotiate for you, and never promise something impossible?**
>
> Let a deterministic solver come up with the options. Let the language model do the talking. A person approves.

📊 **Proposal deck:** [PowerPoint](proposal/Negotiate-Then-Solve_Flarre-AI-Hackathon-2026.pptx) · [PDF](proposal/Negotiate-Then-Solve_Flarre-AI-Hackathon-2026.pdf)

---

## 1. The problem

A college timetable (about 200 classes, 30 teachers, 20 rooms) is built once, then **changes every week**.
Requests arrive as plain messages: *"I can't take my Tuesday lab. Can we move it?"* Moving one class can
knock over others, and when two requests clash, someone has to give way.

There are two obvious fixes, and both fail:

| Approach | What happens | Measured |
|---|---|---|
| **Just ask an LLM** | Reads the message well, but nothing checks the rules | only **20%** of its timetables were valid |
| **Just use a solver** | Always obeys the rules, but forces a change without asking anyone | only **10%** of its forced fixes were acceptable |

**Why?** An LLM is *probabilistic*: it predicts likely words. That's great for conversation and risky for
rules. Asked to suggest options for a clash, **about half (51%) of its options were impossible.**

## 2. The idea: flip the roles

The common design today is *generate, then check*: the LLM invents options and a solver filters out the bad
ones. This project flips it:

1. **The solver invents.** When a request can't fit, a CP-SAT solver (Google OR-Tools) finds the smallest
   set of facts that clash (MUS) and lists every smallest way out (MCS). Every option is **proven** to work.
2. **The AI negotiates.** A small fine-tuned LLM explains the clash in plain words, asks the right person,
   and reads the reply. It can **only** offer options the solver proved.
3. **A person approves.** The office sees a before/after view and publishes. Nothing changes without a human yes.

A **concession ledger** keeps it fair: the more often someone has given way, the less likely they are to be
asked next time.

> **The solver decides what is possible. The AI decides how to say it.**

## 3. How it was tested (the baselines)

180 tests: 60 planted clashes × 3 runs, with simulated people who have hidden flexibility. Every system
gets the same clashes.

| System | What it does | Why it's in the test |
|---|---|---|
| B1 · LLM only | The AI rewrites the timetable directly | What a plain chatbot does |
| B2 · Solver only | The solver forces the cheapest fix, asks nobody | What pure optimisation does |
| B3 · LLM invents | The AI invents options, unchecked | How often invented options are impossible |
| B4 · LLM invents + solver filters | Generate, then check, then negotiate | **The strongest rival**: today's popular design |
| **Ours · solver invents** | The solver lists every proven fix; the AI only negotiates | Differs from B4 in exactly one thing: who invents the options |
| Oracle | Knows everyone's hidden flexibility | The ceiling, not a real system |

## 4. Results

| | B1 | B2 | B3 | B4 | **Ours** |
|---|---|---|---|---|---|
| Best outcome reached | 0% | 31.7% | 83.3%* | 75.6% | **89.4%** |
| Agreement (when possible) | – | – | 66.7% | 51.1% | **78.9%** |
| Sent up to a human | – | – | – | 56.1% | **42.2%** (floor 31.7%) |
| Gap to best repair | – | 0.131 | 0.443 | 0.628 | **0.041** (15× closer) |
| Impossible offers | – | – | 51% | filtered | **0** |

\*B3 scores well only because it ignores validity: half its offers are impossible.
Ours vs B4 is statistically significant (McNemar p = 4.6×10⁻⁶).

**Also:**
- **Fairness:** the ledger cut the unfairness (Gini) of who gives way from **0.34 to 0.13** (p = 0.002), with every clash still resolved.
- **Privacy:** messages built from solver facts leaked **0** private reasons vs **12** for free-text AI messages.
- **Small and local:** a 4B open model (Qwen3.5 + LoRA) reads requests exactly right **97.8%** of the time (prompted large cloud model: 92.4%), 6× faster.
- **Policy answers (RAG):** **80%** correct vs 20% without retrieval; never cited a rule that doesn't exist.
- **Safety:** with the model forced to obey every injected instruction, code checks still handled **98%** of 50 attacks safely.

## 5. Why it matters for insurance

Anywhere an AI must offer choices inside hard rules, the same pattern applies:

| Use case | The solver / rules engine lists | The AI negotiates |
|---|---|---|
| **Claims settlement** | every settlement allowed by coverage, deductible, limits and state rules | explains the gap, offers only allowed options, records the agreement |
| **Policy change requests** | valid combinations under underwriting and rating rules | walks the customer through trade-offs; no quote underwriting would reject |
| **Adjuster & repair scheduling** | feasible slots from calendars, regions and service deadlines | negotiates with customer, shop and adjuster, fairly |

## 6. The working system

| Teacher's view: ask in plain words | Office view: every step, before/after |
|---|---|
| ![Assistant](proposal/screenshots/assistant.png) | ![Request published](proposal/screenshots/request-published.png) |

More screenshots in [`proposal/screenshots/`](proposal/screenshots/).

The repository has two complete versions:

| Folder | Approach |
|---|---|
| [`pipeline/`](pipeline/) | **Fixed pipeline**: read into typed intents → policy check (RAG) → CP-SAT repair → grounded negotiation → human approval |
| [`agentic/`](agentic/) | **Tool-calling agent**: one LLM loop with 29 typed tools (look up, draft, check with the solver, ask, negotiate, submit); only `submit` changes anything, and only after the solver says yes |

**Stack:** Python · FastAPI · React + TypeScript + Tailwind · CP-SAT (Google OR-Tools) · Qwen3.5 with LoRA
adapters on llama.cpp · hybrid retrieval (RAG) · pytest.

## 7. Running it

Requires Python 3.11+, [uv](https://docs.astral.sh/uv/) and Node.js. Run inside `pipeline/` or `agentic/`:

```sh
uv sync                              # install dependencies
uv run pytest -m "not slow"          # fast tests (< 1 min)
uv run python -m evaluation.demo     # generate a department, solve it, run a lab-clash scenario
uv run nts-web                       # web app on http://127.0.0.1:8000 (offline parser, no model needed)
uv run nts-web --parser local        # with the fine-tuned model behind llama-server
uv run nts-web --parser gemini       # with Gemini (GEMINI_API_KEY in .env)
```

Each folder's own README covers local model serving, API keys and every evaluation script.

## 8. Next steps

1. **Pilot** with real requests from real staff; measure agreement and time saved.
2. **Wider options:** in 8 of 19 misses the acceptable fix wasn't among the 5 cheapest offered.
3. **Insurance proof of concept:** claims settlement with policy and regulation rules as constraints.
4. **Platform:** a reusable "solver + negotiator" agent: any rulebook in, proven options out.
