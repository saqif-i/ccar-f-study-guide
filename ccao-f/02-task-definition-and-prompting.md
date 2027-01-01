# Volume 2: Task Definition and Prompting

**Domain 1 of 6 · 15% of the exam**
Mental models in play: **B1** (Claude knows only what you give it) and **B6** (fix the layer that is broken).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | Prompt Construction |
| **B** | Task Decomposition and Sequencing |
| **C** | Prompt Diagnosis and Iteration |
| **D** | Scenario practice |

Domain 1 is about briefing. A good prompt is much like a good brief to a capable new colleague who has never met your client. It does not need magic words. It needs the information a person would need.

---

## Part A: Prompt Construction

### A1. The four elements

| Element | Question it answers | Example |
|---|---|---|
| **Role** | From what perspective should Claude work? | "Act as an internal communications adviser" |
| **Context** | What does Claude need to know? | Audience, purpose, background, source material, constraints |
| **Task** | What exactly should it do? | "Draft an announcement explaining the new expenses process" |
| **Output format** | What should come back? | "Under 200 words, three short paragraphs, no jargon" |

If you can fix only one of these, fix the **context**. It is the part people leave out because it is obvious to them.

### A2. Before and after

**Weak:**

```
Write an email about the system change.
```

**Strong:**

```
You are helping an operations manager write to warehouse staff.

Context: From Monday 3 March, shift swaps move from paper forms to the
rota app. Staff have complained about past changes being announced late.
Most will read this on a phone during a break.

Task: Draft an email explaining what is changing, what they need to do
before Monday, and who to ask for help.

Format: Under 150 words. Plain language. Put the one required action
in the first two sentences. Use only the facts above. If something
important is missing, list it after the draft as a question.
```

The second version works because it names the reader, the worry behind the message, the facts, the limits and what to do about gaps. The role line helps least.

### A3. What Claude lacks by default

Without being told, Claude does not know:

- Who will read the result and what they already know
- Why you need it, and what decision it supports
- Your organisation's terminology, policies and preferences
- What has already been tried or ruled out
- What "good" looks like to you
- Which of your sources should win when two of them disagree

> **Rule of thumb.** Before sending, ask whether a smart contractor on their first day could do this from your message alone. Whatever they would have to ask you belongs in the prompt.

### A4. Techniques that reliably help

- **State constraints directly.** Length, tone, must-include and must-avoid items, and the sources allowed.
- **Say what to do, as well as what not to do.** "Write in plain English for non-specialists" gives more direction than "don't be technical".
- **Show an example** when the style or format is hard to describe. One or two good examples beat a paragraph of adjectives.
- **Separate material from instructions.** Label the pasted report clearly so it is not mistaken for part of the request.
- **Give Claude a way out.** "If the document does not say, write 'not stated'" reduces invented answers.
- **Explain the reason for a rule.** "Avoid acronyms, because half the readers are new starters" helps Claude handle cases you did not list.

> **Likely trap.** An option that adds emphasis ("be extremely accurate", "think very hard") without adding information. Emphasis does not fill a gap. Facts, constraints and criteria do.

### Self-check: Part A

1. Name the four elements of a structured prompt.
2. Why does "if it is not in the document, say so" improve reliability?
3. An output is accurate but far too technical for its readers. Which element was probably missing?

<details>
<summary><b>Brief answers</b></summary>

1. Role, context, task and output format.
2. It makes "not stated" an acceptable answer, so Claude has less reason to fill the gap with something plausible.
3. Context, specifically the audience. A format or tone constraint would help too.

</details>

---

## Part B: Task Decomposition and Sequencing

### B1. Match the strategy to the task

| Type of task | Strategy that suits it |
|---|---|
| Simple and well defined (rewrite, summarise, translate) | One clear prompt |
| Creative or exploratory | Ask for several options first, then develop the best |
| Analytical | Supply the data and criteria, ask for reasoning and evidence, then the conclusion |
| Large or multi-part | Staged prompts with checks between stages |
| Recurring | A Project or Skill, so the setup is not rebuilt every time |

### B2. Why break work up

Asking for a 20-page strategy in a single prompt causes three problems. Attention is spread across everything at once, an early mistake is carried through the whole document, and you see nothing until the end, when fixing it is expensive.

Staging the work gives you places to check and correct.

### B3. A worked sequence

**Deliverable:** a proposal recommending one of three suppliers.

| Stage | Ask Claude to | Check before moving on |
|---|---|---|
| 1 | List the decision criteria implied by the brief | Are these the criteria the sponsor cares about? |
| 2 | Extract each supplier's facts into a table with source references | Spot-check the figures against the bids |
| 3 | Score the suppliers against the criteria, showing its reasoning | Is the reasoning sound? Is anything double-counted? |
| 4 | Outline the proposal | Does the structure answer the reader's question? |
| 5 | Draft the proposal from the approved table and outline | Full review at the depth the stakes require |

Put a **validation checkpoint** wherever a mistake would be copied into everything after it. Here the critical one follows stage 2. If a price is wrong in the table, every later stage will be confidently wrong.

### B4. Follow-up, new prompt or Project?

- **Follow-up in the same chat** when the next step builds directly on what is already there.
- **A new chat** when the work changes direction, or the conversation has filled up with abandoned ideas.
- **A Project** when several chats need the same background, instructions and files.

Remember that separate chats in a Project do not automatically see each other's full contents. If stage 2 produces a table that stage 5 needs in a different chat, save the approved table to the Project's files.

