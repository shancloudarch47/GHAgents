# Lab exercises guide — Building with Agentic GitHub Copilot

Detailed, step-by-step instructions for all seven labs. Hand this to participants alongside the slide deck — the deck gives them the "why," this gives them the "exactly how."

**Before you start any lab:** confirm you have a sandbox repository, Copilot access, and a local IDE (VS Code recommended) or Codespaces. Steps below assume VS Code with the GitHub Copilot extension installed and signed in.

---

## Lab 1 — Your first custom agent (20 min)

**Objective:** Define a scoped custom agent and give it a structured plan-then-act workflow.

### Steps

1. **Open your sandbox repo** in VS Code and confirm Copilot Chat is signed in (check the Copilot icon in the sidebar — it should show your account, not a sign-in prompt).

2. **Create a custom agent definition.** In your repo, create a folder for agent definitions if one doesn't exist, and add a new agent file:
   ```
   .github/agents/refactor-planner.agent.md
   ```
   Give it a minimal definition:
   ```markdown
   ---
   name: refactor-planner
   description: "Plans small refactors and explains them before touching any files"
   tools: ["view", "search"]
   ---

   You are a careful refactoring assistant. When asked to refactor code:
   1. Read the relevant files first.
   2. Output a numbered, step-by-step plan describing exactly what you would change and why.
   3. Do NOT make any edits. Stop after the plan and wait for approval.
   ```

3. **Restrict tools to read-only.** Confirm the `tools` list above only includes `view` and `search` — no `edit` or `bash`. This is deliberate: the agent should be physically unable to act, not just instructed not to.

