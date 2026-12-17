# AI Prompt Engineering Portfolio
## Six Practical Experiments: From Vague Instructions to Structured Results

**Prepared by:** B. Prabhudev  
**Programme:** T.I.M.E. Generative AI Programme — Batch TI10  
**Evaluation date:** 17 December 2026

---

## Portfolio Overview

This portfolio documents six practical prompt-engineering experiments. Each experiment compares a weak prompt with a more structured prompt and evaluates the resulting AI responses.

The experiments cover:
1. Academic article summarisation
2. Expense categorisation
3. Professional email drafting
4. Python code debugging
5. Presentation outline generation
6. Academic article summarisation across four AI tools

The purpose is to examine how role definition, context, constraints, output formats and evaluation criteria affect AI-generated responses.

## Experiment 1 — Summarising an Article

### Objective
Generate a concise, accurate summary suitable for a college student.

**Weak prompt**

> Summarise this article.

**Improved prompt**

```text
ROLE:
You are an academic summarisation assistant.

TASK:
Summarise the article below for a college student.

CONTEXT:
The summary will be used for quick study and revision.

INSTRUCTIONS:
1. Write exactly 5 bullet points.
2. Keep each bullet under 20 words.
3. Include the main ideas.
4. Use only information from the article.
5. Avoid repeating ideas.
6. Use simple language.

FORMAT:
Provide exactly 5 bullet points followed by a
"Key takeaway:" sentence.

ARTICLE:
Personal budgeting fails for many beginners because daily small expenses like food delivery, ride-hailing, and recurring subscriptions go untracked until the end of the month. Categorising transactions into fixed needs, variable wants, and savings helps identify spending leaks early. Automating expense tracking with a simple spreadsheet or lightweight app reduces manual effort and highlights which category exceeds 30% of monthly income. Reviewing spending weekly instead of monthly makes it easier to adjust habits before overspending occurs.
```

**Evaluation checklist — 5 points**

- Exactly five bullet points.
- Each bullet is under 20 words.
- Includes a key takeaway.
- Does not introduce outside facts.
- Uses clear, simple language.

**Recorded result:** Weak prompt 2/5; improved prompt 5/5.

**Observation:** Explicit structure and constraints improved the response against the checklist.

---

## Experiment 2 — Categorising Expenses

### Objective
Classify everyday transactions using a fixed set of expense categories.

**Weak prompt**

> Categorise these expenses: Swiggy order, Uber ride, Netflix subscription, Apollo Pharmacy, Myntra shirt.

**Improved prompt**

```text
ROLE:
You are an expense categorisation assistant.

TASK:
Classify each transaction into one category.

ALLOWED CATEGORIES:
Food, Travel, Bills, Shopping, Health, Other.

RULES:
1. Use only the allowed categories.
2. Classify subscriptions as Bills.
3. Classify quick-commerce groceries as Food.
4. Include every supplied transaction.
5. Return valid JSON only.
6. Do not add explanations or text outside the JSON.

TRANSACTIONS:
- Swiggy order
- Uber ride
- Netflix subscription
- Apollo Pharmacy
- Myntra shirt

OUTPUT:
Return a JSON array containing each transaction
and its assigned category.
```

**Evaluation checklist — 5 points**

- All five transactions are included.
- Only allowed categories are used.
- Output is valid JSON.
- No extra explanatory text is included.
- Netflix is categorised as Bills.

**Recorded result:** Weak prompt 1/5; improved prompt 5/5.

**Observation:** A fixed category list and strict JSON requirement made the output more consistent and easier to process.

---

## Experiment 3 — Writing an Email to a Trainer

### Objective
Draft a polite, professional email requesting a project demonstration slot.

**Weak prompt**

> Write an email to my trainer about my project.

**Improved prompt**

```text
ROLE:
You are a professional email-writing assistant.

TASK:
Write an email from student Surendhar B to a
Generative AI trainer.

PURPOSE:
Submit my GitHub portfolio link and request a
project demonstration slot this week.

REQUIREMENTS:
1. Use a polite and professional tone.
2. Include a clear subject line.
3. Keep the email under 120 words.
4. Include the placeholder [GITHUB LINK].
5. Do not invent dates, achievements or other details.
6. Clearly request a demo slot this week.

OUTPUT:
Provide the subject and complete email.
```

**Evaluation checklist — 5 points**

- Includes a subject line.
- Stays under 120 words.
- Includes the GitHub link placeholder.
- Requests a demonstration slot.
- Uses an appropriate tone without inventing facts.

**Recorded result:** Weak prompt 1/5; improved prompt 5/5.

**Observation:** Specifying the recipient, purpose, tone and length reduced ambiguity.

---

## Experiment 4 — Debugging Python Code

### Objective
Identify an API model error and request a minimal, testable correction.

**Weak prompt**

> Fix my code.

```python
client.chat.completions.create(
    model="llama3-8b-8192",
    messages=messages
)
```

**Improved prompt**

```text
ROLE:
You are a Python debugging assistant experienced
with the Groq API.

TASK:
Diagnose and correct the API model error.

ERROR:
The request returns a 404 error because the
requested model is no longer available.

INSTRUCTIONS:
1. Explain the actual cause in under 100 words.
2. Provide the minimally corrected function.
3. Use the model identifier openai/gpt-oss-120b.
4. Include a test input and expected output.
5. The categorisation output must be one of:
   Food, Travel, Bills, Shopping, Health, Other.
6. Do not rewrite unrelated parts of the program.

OUTPUT:
Cause, corrected code, test input and expected output.
```

**Evaluation checklist — 5 points**

