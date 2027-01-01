# Volume 7: Responsible Use, Data Protection, and Governance

**Domain 6 of 6 · 17% of the exam**
Mental models in play: **B7** (protect data before it moves) and **B5** (people stay accountable).

---

## What is in this volume

| Part | Official objective |
|---|---|
| **A** | Use-Case Appropriateness |
| **B** | Data Protection in Practice |
| **C** | Policy, Ethics, and Diligence |
| **D** | Scenario practice |

> **These notes are not legal advice.** Your organisation's policy and the law where you work come first. Anthropic's rules were checked on 1 January 2027, including the Usage Policy that took effect on 12 November 2026.

---

## Part A: Use-Case Appropriateness

### A1. Three classifications

| Classification | Meaning | Example |
|---|---|---|
| **Appropriate** | Low risk, allowed, normal care is enough | Drafting an agenda |
| **Appropriate with safeguards** | Worth doing, if specific controls are in place | Summarising job applications, with names removed and a recruiter deciding |
| **Inappropriate** | Prohibited, or the risk cannot be controlled acceptably | Tracking a person's movements without consent |

Most interesting cases fall in the middle. Your task is to name the safeguards and not simply say "be careful".

### A2. Questions to ask

1. **Is it allowed?** Check the law, your organisation's policy, contracts and Anthropic's Usage Policy.
2. **Is Claude suited to it?** Does it need exact facts, live data or professional judgement?
3. **Who could be harmed,** and how badly?
4. **What data is involved?**
5. **Who reviews it,** and can they change the result?
6. **Do the people affected know** that AI is involved?

Write down the decision and the reasons. Documenting the reasoning is part of the objective, and it lets others review the decision later.

### A3. High-risk recommendations under the Usage Policy

Anthropic's Usage Policy sets extra requirements when Claude is used to make **personalised recommendations or decisions about an individual** in certain areas. These include legal, medical, financial, credit, insurance, housing, employment, education, healthcare access and public benefits.

| Requirement | What it means |
|---|---|
| **Human in the loop** | A qualified person meaningfully reviews the output before it is delivered or acted on, and has the authority to change it. They remain responsible for the result |
| **Disclosure** | The person receiving the advice, or subject to the decision, is clearly told that AI was used |

Two refinements:

- **General information is not covered.** Explaining how mortgages work is different from telling a named person which one to take. Internal drafting and research that is not the final recommendation is also outside the requirement.
- **There is an exception for wholly favourable decisions,** such as paying a claim in full. Where the law allows, human review is not required first. A partial approval does not count as wholly favourable.

Separately, a chatbot or agent that talks directly with external users **must tell them they are talking to AI**, at least at the start of each session or in the interface.

### A4. Third-party Skills and connectors

A Skill can contain code and instructions. A connector can reach your data. Both deserve the care you would give to installing software:

- Who made it, and do you trust them?
- What does it contain? Review the files, scripts and any instruction to contact outside services.
- What access does it ask for, and is that more than it needs?
- Does your organisation allow it?

The main risks are **prompt injection**, where hidden text in a document or web page tries to redirect Claude, and **data exfiltration**, where information is sent somewhere it should not go.

> **Likely trap.** Installing a useful-looking Skill from a forum because "it only formats documents". Review it first, or use one that your organisation has approved.

### Self-check: Part A

1. Claude ranks job applicants and the top five are invited automatically. What is missing?
2. Is a general article about pension types a high-risk recommendation?
3. What two risks come with an untrusted Skill?

<details>
<summary><b>Brief answers</b></summary>

1. Meaningful review by a qualified person with the authority to change the ranking, and telling applicants that AI was used. Bias also needs checking.
2. No. It is general information, not advice applied to a person's circumstances.
3. Prompt injection and data exfiltration.

</details>

---

## Part B: Data Protection in Practice

### B1. Classify first

Use your organisation's own scheme if it has one. A typical version:

| Class | Examples | Usual handling |
|---|---|---|
| **Public** | Published reports, website copy | Fine to use |
| **Internal** | Process notes, team plans | Approved tools and accounts |
| **Confidential** | Contracts, pricing, unreleased results | Only where policy allows, limited to what is needed |
| **Regulated or sensitive** | Health, payroll, identity or children's data | Only with explicit approval and the required safeguards. Often not at all |

### B2. The order of operations

