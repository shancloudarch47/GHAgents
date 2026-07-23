# Facilitator guide — Building with Agentic GitHub Copilot (full-day workshop)

This guide walks you through executing the workshop deck end to end: what to do before the day, how to run each module and lab, and how to close it out. Times assume a 9:00 AM start; shift the whole schedule if your start time differs.

---

## 1. Four weeks before

- **Confirm the audience and headcount.** Ideal group size is 8–20 — small enough that you can circulate during labs, large enough for good discussion. Above 20, plan for co-facilitators or breakout tables of 4–5.
- **Confirm prerequisites with every participant:**
  - A GitHub account with Copilot access (Business or Enterprise tier, since MCP registry/allow-list features in Module 2 require org-level admin visibility)
  - A personal or team sandbox repository they're free to break
  - Local dev environment or Codespaces access — decide which and standardize on it
- **Decide who has admin rights.** Modules 2 and 7 reference org/enterprise-level settings (MCP registries, allow lists, autonomy policy). If most participants won't have admin access, plan to demo those steps yourself rather than have everyone configure them live — call this out explicitly in your prep so it doesn't stall a lab.
- **Book the room and tech:**
  - Reliable wifi that can handle the group running Copilot simultaneously
  - A projector/screen and a way to share your terminal or IDE, not just slides
  - Power outlets — an 8-hour day will drain laptops

## 2. One week before

- **Send participants a setup email** with:
  - Confirmation of Copilot access and sandbox repo
  - A request to install/update their IDE (VS Code recommended) and the Copilot extension before the day
  - A short "come with one small task idea" prompt — e.g. a docs fix, a small refactor, a test they've been meaning to add — so their lab work feels real rather than contrived
- **Prepare your own demo repo.** Build it with:
  - A few files simple enough to explain in 30 seconds, but real enough to be interesting (a small service, a docs site, or a CLI tool works well)
  - At least one sample MCP server you can connect to live for Module 2 (a public sample server is fine for demo purposes)
  - A CI workflow file already stubbed out for Module 3, so you're not writing YAML live in front of the room
- **Do a full dry run.** Time yourself on each module and lab — the schedule in the deck is a target, not a guarantee, and you'll want to know where you personally run long.

## 3. Day before

- **Re-verify your demo repo and MCP server connection work.** External services change; don't assume yesterday's test still holds.
- **Print or pin the agenda** somewhere visible in the room (or a shared doc link) so participants can self-orient without asking "what's next" all day.
- **Prep a parking lot doc** (a shared doc or physical whiteboard) for questions that come up but would derail the timeline — commit to addressing it at the end of the relevant module or at day's end.

## 4. Morning of — arrive 30–45 minutes early

- Get into the room, test the projector/screen share, and connect to wifi before anyone arrives.
- Open your demo repo and IDE so you're not fumbling with windows during Module 1.
- Put the agenda slide up as people walk in — it does the "what is this" work for you.

---

## 5. Running each block

For each module below: **open** = how to start the segment, **deliver** = what to actually do while presenting, **lab** = how to facilitate the hands-on portion, **close** = how to transition out.

### 09:00 – Welcome & objectives (15 min)

- **Open:** Introduce yourself, state the one-sentence goal: "by 5pm you'll have built, evaluated, and governed a working agentic workflow." Don't over-explain — this slide sets tone, not content.
- **Deliver:** Walk the objectives slide top to bottom. Ask for a show of hands on experience level (never used Copilot / use it daily / already building agents) — this tells you how much you can compress Module 1.
- **Close:** Point to the agenda slide, note break/lunch times explicitly so people can plan.

### 09:15 – Module 1: Foundations (30 min)

- **Deliver:** Lead with the "agent vs autocomplete" distinction using a live example if possible — show a normal Copilot completion, then show an agent planning multiple steps before acting. The contrast is the whole point of this module; don't just talk about it, show it.
- Walk through the plan/reasoning/action boundary slide slowly — this is the concept participants most often get wrong later (they let an agent act before reviewing its plan). Consider pausing here for one clarifying question from the room before moving on.
- **Close:** Frame Lab 1 concretely: "you're about to build the simplest possible version of what I just showed you."