- Identifies the real cause.
- Provides corrected code.
- Keeps the correction minimal.
- Includes a test input and expected output.
- Explains the issue in fewer than 100 words.

**Recorded result:** Weak prompt 0/5; improved prompt 5/5.

**Important testing note:** An earlier improved version scored 4/5 because the AI suggested a retired model identifier, `mixtral-8x7b-32768`. The prompt was revised to specify the intended model and permitted categories. The revised version scored 5/5 against the checklist.

**Observation:** Technical constraints matter. A detailed prompt can still produce an incorrect recommendation, so model names and code must be checked.


**Model selection note:** `openai/gpt-oss-120b` was the intended model identifier for this exercise. Model availability depends on the API provider and its current supported models; this change does not guarantee that every 404 error will be resolved.



---

## Experiment 5 — Creating a Slide Outline

### Objective
Generate a concise six-slide outline for a three-minute project demonstration.

**Weak prompt**

> Make slides about my project.

**Improved prompt**

```text
ROLE:
You are a presentation-planning assistant.

TASK:
Create a six-slide outline for a three-minute
demonstration of a Personal Expense Budget Advisor.

PROJECT CONTEXT:
The project is a Streamlit application that uses AI
to categorise expenses and pandas to calculate totals.

REQUIRED SLIDE ORDER:
1. Problem
2. Solution
3. Demo
4. Testing
5. Responsible AI
6. Next Steps

CONSTRAINTS:
1. Create exactly six slides.
2. Give each slide a title.
3. Use no more than two bullets per slide.
4. Do not invent performance numbers or results.
5. Use [ADD RESULT] wherever a real result is needed.

OUTPUT:
Provide the slide number, title and bullet points.
```

**Evaluation checklist — 5 points**

- Exactly six slides.
- Uses the requested slide order.
- Maximum two bullets per slide.
- Includes a Testing slide.
- Does not invent numbers or project results.

**Recorded result:** Weak prompt 1/5; improved prompt 5/5.

**Observation:** Giving the AI a defined presentation sequence and content limits improved the usefulness of the outline.

**Limitation identified:** An AI response suggested a user override or feedback loop that the actual application did not implement. That feature was not treated as an existing project capability.

---

## Experiment 6 — Academic Article Summarisation Across Four AI Tools

### Objective
Compare weak and improved prompts across ChatGPT, Gemini, Claude and Microsoft Copilot.

**Article used**

> Artificial intelligence is changing the way students learn. Online learning platforms provide access to educational resources at any time. AI-powered tools can explain difficult concepts, generate practice questions, and provide personalised feedback. However, students should not depend entirely on AI because it can sometimes produce incorrect information. Teachers continue to play an important role in guiding students and developing critical thinking skills.

**Weak prompt**

```text
Summarise this article.

Article:
Artificial intelligence is changing the way students learn.
Online learning platforms provide access to educational
resources at any time. AI-powered tools can explain
difficult concepts, generate practice questions, and
provide personalised feedback. However, students should
not depend entirely on AI because it can sometimes
produce incorrect information. Teachers continue to play
an important role in guiding students and developing
critical thinking skills.
```

**Improved prompt**

```text
ROLE:
You are an academic summarisation assistant.

TASK:
Summarise the article below for a college student.

CONTEXT:
The summary will be used for quick study and revision.
The reader needs the main ideas without unnecessary details.

ARTICLE:
Artificial intelligence is changing the way students learn.
Online learning platforms provide access to educational
resources at any time. AI-powered tools can explain
difficult concepts, generate practice questions, and
provide personalised feedback. However, students should
not depend entirely on AI because it can sometimes
produce incorrect information. Teachers continue to play
an important role in guiding students and developing
critical thinking skills.

INSTRUCTIONS / CONSTRAINTS:
1. Include exactly 5 bullet points.
2. Keep each bullet under 20 words.
3. Include all major ideas from the article.
4. Do not introduce information not present in the article.
5. Do not repeat the same idea.
6. Use simple and clear language.

FORMAT / AUDIENCE / TONE:
Audience: College students.
Tone: Clear, neutral, educational.
Output: Exactly 5 bullet points followed by one sentence
beginning with "Key takeaway:".
```

### Evaluation method

Four criteria were scored from 1 to 5:
- Relevance
- Format
- Tone
- Accuracy

Maximum score: 20 points per response.

### Recorded results

| AI tool | Weak | Improved |
|---|---:|---:|
| ChatGPT | 19/20 | 18/20 |
| Gemini | 20/20 | 20/20 |
| Claude | 20/20 | 20/20 |
| Microsoft Copilot | 19/20 | 20/20 |

**Key observations**

- ChatGPT's weak response omitted the explicit anytime-access detail. Its improved response duplicated the complete summary, reducing the format score.
- Gemini scored 20/20 for both versions.
- Claude scored 20/20 for both versions.
- Copilot improved from 19/20 to 20/20.
- The improved prompt did not increase every tool's score. A more detailed prompt does not guarantee a better response.

**Overall finding:** Structured instructions helped Copilot, made no score difference for Gemini and Claude, and introduced a formatting problem in ChatGPT's response. Human review remained necessary.

---

## Final Reflection

These six experiments demonstrate that effective prompting is more than adding words to a request. A useful prompt defines the task, supplies relevant context, sets measurable constraints and specifies the expected output.

The experiments also demonstrate that prompt quality alone cannot guarantee correctness. AI responses must be checked for missing information, invented capabilities, outdated technical details and formatting errors.

**Main takeaway:** Better prompts improve control and consistency, but verification remains an essential part of responsible AI use.


