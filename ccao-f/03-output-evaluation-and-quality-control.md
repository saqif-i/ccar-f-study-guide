# Volume 3: Output Evaluation and Quality Control

**Domain 2 of 6 · 20% of the exam**
The largest domain. Mental models in play: **B2** (fluent is not the same as true) and **B3** (match the scrutiny to the stakes).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | Output Evaluation and Fitness for Purpose |
| **B** | Hallucination Detection and Verification |
| **C** | Review Depth and Escalation |
| **D** | Output Adaptation and Format Selection |
| **E** | Scenario practice |

The central question in this domain is simple: **can this be used as it is, for this purpose, by this audience?** The skill is giving a reasoned answer in place of a gut feeling.

---

## Part A: Evaluation and Fitness for Purpose

### A1. The four criteria

| Criterion | Ask |
|---|---|
| **Accuracy** | Are the facts, figures and quotes correct, and supported by the source? |
| **Completeness** | Is anything required missing? Were all the questions answered? |
| **Relevance** | Does it address the actual request, without padding or side issues? |
| **Fitness for purpose** | Does it work for this reader, channel and decision? |

An output can pass the first three and fail the fourth. A correct, complete and relevant eight-page analysis is not fit for a director who has two minutes before a meeting.

### A2. Judge against something

"Looks good" is not an evaluation. Compare the output with a reference:

- The **requirements** in the original brief
- The **source material** it is supposed to reflect
- The **professional standard** that applies, such as a house style, a legal format or an accounting rule

> **Rule of thumb.** Write down what a good result must contain **before** you read the output. Once you have read a fluent draft, it is hard to notice what it left out.

### A3. Three readiness categories

| Category | Meaning | What happens next |
|---|---|---|
| **Ready** | Meets the requirements, and checks suited to the stakes are done | Use it |
| **Needs revision** | The base is sound, with gaps in tone, structure, emphasis or coverage that Claude can fix | Give Claude specific feedback |
| **Needs human correction** | The problem needs knowledge, authority or judgement Claude does not have | A person fixes or decides it |

The line between the second and third matters. If Claude can fix it from information you can provide, revise. If the answer depends on facts only your organisation holds, a professional judgement, or a decision someone must own, a person has to step in.

> **Likely trap.** Asking Claude to regenerate when the problem is a fact it cannot know. It will give you a new version that is equally unsupported.

### Self-check: Part A

1. An accurate report omits the budget section that the brief asked for. Which criterion fails, and which category applies?
2. A draft policy is well written but must reflect a decision that leadership has not yet made. Which category applies?

<details>
<summary><b>Brief answers</b></summary>

1. Completeness. Needs revision, provided you can supply the budget information.
2. Needs human correction. The missing piece is a decision, and only leadership can make it.

</details>

---

## Part B: Hallucination Detection and Verification

### B1. What unsupported content looks like

| Form | Example | Warning sign |
|---|---|---|
| **Fabricated citation** | A journal article that does not exist | You cannot find it, or the link fails |
| **Real source, wrong claim** | The report exists but does not say that | You checked only that the title was real |
| **Confident invented specifics** | "Adoption rose 37.4% in Q2" | Precision with no source |
| **Invented quotation** | Words a person never said | A perfect quote that cannot be traced |
| **Internal inconsistency** | The summary says 12 sites, the table lists 10 | Numbers or names that do not match |
| **Bias** | One group or viewpoint framed unfavourably, or evidence chosen from one side | Loaded wording, missing perspectives |
| **False claim of action** | "I've emailed the team" when no mail connector is in use | An action Claude had no means of taking |

### B2. What counts as verification

**Verification means checking against something independent of the output.**

| This verifies | This does not |
|---|---|
| Opening the cited source and finding the passage | Seeing that a citation is present |
| Comparing a figure with the original dataset | Asking Claude "are you sure?" |
| Confirming with a subject expert or an official record | Noting that the tone is confident |
| Recalculating with code or a spreadsheet | Generating it again and getting a similar answer |