### 09:45 – Lab 1: Your first custom agent (20 min)

- **Lab kickoff (2 min):** Restate the objective and deliverable from the lab slide out loud — people skim slides, they don't always read them.
- **Circulate (15 min):** Walk the room. Common issues to watch for:
  - Participants giving the agent too many tools out of the gate — redirect them back to "read-only first"
  - Confusion about where custom agent definitions live — have your own working example ready to show on request
- **Debrief (3 min):** Ask one or two participants to share their agent's plan output. Point out anything under-specified as a teaching moment — this reinforces the "validate before approving" idea from Module 1.

### 10:05 – Break (10 min)

- Use this time to check in with anyone who fell behind in Lab 1 — better to catch it now than have it compound in Module 2.

### 10:15 – Module 2: Tool use & MCP servers (30 min)

- **Deliver:** Live-demo connecting your prepared MCP server to an agent. This is the highest-value live demo in the day — MCP setup is the part people most often get stuck on unassisted.
- When you reach the registry/allow-list content, be upfront if most of the room lacks admin access: "you likely can't configure this yourself today — here's what it looks like, and here's who in your org can turn it on."
- **Close:** Preview Lab 2 and explicitly flag the admin-access caveat again before releasing the room.

### 10:45 – Lab 2: Wire up an MCP server (20 min)

- **Circulate:** This lab has the highest chance of external-dependency failures (a demo MCP server being flaky, network restrictions). Have a fallback: a second sample server, or let pairs share one working connection if individual setup stalls.
- **Debrief:** Ask what allow-list behavior people observed when they tried an unlisted server — this is worth a full-group callout since it's Module 2's core safety concept.

### 11:05 – Module 3: Environment integration & safe execution (30 min)

- **Deliver:** Show your stubbed CI workflow file and walk through triggering an agent from it live, if your setup allows. If a live CI run is too slow for the room (some take minutes), narrate a pre-recorded or previously-completed run instead and keep the live demo for something faster.
- Spend real time on the error-handling slide — ask the room "what's the worst thing that could go wrong if this agent ran unsupervised overnight?" This usually surfaces the exact anti-patterns the guardrails module addresses later, which is useful foreshadowing.
- **Close:** Note that Lab 3 is the most technically involved lab of the morning — give people the full 20 minutes and don't rush the debrief.

### 11:35 – Lab 3: Autonomous PR from a CI workflow (20 min)

- **Circulate:** Expect CI/YAML syntax issues to eat time here. Have your working workflow file ready to share as a reference, not just a demo.
- **Debrief:** Have one participant share their PR on screen. Ask the room to critique it as if reviewing a real PR — this primes the evaluation thinking in Module 5.

### 11:55 – Lunch (60 min)

- Post the afternoon agenda visibly so people return on time.
- If you noticed common struggles during the morning labs, jot them down now — you can address a pattern briefly at the top of the afternoon rather than repeating individual corrections.

### 12:55 – Module 4: Memory & state management (30 min)

- **Deliver:** This module is more conceptual than the morning's — bring it back to something concrete quickly. A short story of an agent losing context mid-task (real or illustrative) lands better than the abstract definitions alone.
- Use the memory-strategy slide to poll the room: "which of your Lab 1–3 agents would benefit from long-term vs short-term memory?" — ties new content back to their own work.
- **Close:** Frame Lab 4 as a deliberate "break it, then fix it" exercise — set the expectation that seeing bad behavior is the point.

### 13:25 – Lab 4: Scope and prune agent memory (20 min)

- **Circulate:** The "before" run (unscoped memory) sometimes doesn't visibly drift in a short lab window — if a participant's before/after looks identical, help them push the noisy instruction further or extend the task by one more step.
- **Debrief:** Ask for one clear before/after contrast from the room — concrete examples of drift are more convincing than the slide content alone.

### 13:45 – Module 5: Evaluation, error analysis & tuning (30 min)

- **Deliver:** Reuse an artifact from earlier in the day (a Lab 3 PR or a Lab 1 plan) as your running example for defining evaluation criteria — this avoids inventing a new example from scratch and reinforces continuity across the day.
- On the root-cause slide, explicitly separate the three failure categories with an example of each from your own experience — this is the slide people reference most when troubleshooting agents after the workshop.
- **Close:** Tell participants they'll evaluate their own earlier work in the lab, not a new task — this should reduce setup time and let them focus on the evaluation thinking itself.