> **Likely trap.** Over-splitting. Breaking a two-paragraph summary into six prompts adds effort and no quality. Decompose when the work is large, has dependent parts or needs a check in the middle.

### Self-check: Part B

1. Where should a validation checkpoint go?
2. A team needs the same background in ten separate chats. What should they use?
3. When is a single prompt the better choice?

<details>
<summary><b>Brief answers</b></summary>

1. At the point where an error would spread into later stages, typically after facts are extracted and before they are used.
2. A Project, with the shared material in its instructions and files.
3. When the task is small, clear and has no stage that needs checking on its own.

</details>

---

## Part C: Prompt Diagnosis and Iteration

### C1. Work from symptom to gap

| Symptom | Likely gap | Fix |
|---|---|---|
| Generic, could be about anyone | Missing context | Add audience, purpose, specifics and source material |
| Answers a different question | Ambiguous instruction | Reword the task and define the terms |
| Right content, wrong shape | No format or constraint | Specify length, structure and tone, or give an example |
| Invented details | No source, or no permission to say "unknown" | Supply the source and allow "not stated" |
| Starts strong, then gets thin | Too much in one request | Split it into stages |
| Ignores an early instruction in a long chat | Crowded context | Restate it, or restart with a clean summary |
| Sums are wrong | Wrong approach for the task | Use code execution |

### C2. Iterate, restart or change approach?

This is the decision the objective is really about.

- **Iterate** when the output is mostly right and you can name what to change. Be specific: "Cut the second section to one paragraph and lead with the cost figure" works. "Make it better" does not.
- **Restart** when the conversation is anchored on a wrong assumption, or full of contradictory corrections. Open a new chat with an improved prompt that includes what you learned.
- **Change approach** when the method itself is wrong. No wording will make a plain chat answer reliable for exact totals on a large spreadsheet, or current on yesterday's news. Use code execution or web search.

> **Rule of thumb.** If two targeted corrections have not fixed it, stop correcting. Work out which gap you are dealing with, and consider restarting.

### C3. Ask Claude to help with the diagnosis

Useful questions include "What information would have helped you do this better?" and "What assumptions did you make?" The answers often reveal the missing context. Treat them as clues and not as proof, since Claude's account of its own process can be wrong.

### C4. Change one thing at a time

If you alter the role, the format, the sources and the model together, and the result improves, you will not know why. For a prompt you plan to reuse, change one element, compare the results, and keep what works.

### Self-check: Part C

1. After six rounds of corrections, Claude keeps drifting back to an idea you rejected at the start. What should you do?
2. A prompt gives excellent prose but the monthly totals are slightly off. Should you iterate on the wording?
3. Which symptom suggests missing context rather than an ambiguous instruction?

<details>
<summary><b>Brief answers</b></summary>

1. Restart with a clean prompt that states the decision and the reason. The conversation is anchored on the old idea.
2. No. Change approach and have the totals calculated with code execution.
3. Generic output that could apply to anyone. An ambiguous instruction tends to produce a specific answer to the wrong question.

</details>

---

## Part D: Scenario Practice

These are original practice questions, not real exam items.

**1.** Priya asks Claude to "write a briefing on our new returns policy" and pastes the policy. The briefing is accurate but reads like a legal summary. It is meant for shop-floor staff who need to know what to say to customers. What is the best next step?

- A. Switch to a more capable model and run the same prompt again
- B. Tell Claude who the readers are, what they need to do with it, and the format that suits them
- C. Ask Claude to make the briefing better and more engaging
- D. Rewrite the policy itself in simpler terms, then resubmit the original prompt

**2.** A consultant needs a market-entry report built from 15 source documents. An earlier single-prompt attempt contained a wrong market-size figure that then shaped the recommendations. Which approach addresses this best?

- A. Repeat the single prompt with an instruction to be careful with figures
- B. Ask for the recommendations first, then look for figures that support them
- C. Extract the key figures with their sources, verify them, then build the analysis and the report from the checked set
- D. Produce the report three times and use the version whose figures look most plausible

**3.** Marcus has spent 25 messages refining a job advert. Claude keeps reintroducing a requirement he removed early on, and his corrections now contradict each other. What should he do?

- A. Start a new chat with a consolidated brief covering the agreed requirements and what to leave out
- B. Repeat the correction in capital letters so that it takes priority
- C. Accept the draft and remove the requirement by hand each time
- D. Ask Claude to explain why it keeps making the mistake, and continue in the same chat

**4.** An analyst asks Claude to summarise a contract and finds a renewal date that is not in the document. Which change to the prompt deals with the cause most directly?

- A. Ask for a shorter summary so there is less room for error
- B. Assign Claude the role of an experienced contracts lawyer
- C. Ask Claude to rate its confidence in each date
- D. Limit the summary to what the contract states, with section references, and have missing items marked "not stated"

<details>
<summary><b>Answers and reasoning</b></summary>

1. **B.** The gap is audience and purpose. A changes the model when the context is what is missing. C names no gap. D does extra work and still leaves the audience out.
2. **C.** It places a checkpoint before the error can spread. A adds emphasis only. B invites cherry-picking. D confuses plausibility with accuracy.
3. **A.** The conversation is cluttered and contradictory, so a clean restart with a better brief is the efficient fix. B and D carry on in the same crowded context. C treats the symptom.
4. **D.** It supplies a boundary, a way to check, and permission to leave a gap. B may change the tone but does not stop invention. C relies on self-reported confidence. The person should still check the dates against the contract.

</details>

---

**Next:** [Volume 3](03-output-evaluation-and-quality-control.md) covers the largest domain: deciding whether an output is good enough to use.
