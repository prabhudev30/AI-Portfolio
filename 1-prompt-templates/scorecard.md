# AI Prompt Engineering — Evaluation Scorecard
## Measured Results, Scoring Rules and Cross-Tool Analysis

**Prepared by:** B. Prabhudev  
**Programme:** T.I.M.E. Generative AI Programme — Batch TI10  
**Evaluation date:** 17 December 2026

---

## 1. Executive Summary

Six prompt-engineering experiments compared vague instructions with more structured prompts.

The first five experiments used a five-point task-specific checklist. The sixth experiment compared two prompts across four AI tools using four criteria scored out of five.

### Results at a glance

| Experiment | Weak | Improved |
|---|---:|---:|
| 1. Article summary | 2/5 | 5/5 |
| 2. Expense categorisation | 1/5 | 5/5 |
| 3. Trainer email | 1/5 | 5/5 |
| 4. Python debugging | 0/5 | 5/5 |
| 5. Slide outline | 1/5 | 5/5 |

**Experiments 1–5 total:** 5/25 for weak prompts; 25/25 for improved prompts.

**Important:** These are checklist totals across five different tasks, not a universal measure of AI capability.

---

## 2. Scoring Method — Experiments 1–5

Each task used five specific requirements. Each satisfied requirement earned one point.

| Score | Meaning |
|---:|---|
| 0/5 | None of the requirements satisfied |
| 1/5 | One requirement satisfied |
| 2/5 | Two requirements satisfied |
| 3/5 | Three requirements satisfied |
| 4/5 | Four requirements satisfied |
| 5/5 | All five requirements satisfied |

The criteria differed by task. For example, the expense task checked JSON validity and category restrictions, while the email task checked tone and word count.

### Experiment-level comparison

<escape>| Experiment | Weak | Improved | Difference |
|---|---:|---:|---:|
| Article summary | 2/5 | 5/5 | +3 |
| Expense categorisation | 1/5 | 5/5 | +4 |
| Trainer email | 1/5 | 5/5 | +4 |
| Python debugging | 0/5 | 5/5 | +5 |
| Slide outline | 1/5 | 5/5 | +4 |
| **Total** | **5/25** | **25/25** | **+20** |</escape>

---

## 3. Experiment 6 — Four-Tool Scorecard

### Scoring criteria

Each criterion received a score from 1 to 5.

| Criterion | What was evaluated |
|---|---|
| Relevance | Whether the response addressed the requested task |
| Format | Whether the requested structure was followed |
| Tone | Whether the language suited the intended audience |
| Accuracy | Whether the response represented the source article correctly |

Maximum score per response: 20.

### Full recorded results

| Tool | Prompt type | Relevance | Format | Tone | Accuracy | Total |
|---|---|---:|---:|---:|---:|---:|
| ChatGPT | Weak | 5 | 5 | 5 | 4 | **19/20** |
| ChatGPT | Improved | 5 | 3 | 5 | 5 | **18/20** |
| Gemini | Weak | 5 | 5 | 5 | 5 | **20/20** |
| Gemini | Improved | 5 | 5 | 5 | 5 | **20/20** |
| Claude | Weak | 5 | 5 | 5 | 5 | **20/20** |
| Claude | Improved | 5 | 5 | 5 | 5 | **20/20** |
| Copilot | Weak | 5 | 5 | 5 | 4 | **19/20** |
| Copilot | Improved | 5 | 5 | 5 | 5 | **20/20** |

### Weak versus improved prompt

| AI tool | Weak | Improved | Change |
|---|---:|---:|---:|
| ChatGPT | 19/20 | 18/20 | -1 |
| Gemini | 20/20 | 20/20 | 0 |
| Claude | 20/20 | 20/20 | 0 |
| Copilot | 19/20 | 20/20 | +1 |

**Combined scores:** Weak prompts 78/80; improved prompts 78/80.

The combined score is unchanged. This is an important finding: more detailed prompts did not automatically improve the numerical score across all tools.


**Evaluation consistency:** The same four criteria and 1–5 scoring scale were applied to all four AI tools. Scores were assigned through manual review of the recorded responses against the stated criteria. These scores represent this exercise's evaluation, not an independently validated benchmark.

---

## 4. What the Results Show

### Improvements observed

- The first five task-specific experiments recorded higher checklist scores for the improved prompts.
- Explicit categories and JSON requirements helped constrain expense classification.
- Clear role, context and output instructions helped structure email and presentation tasks.
- Naming the intended API model reduced ambiguity in the debugging task.

### Limitations observed

- ChatGPT duplicated its improved summary, lowering its format score.
- Gemini and Claude already scored the maximum on the weak prompt, leaving no room for numerical improvement.
- Copilot improved by one point.
- An earlier debugging prompt suggested a retired model identifier and needed revision.
- A presentation response suggested a feature that the actual project did not implement.

### Interpretation

The results support the usefulness of structured prompts for controlling output. They do not prove that improved prompts always outperform weak prompts across every AI tool or task.

---

## 5. Responsible Evaluation Notes

1. Scores represent this specific set of tests, not a universal AI benchmark.
2. The first five experiments use task-specific binary checklist points.
3. Experiment 6 uses four subjective criteria, each scored from 1 to 5.
4. Scores should not be compared directly across these two methods.
5. The tests were conducted on 17 December 2026.
6. The portfolio records observed responses and identified limitations; it does not claim independent scientific validation.
7. Human review is necessary before using AI-generated code, factual claims or project descriptions.

---

## 6. Final Conclusion

Structured prompting can improve clarity, consistency and control over AI-generated responses. However, the fourth and sixth experiments also demonstrate that detailed instructions do not eliminate errors.

The strongest approach is to combine clear prompting with measurable evaluation and human verification.

**Final takeaway:** Prompt engineering improves how we communicate with AI; critical evaluation determines whether its output is trustworthy.