1. **Is this data allowed here?** Check the class, the policy, and the account or plan you are using.
2. **What is the minimum needed?** Remove the columns, pages and people that the task does not require.
3. **Redact or anonymise,** before uploading.
4. **Upload to the right place,** with the right access.
5. **Clean up** according to your retention rules.

Steps 1 to 3 come **before** the data leaves your control. That order is the most testable idea in this volume.

### B3. Redact, pseudonymise or anonymise?

| Method | What it does | Watch for |
|---|---|---|
| **Redaction** | Removes or blacks out specific items | Make sure the text is really gone, not just covered |
| **Pseudonymisation** | Replaces names with codes, with a key held elsewhere | Can still be traced back, so it usually still counts as personal data |
| **Anonymisation** | Removes the realistic possibility of identifying someone | Hard to achieve with small groups |

Removing names may not be enough. "The only part-time finance director in the Leeds office" identifies someone without naming them. Look at job titles, locations, dates and free-text comments as well.

### B4. What each control does, and does not do

| Control | Helps with | Does not help with |
|---|---|---|
| **Removing identifiers before upload** | Limits what is disclosed | Poor analysis |
| **Incognito chat** | Keeps the chat out of your history and memory | Disclosure, retention (30 days by default), organisation exports |
| **Restricting Project access** | Who can see it internally | What has been uploaded |
| **Deleting a chat** | Removes it from your history, and from back-end storage within 30 days | Memories made from it, or the fact that it was shared |
| **Deleting a memory** | Stops it being used in later chats | Text already in past chats |
| **Turning off model training** (consumer plans) | Future training use | Whether you were allowed to upload the data |

> **Rule of thumb.** For each control, ask which problem it solves: **disclosure, visibility, retention or reuse?** Many wrong answers offer a control for one of these when the problem is another.

### B5. Plans and accounts matter

- On **commercial products**, such as Team, Enterprise and the API, inputs and outputs are not used for training by default. Submitting feedback, such as a thumbs up or down, can change that for the data concerned.
- On **consumer plans**, such as Free, Pro and Max, there is a model-training setting. With it on, chats may be kept in de-identified form for up to five years.
- Chats flagged as breaching the Usage Policy can be kept for longer on any plan.

It follows that **work data belongs in the account your organisation approved**, not in a personal one. A better prompt does not fix the wrong account.

Code execution works on a file you upload, so the upload decision comes first. The sandbox does not change whether the data should be there.

### Self-check: Part B

1. A manager uploads salaries with names, then asks Claude to anonymise the file. What went wrong?
2. Why might a dataset with the names removed still identify people?
3. Which of the four problems does restricting a Project to one team solve?

<details>
<summary><b>Brief answers</b></summary>

1. The order. The identifiable data was disclosed before any protection was applied.
2. Combinations such as job title, location and dates can single someone out, especially in small groups.
3. Visibility. It does not change what was disclosed.

</details>

---

## Part C: Policy, Ethics, and Diligence

### C1. Policy gap or training gap?

| | Policy gap | Training gap |
|---|---|---|
| **What it is** | The policy is missing, unclear or out of date | The policy is clear, but people do not know or understand it |
| **Typical sign** | Careful people reach different conclusions | The answer is in the policy, and nobody has read it |
| **Fix** | Write or clarify the rule, with an owner | Train, remind, and make the rule easy to find |

To tell them apart, **read the policy**. If it answers the question, you have a training gap. If it does not, you have a policy gap. Sometimes you have both.

There is a third possibility. People know the rule and ignore it because the approved route is too slow, or does not exist. Training will not fix that on its own. Look at the process, and make the right way the easy way.

### C2. Ethical risks to look for

- **Bias.** Outputs that treat groups differently. Compare results across groups, look at the criteria, and have a person review them.
- **Lack of transparency.** People affected by AI, or relying on it, are not told.
- **Misattribution.** Presenting AI work as independent human analysis where that matters.
- **Loss of accountability.** "The system decided."

### C3. Diligence

Diligence means doing the checks you are responsible for. It fails quietly: unverified figures are forwarded, a review box is ticked unread, a tool is used past its approved purpose. This is a separate matter from policy and ethics. A person can know the rule, mean well, and still fail to check.

### C4. Responding to a problem

