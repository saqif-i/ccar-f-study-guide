# Volume 5: Workflow Design and Integration

**Domain 4 of 6 · 18% of the exam**
Mental models in play: **B5** (people stay accountable) and **B3** (match the scrutiny to the stakes).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | End-to-End Deliverable Workflows |
| **B** | Delegation and Workflow Redesign |
| **C** | Repeatable Workflow Design |
| **D** | Capability Communication |
| **E** | Scenario practice |

Earlier volumes dealt with a single task. This one is about a whole process: where Claude fits, where people stay, and how the result holds up when somebody else runs it.

---

## Part A: End-to-End Deliverable Workflows

### A1. The stages

| Stage | Claude's part | Your part |
|---|---|---|
| **1. Requirements** | Ask clarifying questions, draft a scope | Confirm the audience, the decision and the success criteria |
| **2. Research** | Gather and organise cited sources | Check that the sources exist, are suitable and say what is claimed |
| **3. Analysis** | Run calculations with code, identify patterns | Check the data, definitions and logic |
| **4. Synthesis** | Draft findings and options | Judge what matters and what is missing |
| **5. Action plan** | Turn findings into steps, owners and dates | Confirm that it is realistic, and agree the owners |
| **6. Delivery** | Adapt the format for the audience | Final review and sign-off |

### A2. What makes it work

- **Settle the requirements first.** The most expensive error is a polished answer to the wrong question.
- **Carry evidence forward.** Keep the source beside each claim from stage 2 to stage 6, so a reviewer can trace it.
- **Check before you build on it.** Verify the research before the analysis, and the analysis before the plan.
- **End with something usable.** "Improve communication" is not a plan. "Ops lead to publish the rota by Thursday noon, starting 6 May" is.

> **Likely trap.** An option that goes straight from a request to a final document, with a single review at the end. By then an early error has shaped everything.

### Self-check: Part A

1. Why keep source references through every stage?
2. What turns a recommendation into an actionable plan?

<details>
<summary><b>Brief answers</b></summary>

1. So that any claim in the final version can be traced and checked without redoing the research.
2. Specific steps with an owner, a date and a way to tell when each is done.

</details>

---

## Part B: Delegation and Workflow Redesign

### B1. Look at steps, not jobs

"Should AI do recruitment?" cannot be answered sensibly. Split the process into steps and judge each one.

### B2. The four criteria

| Criterion | Leans towards AI | Leans towards a person |
|---|---|---|
| **Reversibility** | Easy to undo or correct | Sent, signed, paid, published or deleted |
| **Stakes** | Minor consequences | Legal, financial, safety or personal harm |
| **Judgement or empathy** | Clear rules, known pattern | Nuance, relationships, sensitive conversations |
| **Accountability** | Nobody needs to answer for that individual step | A named person must own the decision |

### B3. Three assignments

- **AI-executed:** Claude does it, with light or sampled checks. *Example: turning meeting notes into a standard template.*
- **Human-reviewed:** Claude drafts, and a person approves before it takes effect. *Example: replies to customer complaints.*
- **Human-retained:** a person does it, perhaps with Claude helping them prepare. *Example: telling someone their role is at risk.*

### B4. A worked example: customer complaints

| Step | Assignment | Why |
|---|---|---|
| Log and categorise the complaint | AI-executed, with samples checked | Reversible, low stakes, clear rules |
| Summarise the customer's history | AI-executed | A factual summary that the handler can check |
| Draft a reply | Human-reviewed | Goes outside the organisation, and tone matters |
| Decide on compensation above the standard limit | Human-retained | Financial, and someone must be accountable |
| Call a distressed customer | Human-retained | Needs empathy |
| Produce a monthly trend report | Human-reviewed | Calculated with code, then used for decisions |

### B5. Recognising over-delegation

- Nobody can say who is responsible for an outcome
- Reviewers approve everything without reading it
- Claude takes irreversible actions with no approval step
- Staff can no longer do, or judge, the work themselves
- Exceptions are forced through the standard path

A review step that exists only on paper is still over-delegation. If one person is asked to approve 400 drafts a day, the control is not real. Reduce the volume, sample by risk, or move the low-risk items to AI-executed so that attention goes where it is needed.

**Under-delegation** is a mistake too. Having a person retype data that Claude could extract, and a person could quickly check, wastes their time.

> **Likely trap.** Options that automate everything or nothing. The best answer usually splits the process and gives a reason for each part.

### Self-check: Part B

1. Name the four delegation criteria.
2. Is "a manager approves each item" always a real control?
3. Claude drafts performance-review comments from a manager's notes. Which assignment fits?

<details>
<summary><b>Brief answers</b></summary>

1. Reversibility, stakes, need for judgement or empathy, and accountability.
2. No. It depends on whether the manager has the time, the information and the authority to change the result.
3. Human-reviewed at the least. The manager owns the assessment, should edit the draft, and should hold the conversation personally.

</details>

---

## Part C: Repeatable Workflow Design

### C1. When to formalise

Formalise a task when it recurs, when consistency matters, or when more than one person does it. A prompt that lives in one person's notes is a risk. It drifts, and it leaves when they do.

### C2. Put each piece in the right place

| Piece of the workflow | Where it belongs |
|---|---|
| Background, audience, standing rules | Project instructions |
| Reference documents | Project knowledge |
| A fixed procedure, template or format | Skill |
| Live data from another system | Connector |
| Calculations | Code execution, ideally scripted within the Skill |
| What changes each time | The prompt for that run |

### C3. Consistent across runs and people