Asking Claude to review its own work can still be useful. It may catch a typo, an inconsistency or a missed requirement. It is a first pass, though, and not independent confirmation.

### B3. An efficient routine

You cannot check every sentence, so check the ones that matter:

1. **Mark the checkable claims:** figures, dates, names, quotes, citations, legal or policy statements.
2. **Rank them by consequence.** Which would do harm or cause embarrassment if wrong?
3. **Trace each important one to its source.** Open it. Confirm that it exists *and* that it says what is claimed.
4. **Sort the results.** Keep what is supported, fix what is wrong, and remove or flag what cannot be confirmed.
5. **Check for what is missing,** including contrary evidence.

Step 4 is where overcorrection happens. Stripping out every statistic because one was wrong throws away good work. Sort, then act.

### B4. Reduce the problem at the source

Ask for exact quotations or page references alongside each claim. Supply the documents. Allow "not found". Use web search or Research for current facts. These steps lower the risk and make checking faster, but they do not replace the check.

> **Likely trap.** "The report includes citations, so it can be sent." Citations make checking *possible*. They are not evidence that checking was done.

### Self-check: Part B

1. You confirm that a cited report exists. Is the claim verified?
2. Claude says it has saved the file to your shared drive, but no connector is turned on. What is going on?
3. Why is running the prompt twice weak evidence of accuracy?

<details>
<summary><b>Brief answers</b></summary>

1. Not yet. You also need to confirm that the report says what is claimed.
2. Claude is probably describing an action it could not take. Check the drive, and use a connector if you need that ability.
3. The same gap can produce the same mistake twice. Agreement with itself is not agreement with the source.

</details>

---

## Part C: Review Depth and Escalation

### C1. What sets the depth

- **Consequence of error.** Mild embarrassment, or financial, legal or personal harm?
- **Audience.** An internal draft that colleagues will improve, or external delivery under your organisation's name?
- **Reversibility.** Can it be corrected quietly, or is it public, signed or sent?
- **Verifiability.** Can you judge it yourself, or does it need a specialist?

### C2. A practical scale

| Work | Reasonable review |
|---|---|
| Brainstorm, personal notes | Quick read |
| Internal draft for discussion | Read for sense, check key facts, label it as a draft |
| Internal document used for a decision | Verify the figures and claims the decision rests on |
| Client, public or regulator-facing document | Verify all material claims, with sign-off from the accountable person |
| Legal, medical, financial or employment matters affecting a person | Review by someone qualified, with authority to change the outcome |

### C3. When to escalate

Escalate to a person with the right expertise or authority when:

- The judgement is outside your own competence
- Sources conflict and the difference matters
- The output affects someone's rights, health, money or job
- A policy or contract requires sign-off
- You cannot verify a claim that the work depends on

**Escalate well.** Say what the output is for, what you have checked, what you could not check, and the specific question you need answered. "Can you look at this?" passes on the work without the information.

### C4. Accountability does not transfer

If you send it, you own it. "Claude wrote it" explains how an error happened but does not excuse it. The same is true of a reviewer: a quick sign-off on something nobody read is not a control.

> **Likely trap.** Maximum review for everything. Sending a lunch-rota email to legal wastes their time, and trains people to skip review when it counts. Look for the proportionate option.

### Self-check: Part C

1. The same market summary is used for a team brainstorm, then for an investor deck. Does the review change?
2. What makes an escalation useful to the person receiving it?

<details>
<summary><b>Brief answers</b></summary>

1. Yes. The content is the same, but the audience, the consequences and the reversibility are different. The investor version needs its material claims verified and signed off.
2. The purpose, what has been checked, what has not, and a specific question.

</details>

---

## Part D: Output Adaptation and Format Selection

### D1. Edit for the reader

A raw output is a starting point. Before it goes out, adjust the **length**, **tone**, **level of detail**, **terminology** and **order of information** for the audience and channel. An executive wants the decision first. A project team wants the actions and dates. A client should not see your internal notes.

