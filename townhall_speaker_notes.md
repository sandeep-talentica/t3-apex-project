# Townhall Speaker Notes: RPI Evaluator

11 slides, 10 minutes.
Be on slide 4 by 2:30, slide 7 by 5:30, and slide 10 by 9:00.

**The story in one line:** We delivered real work with AI, we learned what that takes, and RPI Evaluator came out of it.

---

## 1. Title (0:15)

"I'm Sandeep. In the next ten minutes, I'll share how my team built a small tool called RPI Evaluator. No theory, just real project work."

---

## 2. Sneak peek and agenda (0:30)

"This is the dashboard. I won't explain it yet. By slide seven, you'll know why we needed it."

"I want you to take away three things:

1. How we delivered with AI.
2. What we learned.
3. How this tool was born."

Not today: LangGraph, RAG, framework deep-dives.

---



## Part 1: How we delivered with AI



## 3. Our journey: vibe coding to SDD (1:45)

- We started like everyone: prompt, accept, repeat. It felt great on prototypes.
- On real repos, the AI did not know our conventions. We kept explaining, and it kept getting things wrong.
- So we moved to Spec-Driven Development. Write the spec first. Give the agent the repo context.
- Spec Kit built the habit. Cigna RPI (Research, Plan, Implement) became our standard.
- RPI records every run in `.flow`. Remember this for slide 6.

"Our job changed. We now design the line: specs, AI, tests, feedback, guardrails. On hard work, we steer. On clear work, we hand it over and review. The more AI writes, the more our judgment matters."

"Vibe coding isn't bad. It's fine for a prototype. It's just not fine for production healthcare code."

---



## Part 2: What we learned



## 4. The spec is the new source code (1:00)

"That's how we delivered. Here's what it taught us."

- Every generation of engineers moved one layer up.
- Nobody fixes a bug in a compiled file. You fix the source and rebuild.
- Now the spec is the source. Fix the spec, then regenerate.

"A compiler gives the same output every time. An AI agent doesn't. So the spec alone is not enough. We need verification."

"Remember that word, verification. The rest of the talk is about it."

---



## 5. What SDD gave us, and what it didn't (1:20)

- When an agent gets it wrong, we blame the model. But an agent is the model plus the harness.
- RPI is our harness: rules always loaded, checks before code, review at every phase.
- **What worked:** fewer correction loops, easier reviews, knowledge stays in the repo.
- **What hurt:**
  - AI does the first 70–80% fast. The edge cases still need someone who knows the domain.
  - Code can pass every test and still be quietly wrong.
  - Under deadline, review gets skipped first. "I've done it myself."

"Implementation got cheap. Verification didn't." *(Pause.)*

---



## 6. The question that started it all (0:40)

- Engineers asked: "Am I skipping steps?"
- Leads asked: "Which features are healthy?"
- Shield asked: "Can you prove the process was followed?"
- Code review checks the output. Nothing checked the process.

"RPI was already recording everything in `.flow`. Nobody could read it." *(Pause.)*

---



## Part 3: How RPI Evaluator was born



## 7. The birth of RPI Evaluator (1:10)

"Remember the screen from slide two? This is where it comes from."

"We hit a gap, so we built the fix."

- It reads what RPI already records and shows what needs a human first.
- Easy to adopt: plain Python, lives in `.flow/evaluator`, nothing to install.
- Read-only. Runs on your own machine. Updates live.
- Built with AI, using the same process. The ideas and judgment were mine. A lot of the typing was not. 52 tests.

---



## 8. Seven views (0:50)

- Each view answers one simple question. Give two or three examples, not all seven.
- No code, no JSON. A lead or reviewer sees the story on one page.

"If you only look at one view, make it Needs Attention. It's a to-do list, worst first. Not another chart."

---



## 9. The logic and the score (1:30)

- Fixed rules, no AI. Same files in, same flags out.
- Critical means stop. High means something important was skipped. Medium and low are clean-up.
- Score: 45% process, 35% risk, 20% hygiene. Anyone can check it by hand.
- **Real example:** verify passed every time, but the score was **51**. About 1 in 3 phases skipped review.

"The tool didn't blame anyone. It just showed us which habit to fix."

- "Reported fixed" stays on the list until it is actually verified.

---



## 10. What's next (0:40)

- **AI insights:** a plain-English summary from a Cursor agent. No API keys in the tool. The rules stay the source of truth.
- **Accountability:** who made each change, and code written outside RPI.
- Skip the Scale column unless someone asks.