- **Define the inputs.** Which file, which columns, which period?
- **Define the output.** Structure, length, and an example of a good one.
- **Script the calculations,** so the method does not vary.
- **Build in the checks.** "Stop and ask if the row count differs from the control total."
- **Test it** on several past cases, including a messy one. Then have a colleague run it without your help.

### C4. Ready for handover

The objective mentions a colleague who takes over later. They need to know the purpose, how to run it, where the inputs come from, what to check, what usually goes wrong, and who owns updates. They also need **access**: a workflow that relies on your personal memory, private files or your own connector login will not work for anyone else.

> **Likely trap.** Relying on memory to make a team process repeatable. Memory belongs to one person's use of Claude. Shared processes belong in Project instructions, files and Skills.

### Self-check: Part C

1. A colleague runs your workflow and gets a different structure each time. What is probably missing?
2. Which parts of a workflow belong in the prompt for each run?

<details>
<summary><b>Brief answers</b></summary>

1. A defined output format, held in a Skill or in the Project instructions, ideally with an example.
2. Only what changes: this month's file, the period, and any special request.

</details>

---

## Part D: Capability Communication

### D1. What stakeholders need to hear

People new to AI tend to expect either magic or disaster. A useful explanation covers five things:

1. **What it will do,** in terms of their work
2. **What it cannot reliably do,** stated plainly
3. **What people still do,** including who checks and who decides
4. **What result is realistic,** based on a test if you have one
5. **What happens when it goes wrong**

### D2. Examples

| Instead of | Say |
|---|---|
| "It will handle all our customer emails." | "It will draft replies to routine queries. An agent approves each one before it goes out." |
| "It's 100% accurate now." | "In our test of 50 tickets it categorised 46 correctly. We check a sample each week." |
| "It can't be trusted with anything important." | "It is good at a first draft. It can state wrong facts confidently, so we verify figures and quotes." |
| "It uses a large context window with RAG." | "It can work from our policy documents and show which one it used." |

Understating is a failure as well as overstating. Telling a team that Claude is "just a fancy autocomplete" can cost them a real improvement.

### D3. Be honest about uncertainty

If you have not tested it, say so and propose a small trial with a clear measure of success. A modest pilot with evidence is more persuasive than a promise, and easier to stop.

> **Likely trap.** The reassuring answer that leaves out human oversight. If an option promises full automation or guaranteed accuracy, look for another.

### Self-check: Part D

1. A director asks if Claude will remove the need for proofreading. How would you answer?
2. Why propose a pilot?

<details>
<summary><b>Brief answers</b></summary>

1. It can catch many errors and speed up the work, but a person should still check anything that matters before publication.
2. It replaces opinion with evidence from your own work, sets realistic expectations, and limits the cost if it does not suit.

</details>

---

## Part E: Scenario Practice

These are original practice questions, not real exam items.

**1.** A housing association wants to use Claude in its repairs process. The steps are: read the tenant's message, categorise the repair, decide whether it is an emergency, schedule the visit, and respond to tenants who say the delay is affecting their health. Which redesign is most appropriate?

- A. Claude handles every step, with a monthly audit
- B. Claude reads and categorises, staff confirm the emergency decisions, and staff handle the health-related conversations
- C. Staff handle every step, because tenants are involved
- D. Claude handles every step, and tenants can complain if something goes wrong

**2.** Leila produces an excellent weekly sales report using a long prompt in her own notes, her personal memory settings and a file on her laptop. She is moving to another team. What should she do?

- A. Email the prompt to her successor
- B. Leave a sample of last week's report for them to copy
- C. Ask Claude to remember the process for her successor
- D. Move the instructions, files and procedure into a shared Project and Skill, document the checks, and have her successor run it while she is still available

**3.** A team lead asks Claude for a competitor analysis and an action plan in a single prompt. The plan is persuasive, but it relies on a competitor price that turns out to be two years old. Where should the workflow change?

- A. Add a step that verifies the research before analysis and planning begin
- B. Add a second proofread of the final plan
- C. Ask for a longer plan with more detail
- D. Leave competitor prices out of future analyses

**4.** A chief executive has heard that Claude can "replace the compliance team" and asks for your view. Your tests show that it finds most, but not all, of the missing clauses in standard contracts. What is the best reply?

- A. Agree, since it finds most of the problems
- B. Say that AI should not be used in compliance at all
- C. Explain that it can speed up first-pass review, share the test result including the misses, and recommend that compliance staff keep the final decision
- D. Explain how large language models are trained, and let the chief executive decide

**5.** One supervisor must approve 300 Claude-drafted customer letters a day. Spot checks show that approvals take about four seconds each. What is the best improvement?

- A. Remind the supervisor to read more carefully
- B. Sort the letters by risk, sample the routine ones, and give the sensitive ones a proper review
- C. Remove the approval step, since it is not working
- D. Ask Claude to approve its own letters before the supervisor sees them

<details>
<summary><b>Answers and reasoning</b></summary>

1. **B.** It splits the process by stakes and the need for empathy. A and D delegate safety decisions. C keeps simple categorising manual for no benefit.
2. **D.** It moves everything out of personal storage, and tests the handover. A covers only part of the workflow. C misunderstands memory, which is personal to her.
3. **A.** The error entered at the research stage, so that is where the check belongs. B comes too late. D overcorrects.
4. **C.** It is honest about both strengths and limits, backed by evidence, and clear about oversight. A overstates, B understates, and D does not answer the question.
5. **B.** It makes the review real by concentrating it where it matters. A ignores the workload. C and D remove the independent control.

</details>

---

**Next:** [Volume 6](06-configuration-and-knowledge-management.md) covers building a Project properly and keeping it healthy over time.