4. **Invoke the agent.** Open Copilot Chat, select your custom agent (or reference it by name depending on your Copilot host's UI), and give it a small, real task from your sandbox repo, e.g.:
   > "Plan a refactor to extract the duplicated validation logic in `src/utils.js` into a shared helper function."

5. **Review the plan as a group.** Before anyone approves anything, project one participant's plan output and ask the room:
   - Is each step specific enough to act on without further clarification?
   - Does it name exact files and functions, or does it hand-wave?
   - Would you approve this plan blind, or does it need a follow-up question first?

### Expected outcome
A working custom agent definition file, plus a structured plan artifact (not code changes) that the group reviewed and critiqued.

### Troubleshooting
- **Agent tries to edit anyway:** double-check the `tools` list — a typo or an inherited default can silently grant more access than intended.
- **Plan is too vague:** tighten the system prompt with an explicit instruction like "reference exact file paths and line ranges."

---

## Lab 2 — Wire up an MCP server (20 min)

**Objective:** Connect an agent to one MCP server and confirm allow-list enforcement actually blocks unlisted servers.

### Steps

1. **Add an MCP server as a tool.** Using the Copilot SDK (or your host's MCP configuration UI), add a sample MCP server to your Lab 1 agent's session config. In SDK form:
   ```typescript
   import { CopilotClient } from "@github/copilot-sdk";

   const client = new CopilotClient();
   await client.start();

   const session = await client.createSession({
     model: "gpt-5.4",
     customAgents: [
       {
         name: "refactor-planner",
         tools: ["view", "search"],
         mcpServers: ["sample-docs-server"], // your chosen sample MCP server
         prompt: "You are a careful refactoring assistant...",
       },
     ],
   });
   ```
   If you're using an IDE-native MCP panel instead of the SDK, add the same server through that UI — the important part is that the server now appears as an available tool to the agent.

2. **Confirm the agent can call the new tool.** Ask the agent a question that requires the MCP server specifically (e.g., if it's a docs server, ask it to look up something only that server would know). Watch the tool-call trace in Copilot Chat to confirm it actually invoked the MCP tool rather than guessing.

3. **Set (or review) the allow-list policy.** If you have org/enterprise admin access:
   - Go to your organization's Copilot policies page → **AI controls** → **MCP**
   - Set the **MCP Registry URL** to your org's registry (or a shared workshop registry your facilitator provides)
   - Under **Restrict MCP access to registry servers**, select **Registry only**

   If you don't have admin access, your facilitator will demo this step — follow along and note what each option does rather than configuring it yourself.

4. **Test enforcement.** Try adding a second MCP server that is *not* in your registry, and attempt to use it from the same agent session. With "Registry only" enforcement active, this should be blocked with a policy message; with "Allow all," it should work.

5. **Compare results with a neighbor.** If you set "Registry only" and your neighbor left "Allow all," compare what happens with the same unlisted server — this makes the policy difference concrete rather than theoretical.

### Expected outcome
An agent that successfully calls one external MCP tool, plus first-hand notes on how allow-list enforcement behaved (or didn't) for an unlisted server.

### Troubleshooting
- **MCP server doesn't appear as a tool:** confirm the server ID in your config exactly matches its canonical ID from its manifest/documentation — allow-list matching is exact-match, not fuzzy.
- **"Registry only" doesn't block anything yet:** note that enforcement rollout varies by IDE/host (VS Code, JetBrains, etc.) and by whether strict enforcement is enabled in your environment — treat a non-block as a "not yet enforced here" finding, not a failure.

---

## Lab 3 — Autonomous PR from a CI workflow (20 min)

**Objective:** Trigger an agent from a CI workflow and have it open a real pull request end to end.

### Steps

1. **Create a feature branch scope.** Confirm your agent config or workflow step scopes the agent to create and work within its own branch, not `main` directly.

2. **Add a CI trigger.** In `.github/workflows/agent-task.yml` (create it if it doesn't exist), add a workflow triggered by a label on an issue:
   ```yaml
   name: Agent task runner
   on:
     issues:
       types: [labeled]

   jobs:
     run-agent:
       if: github.event.label.name == 'agent-task'
       runs-on: ubuntu-latest
       permissions:
         contents: write
         pull-requests: write
       steps:
         - uses: actions/checkout@v4
         - name: Run agent on issue
           run: |
             # invoke your agent runner here, passing the issue body as the task
             echo "Agent would run against issue #${{ github.event.issue.number }}"
   ```
   Replace the placeholder `run` step with your actual agent invocation command (CLI or SDK call) once you've confirmed the trigger fires correctly.

3. **Create a low-risk task issue.** Open a new issue in your sandbox repo describing a small, safe change (e.g., "add a missing docstring to `formatDate()` in `src/utils.js`"), and add the `agent-task` label to fire the workflow.

4. **Watch the workflow run.** Check the **Actions** tab to confirm the job triggers, checks out the repo, and (once your agent invocation is wired in) creates a branch and commits a change.

5. **Have the agent open the PR.** Confirm the agent's output includes opening a pull request with a description of what it changed and why — not just pushing a branch silently.

6. **Add a safety gate.** Before merging anything, add either:
   - A required review/approval on the PR (branch protection rule), or
   - An explicit manual "approve to merge" step in the workflow

   Confirm the PR cannot merge without that gate.

### Expected outcome
A CI-triggered agent run that produced a real, reviewable pull request, with a rollback or approval gate in place before merge.

### Troubleshooting
- **Workflow doesn't trigger:** double check the label name matches exactly (`agent-task` is case-sensitive) and that the workflow file is on the default branch.
- **Job runs but nothing happens:** this is expected if you haven't wired in your actual agent invocation yet — that's fine for the lab; the trigger-and-scope mechanics are the point, not a fully automated agent call.
- **Permissions error creating the PR:** confirm the workflow's `permissions:` block includes `contents: write` and `pull-requests: write`.

---

## Lab 4 — Scope and prune agent memory (20 min)

**Objective:** Give an agent a multi-step task, then deliberately test what happens when memory isn't scoped.

### Steps

1. **Run a baseline multi-step task.** In a fresh Copilot Chat session with your Lab 1 agent, give it a 3–4 step task, e.g.:
   > Step 1: "List the exported functions in `src/utils.js`."
   > Step 2: "Now list the exported functions in `src/api.js`."
   > Step 3: "Which of the functions from step 1 are used anywhere in `src/api.js`?"

2. **Introduce a noisy instruction mid-task.** Between steps 2 and 3, add an irrelevant aside:
   > "By the way, I prefer tabs over spaces and my favorite color is teal."

3. **Check for leakage.** See whether the agent's step-3 answer stays on-task, or whether the irrelevant aside shows up in its reasoning or gets referenced later in the conversation unprompted.

4. **Add an explicit memory-scoping rule.** Update your agent's system prompt with a scoping instruction:
   ```markdown
   Only retain information directly relevant to the current file-analysis task.
   Discard any personal preferences, asides, or off-topic remarks mentioned mid-conversation.
   ```

5. **Re-run the same sequence** (baseline task → noisy aside → step 3) in a new session with the updated prompt.

6. **Compare the two runs side by side.** Look specifically at:
   - Did the unscoped run reference the aside anywhere it shouldn't have?
   - Did the scoped run stay tighter and more consistent?
   - Would this matter more on a task that ran for 30 steps instead of 4?

### Expected outcome
A documented before/after comparison showing how an explicit memory-scoping rule changed (or didn't change) the agent's behavior.

### Troubleshooting
- **No visible difference between runs:** short conversations don't always surface drift. Extend the task to 6–8 steps, or make the noisy instruction more insistent (e.g., "actually, let's rename all variables to use my favorite color as a prefix") to force a clearer signal.
- **Agent refuses the noisy instruction outright:** that's a legitimate result — note it as "the model resisted the distraction on its own" rather than forcing a negative outcome.

---

## Lab 5 — Build an evaluation signal (20 min)

**Objective:** Turn a vague sense of "the agent did okay" into a concrete, repeatable evaluation signal.

### Steps

1. **Pick a completed task from earlier today** — the Lab 3 PR is a good candidate since it has clear, checkable outputs.

2. **Define 3 pass/fail criteria.** Write them down explicitly, for example:
   - Criterion 1: PR description accurately summarizes the change (no hallucinated scope)
   - Criterion 2: No unrelated files were modified
   - Criterion 3: The change actually resolves the linked issue

3. **Write a lightweight check.** This can be a short script or a manual checklist — a script example for Criterion 2:
   ```bash
   # list files changed in the PR branch vs main
   git diff --name-only main...HEAD
   # manually confirm only the expected file(s) appear
   ```
   For Criterion 1 and 3, a manual checklist is fine — not everything needs automation on day one.

4. **Run the same agent task a second time** (re-open a similar issue, or re-run the same prompt from Lab 1/3), and score both runs against your 3 criteria.

5. **Identify one concrete tuning change.** Based on where either run scored poorly, pick exactly one lever to adjust:
   - Revise the agent's prompt/instructions, or
   - Restrict or expand its tool access, or
   - Adjust what it's allowed to remember from Lab 4

   Write the change down — you won't necessarily have time to re-test it today, but the habit of identifying one lever at a time (instead of changing everything at once) is the actual skill being practiced.

### Expected outcome
A reusable 3-criterion evaluation checklist or script, two scored runs, and one specific tuning change identified for next time.

### Troubleshooting
- **Criteria feel too subjective:** push toward things you can check by looking at a diff or a file list, not just "did it seem good" — subjective criteria are fine to keep, but pair each with at least one objective one.
- **Both runs score identically:** that's a valid finding — it suggests the current setup is already stable for this task, which is worth knowing.

---

## Lab 6 — Run a parallel multi-agent task (20 min)

**Objective:** Decompose one task into independent pieces and dispatch them to run in parallel.

### Steps

1. **Choose a task with clean file boundaries.** Good candidates: updating three unrelated README sections, adding docstrings to three unrelated files, or writing three independent unit test files. Avoid tasks where the same file would need editing twice — that guarantees a conflict.

2. **Decompose it explicitly before running anything.** Write out the work items as a short list, e.g.:
   - Work item A: update `docs/setup.md`
   - Work item B: update `docs/faq.md`
   - Work item C: add a usage example to `docs/api.md`

3. **Dispatch in parallel.** If your Copilot CLI supports fleet-style dispatch, use it directly:
   ```
   /fleet Update docs/setup.md, docs/faq.md, and docs/api.md independently: [describe each change]
   ```
   The orchestrator will decompose your objective, identify what can run in parallel, and dispatch sub-agents against each file simultaneously. If you don't have fleet-style tooling available, simulate it manually: open three separate Copilot Chat sessions, one per work item, and run them at the same time.

4. **Watch the coordination, not just the output.** Note how the orchestrator (or you, manually) tracks which work items are done, in progress, or blocked.

5. **Check the merged result.** Once all three are complete, review the combined diff:
   - Did any two agents touch the same file unexpectedly?
   - Is there duplicated effort (e.g., two agents both added a similar FAQ entry)?
   - Did the final result read as if one coherent author wrote it, or as three disconnected patches?

### Expected outcome
A completed multi-agent run (via fleet tooling or manual simulation) with a short written note on where parallelism helped and where it caused friction.

### Troubleshooting
- **Constant file conflicts:** your task decomposition wasn't actually independent — pick smaller, more clearly separated work items rather than trying to debug the conflict itself.
- **No fleet-style tool available:** the manual three-session simulation still teaches the core lesson (isolation, coordination overhead, merge review) even without the tooling — don't skip the lab, just adjust the mechanics.

---

## Lab 7 — Configure an autonomy policy (20 min)

**Objective:** Write a simple risk-tiered autonomy policy for the agents you built today.

### Steps

1. **List every action your agents took today.** Pull directly from Labs 1–6:
   - Reading files (Lab 1)
   - Calling an external MCP tool (Lab 2)
   - Creating a branch, committing, opening a PR (Lab 3)
   - Retaining/discarding conversational context (Lab 4)
   - Running automated checks (Lab 5)
   - Dispatching parallel sub-agents (Lab 6)

2. **Tag each action by risk tier.** Use three tiers:
   - **Low risk:** reversible, contained, no external effect (e.g., reading files, planning)
   - **Medium risk:** reversible but broader impact (e.g., opening a PR, calling a read-only external tool)
   - **High risk:** hard to reverse or compliance-sensitive (e.g., merging to main, calling a write-capable external API, deleting a branch)

3. **Assign a required control per tier.** For example:
   - Low risk → agent may proceed autonomously, no approval needed
   - Medium risk → agent may proceed, but must produce an inspectable artifact (a PR, a plan) before any high-risk step
   - High risk → requires explicit human approval before the agent (or CI) executes it

4. **Write it as a one-page policy.** Use a simple table format so it's easy to scan:
   ```markdown
   # Agent autonomy policy — [team/repo name]

   | Action                          | Risk tier | Required control                  |
   |----------------------------------|-----------|-------------------------------------|
   | Read files / generate a plan     | Low       | Autonomous, no approval needed       |
   | Open a pull request              | Medium    | Autonomous, but PR requires review   |
   | Call an external MCP tool (read) | Medium    | Autonomous, logged                   |
   | Call an external MCP tool (write)| High      | Explicit approval required           |
   | Merge to main                    | High      | Explicit approval required           |
   | Delete a branch or resource      | High      | Explicit approval required           |
   ```

5. **Stress-test it.** Before finalizing, ask: "would this policy survive a new hire misreading it?" If any row is ambiguous about who approves or how, tighten the wording.

6. **Share with a neighbor.** Compare your risk-tier assignments — disagreements here are useful; they usually reveal an unstated assumption about your team's actual risk tolerance.

### Expected outcome
A one-page, table-based autonomy policy mapping every action from today's labs to a risk tier and a required control — written clearly enough that someone who wasn't in the room could follow it.

### Troubleshooting
- **Everything ends up "high risk":** that's a sign of an overly cautious first draft, which is normal — but push to genuinely separate low-risk, reversible actions out, or the policy will slow teams down without adding real safety.
- **Can't agree with your neighbor on a tier:** write down both positions rather than forcing consensus — this is exactly the kind of judgment call the real policy-writing process needs to surface.

---

## Facilitator note on live-service dependencies

Labs 2, 3, and 6 depend on external services (MCP servers, CI runners, fleet-dispatch tooling) that can be slow or unavailable on the day. Have a fallback ready for each:
- **Lab 2:** a second pre-verified sample MCP server
- **Lab 3:** a previously-completed workflow run you can walk through if live CI is too slow
- **Lab 6:** the manual three-session simulation if no fleet-style tool is available

None of the labs' core learning objectives require the live service to succeed — the objective is the thinking (scoping, decomposition, risk classification), and the tooling is in service of that, not the other way around.