### D2. Choose the format

| Need | Best fit |
|---|---|
| A quick answer, or something to discuss | Inline response in the chat |
| A document, page, visual or tool you will edit, reuse or share | Artifact |
| Data to paste into another system | Structured data, such as a table or CSV |
| Exact totals, statistics, charts, or work on a data file | Code execution |
| A finished Word, Excel, PowerPoint or PDF file | File creation, which uses Skills for these formats |
| A branded or standardised document, the same way each time | A custom Skill containing the template and rules |

> **Rule of thumb.** If the answer must be **calculated**, use code execution. Language models are good at explaining numbers and unreliable at doing long arithmetic in prose.

Code execution makes the arithmetic reliable. It does not guarantee that the right column was used, that the data was clean, or that the question was the right one. Check the logic and sanity-check the result.

### Self-check: Part D

1. You need the average order value across 30,000 rows. Which format or capability?
2. The calculation was run with code. What still needs checking?

<details>
<summary><b>Brief answers</b></summary>

1. Code execution.
2. The input data, the filters and the definition used (for example, whether refunds were included), plus a quick sense check.

</details>

---

## Part E: Scenario Practice

These are original practice questions, not real exam items.

**1.** Claude drafts a white paper that your company will publish. It includes 11 statistics, each with a named source. The deadline is this afternoon. What should you do?

- A. Publish it, because every statistic has a source
- B. Ask Claude to double-check all 11 statistics and publish if it confirms them
- C. Open the sources, confirm each statistic, and correct or remove any that do not hold up
- D. Remove all the statistics so that nothing can be wrong

**2.** A manager asks Claude to summarise 50 exit interviews. The summary says that "most leavers cited pay", yet the theme table below it shows pay in 14 of the 50. What is the best response?

- A. Treat it as an inconsistency, go back to the interviews to establish the real pattern, and correct the summary
- B. Keep the sentence, because summaries are allowed to simplify
- C. Delete the table, since it contradicts the main message
- D. Ask for a rewrite in a more confident tone

**3.** An operations lead uses Claude for three things this week: ideas for a team away day, a revised internal checklist, and a letter telling a supplier that its contract is being terminated. How should review effort be split?

- A. The same full review for all three, for consistency
- B. No review for any of them, since a person wrote the prompts
- C. The checklist gets the most review, because more people will use it
- D. A light read for the ideas, a practical check of the checklist, and review by someone with contract authority for the letter

**4.** A finance analyst pastes a large sales table into a chat and asks for quarterly growth by region. The answer is well explained, but two figures do not match the ledger. What is the most effective change?

- A. Ask Claude to show more confidence in its figures
- B. Upload the file and have the growth calculated with code execution, then reconcile a sample with the ledger
- C. Ask for the same answer as an artifact so that it is easier to edit
- D. Correct the two figures by hand and use the rest

**5.** Claude produces a sound first draft of a grant application. It describes your charity's safeguarding process in convincing detail, but you never provided that process. What category is this, and what happens next?

- A. Ready, because the description is plausible
- B. Needs revision: ask Claude to expand the section
- C. Needs human correction: someone who knows the real process must supply or confirm it
- D. Needs revision: ask for a different tone

<details>
<summary><b>Answers and reasoning</b></summary>

1. **C.** Independent checking, then sorting. A trusts that the citations are there. B is self-confirmation. D overcorrects.
2. **A.** An internal inconsistency is a warning sign, and the source settles it. B and D leave a false claim in place. C removes the evidence.
3. **D.** Review follows the stakes, reversibility and authority needed. A wastes effort where it is not needed, and may still miss the contract expertise.
4. **B.** Calculated answers need computation, followed by a check. D assumes the remaining figures are right when two are already wrong.
5. **C.** Claude cannot know the real process. Asking it to expand or restyle the section only adds to the invention.

</details>

---

**Next:** [Volume 4](04-capability-model-and-context-selection.md) covers choosing the right feature, model and context strategy for the job.