"It will even tell us when vibe coding sneaks back into production work. That's the roadmap, not today."

---



## 11. Close (0:20)

"That's our story. We delivered real work with AI. We learned that generating code is the easy part, and checking it is the real job. Out of that, RPI Evaluator was born. Try it on your project, I'd love your feedback. And thank you to my team. This was their journey as much as mine."

---



## If you're running late

Cut in this order:

1. Slide 3: shorten to "Our job changed. We now design the line, and our judgment matters more."
2. Slide 5: the list of what RPI does as the harness.
3. Slide 8: just say "Seven views, start with Needs Attention."
4. Slide 10: the AI insights detail.

**Never cut:** the three-part line on slides 2 and 11, "Implementation got cheap. Verification didn't.", and the "51" story.

---



## Likely Q&A

**1. What is it, in one line?**
A read-only dashboard that reads the `.flow` records RPI already writes and shows where the process was skipped.

**2. Why build it? Doesn't code review already cover this?**
Code review checks the output. Nothing checked whether the process (research, plan, verify, review) was followed.

**3. Is the score AI-generated? Can we trust it?**
No. It uses fixed rules, so the same files always give the same flags. The score is 45% process, 35% risk, 20% hygiene, and anyone can check it by hand.

**4. What about security and data? Does anything leave the machine?**
No. It is read-only, runs on your own machine, and has no API keys. It only reads files already in your repo.

**5. How hard is it to adopt, and what does it need?**
It is plain Python and lives in `.flow/evaluator`, so there is nothing heavy to install. The project must already use RPI and `.flow/`. The npm installer is still being finished, so for now it is a manual install.

**6. Can people fake the score? Is this a tool to watch the team?**
Saying "it's fixed" is not enough. An issue stays on the list until a verify run actually passes. And it doesn't rank people. It shows which step the team skips, so we can fix that habit together.

**7. What's next, and how do you know it works?**
Next are plain-English AI summaries (the rules stay the source of truth) and tracking who made each change. For quality, it has 52 tests, and on a real project it caught that review was skipped in about 1 in 3 phases.

---



## Dashboard metric cards (one line each)


| Card                 | Example   | What it means                                                                             |
| -------------------- | --------- | ----------------------------------------------------------------------------------------- |
| **Runs logged**      | 32        | How many AI runs were recorded, from 22 Jul to 21 Oct.                                    |
| **Tasks complete**   | 268 / 279 | How many planned tasks are done, which is 96% of the work.                                |
| **Verify pass rate** | 93.5%     | Of the runs that were checked, how many passed. 96.9% of all runs were checked.           |
| **Review coverage**  | 75%       | How many runs got a review. Review is a required step, so this should be 90% or more.     |
| **Needs attention**  | 56        | The number of open flags: 12 blocking (critical or high) and 44 advisory (medium or low). |


**Tip:** the pink cards (verify, review, attention) are the ones that need a look. The white cards are fine.

---



## Flag tags (the label on the right of each attention card)


| Tag                    | What it means                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------- |
| **Verification**       | A verify run failed or only partly passed, so a person must decide to continue or stop. |
| **Review**             | Code changed but was not reviewed, or review found problems that are still open.        |
| **Workflow**           | The phases ran out of order, like moving to the next phase without a review.            |
| **Taxonomy**           | A run was tagged with a failure type, like a tooling gap, and needs follow-up.          |
| **Systemic**           | The same failure type repeated in 2 or more runs, so fix the cause, not each run.       |
| **Run-failure**        | A run failed, was blocked, or needed retries.                                           |
| **Tooling**            | Lint, build or test never ran, so nothing catches regressions.                          |
| **Telemetry-contract** | A run record is missing required details, like a result, a time, or a verify status.    |
| **Data-integrity**     | The run log is missing or has a broken line, so the data can't be trusted.              |
| **Spec-hygiene**       | The spec is missing a section, like Acceptance Checks or Must-Fail Gates.               |
| **Open-question**      | A spec or research file still has unanswered questions.                                 |
| **Staleness**          | A phase is marked `[STALE]`, so its plan is out of date.                                |
| **Model-policy**       | The run used a model that is not the required one, or did not log which model it used.  |


**Level tags** (the colored pill on the left): Critical means stop now. High means a required step was skipped. Medium and low are clean-ups.