### 14:15 – Lab 5: Build an evaluation signal (20 min)

- **Circulate:** Watch for participants over-engineering the evaluation script — nudge toward "a 3-line checklist is fine" if people are stuck trying to build something elaborate.
- **Debrief:** Ask for one tuning change someone identified — write a few on the shared parking-lot doc as a running list for the day's takeaways.

### 14:35 – Break (10 min)

### 14:45 – Module 6: Multi-agent orchestration (30 min)

- **Deliver:** This is often the most exciting module — lead with a live or recorded example of parallel agents completing independent work items, since the "aha" here is visual (watching tasks complete concurrently) more than conceptual.
- Be direct about maturity: multi-agent tooling is evolving quickly, so frame this as "here's the current pattern" rather than a fixed standard.
- **Close:** Emphasize the file-boundary requirement for Lab 6 — picking a bad (non-parallelizable) task is the most common way this lab goes sideways.

### 15:15 – Lab 6: Run a parallel multi-agent task (20 min)

- **Circulate:** Help participants choose good task decompositions before they start — five minutes of task selection guidance saves fifteen minutes of confusion later.
- **Debrief:** Ask specifically about conflicts or duplicated effort — this sets up Module 7's risk-classification thinking.

### 15:35 – Module 7: Guardrails & accountability (30 min)

- **Deliver:** Bring back the "worst thing that could go wrong" answers from Module 3 and the conflict examples from Module 6 — show how autonomy levels and guardrails directly address the failure modes the room already identified themselves.
- Keep the HITL slide grounded in participants' own agents from today rather than abstract policy language.
- **Close:** Frame Lab 7 as the day's synthesis — they're not learning a new tool, they're writing down judgment calls about everything they built.

### 16:05 – Lab 7: Configure an autonomy policy (20 min)

- **Circulate:** This lab is a writing exercise more than a technical one — participants may finish faster than earlier labs. Have a stretch question ready: "would your policy survive a new hire misreading it?"
- **Debrief:** Ask one or two participants to read their high-risk-action line aloud — this is often the most memorable moment of the day.

### 16:25 – Recap, resources & Q&A (35 min)

- **Deliver:** Walk the recap slide module by module, but let it move quickly — this is a memory-jog, not new teaching.
- Open the parking lot doc and address anything deferred earlier.
- Point to the resources slide and be explicit about the one next step you want people to take this week (the closing slide's suggestion: "start every new agent read-only").
- **Close:** Thank the room, confirm how follow-up questions should reach you, and end on time — running over at 5pm costs more goodwill than any single extra slide is worth.

---

## 6. Troubleshooting quick reference

| Symptom | Likely cause | Fix during the workshop |
|---|---|---|
| Agent won't use the MCP tool | Allow-list set to registry-only and server isn't registered | Switch to "allow all" for the exercise, or use your pre-verified fallback server |
| Participant has no admin access for Module 2/7 settings | Standard for most seats | Demo it yourself; have them follow along conceptually rather than hands-on |
| CI-triggered agent run is too slow to demo live | Runner queue time, workflow complexity | Use a pre-recorded run or narrate a completed one; don't burn lab time waiting |
| Lab 4 "before" run doesn't show visible drift | Task too short to surface drift | Extend the task by one more step or make the noisy instruction more disruptive |
| Multi-agent lab produces conflicts constantly | Task wasn't actually file-boundary-clean | Help the participant pick a smaller, cleaner decomposition rather than debugging the conflict itself |

## 7. After the workshop

- Send participants the slide deck and a link to the resources slide's docs within 24 hours, while the day is fresh.
- Collect quick feedback (a 3-question form: what to keep, what to cut, what was missing) — full-day workshops compress fast in a re-run, and you'll want data on where.
- If several participants hit the same admin-access wall in Modules 2 or 7, flag that to their platform/admin team directly — it's a signal the org needs to configure MCP registries and autonomy policy centrally before the next cohort.