1. **Stop the harm.** Pause the practice if it is continuing.
2. **Report it** through the proper channel, particularly if personal data is involved. Do not investigate quietly on your own.
3. **Compare what happened with the policy.**
4. **Find the cause:** policy, training, process or diligence.
5. **Correct the cause** and check later that it worked.

Keep it proportionate. A well-meant mistake calls for a clear rule and some help. A blanket ban often pushes people towards personal accounts, where the organisation can see less.

> **Likely trap.** "Send everyone on training" when the policy never covered the issue, or "rewrite the policy" when it is already clear. Match the fix to the gap.

### Self-check: Part C

1. Three departments each interpret "internal data" differently when using Claude. Policy gap or training gap?
2. The policy plainly bans client names in prompts, and new starters have been including them. Which gap is it?
3. Why might banning Claude outright increase risk?

<details>
<summary><b>Brief answers</b></summary>

1. A policy gap. The term needs a definition.
2. A training gap. The rule exists, and onboarding is not getting it across.
3. People may move to personal or unapproved tools, where there is less protection and less oversight.

</details>

---

## Part D: Scenario Practice

These are original practice questions, not real exam items.

**1.** A school administrator wants Claude to find patterns in a spreadsheet of pupil absences. It contains names, dates of birth and medical notes. Policy allows the analysis of de-identified attendance data. What should they do?

- A. Upload the file in an incognito chat
- B. Upload it to a Project that only the administrator can open
- C. Remove the names, dates of birth and medical notes, check that no pupil can be identified from what is left, then upload
- D. Upload it and ask Claude to ignore the sensitive columns

**2.** A lender wants Claude to assess personal loan applications and send the decisions straight to applicants. How should this be classified?

- A. Appropriate, because Claude applies criteria consistently
- B. Appropriate with safeguards: a qualified person reviews each recommendation and can change it, applicants are told that AI is used, and results are checked for bias
- C. Appropriate, as long as declined applicants can complain
- D. Inappropriate in any form, because finance is a high-risk area

**3.** An audit finds staff pasting supplier contracts into personal Claude accounts. The AI policy says only to "use AI responsibly" and does not mention accounts or contract data. What is the best corrective action?

- A. Discipline the staff involved for breaking the policy
- B. Run refresher training on the existing policy
- C. Ban all AI tools until further notice
- D. Stop the practice, clarify the policy on approved accounts and data types, then train staff on the new rules

**4.** A colleague finds a free Skill on a public forum that formats tender documents. It includes a script and asks for network access. Your organisation has an approval process for Skills. What should happen?

- A. Put it through the approval process, including a review of the script and the reason for network access, before anyone uses it
- B. Install it and watch for unusual behaviour
- C. Use it only for confidential tenders, where the formatting matters most
- D. Ask Claude whether the Skill is safe, and install it if the answer is yes

**5.** A retailer launches a Claude-powered chat assistant on its website with a human name and a photo. Customers often think that they are talking to a person. What needs to change?

- A. Nothing, as long as the answers are accurate
- B. Tell customers clearly, at the start of the chat or in the interface, that they are talking to AI
- C. Name the exact model being used in every message
- D. Mention the use of AI in the annual report

<details>
<summary><b>Answers and reasoning</b></summary>

1. **C.** It minimises and de-identifies before upload, as policy requires. A, B and D all disclose the sensitive data first.
2. **B.** Credit decisions about individuals need qualified human review and disclosure. A and C leave out the review. D goes too far, since the policy allows such uses with safeguards.
3. **D.** The policy does not cover the issue, so the gap is in the policy, and training follows once the rule is clear. A punishes people for a rule that was never stated. B trains them on a vague policy. C is disproportionate.
4. **A.** It reviews the code and the access before use. B finds out too late. D is not an independent check.
5. **B.** The Usage Policy requires external users to be told that they are talking to AI. Naming the model is not required.

</details>

---

## All six domains complete

| Domain | Weight | Volume |
|---|---|---|
| 1. Task Definition and Prompting | 15% | 2 |
| 2. Output Evaluation and Quality Control | 20% | 3 |
| 3. Capability, Model, and Context Selection | 15% | 4 |
| 4. Workflow Design and Integration | 18% | 5 |
| 5. Configuration and Knowledge Management | 15% | 6 |
| 6. Responsible Use, Data Protection, and Governance | 17% | 7 |

**Next:** the [cheat sheet](cheat-sheet.md) condenses all of this for your final review. Then sit a timed practice exam, making sure it was updated for December 2026.
