# Decision Brief Reviewer

Stress-tests a product or policy decision brief from independent perspectives, then synthesizes key risks and recommendations.

> **Principles:** Prevent groupthink · Preserve disagreements  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~4 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/dcx/ams-empty-upload-spike/main/README.md
Topic: [paste or attach topic below]
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.org/builder/?repo=dcx%2Fams-empty-upload-spike&ref=main)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `36c64d87363e`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Topic** *(required)* — supplied by the user prompt. Shared with every step.

### Step 1 · Review from 3 angles *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed input:** **Topic** *(system input)*
- **Task:** Read the decision brief carefully and write a concise, concrete critique from your assigned perspective. Identify top 2 blind spots, untested assumptions, and what evidence would change the decision.
- **Per-agent angles:**
  1. Skeptical CFO (unit economics, downside risk, hidden costs)
  2. End-user advocate (adoption friction, UX/trust gaps, edge cases)
  3. Execution lead (operational bottlenecks, dependencies, timeline realism)
- **Output artifact:** `Independent takes`

### Step 2 · Synthesize risk memo *(Combine)*
- **How to run:** 1 fresh subagent integrating all listed upstream outputs into one coherent result — deduplicate overlaps while preserving genuine disagreements and open tensions instead of averaging them away.
- **Allowed inputs (pass only these):**
  - `Independent takes` *(from Step 1 · Review from 3 angles)*
  - **Topic** *(system input)*
- **Task:** Merge the three independent critiques into a 1-page executive review memo: (1) Consensus blockers, (2) Key disagreements across CFO/User/Execution perspectives, (3) Concrete pre-launch checks required.
- **Output artifact:** `Synthesis`

### Final response
Present the **Synthesis** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.
