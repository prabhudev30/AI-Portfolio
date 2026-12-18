# 5. Reflection — Generative AI Portfolio

**Name:** B. Prabhudev  
**Programme:** T.I.M.E. Generative AI Programme — Batch TI10  
**Institution:** Sathyabama Institute of Science and Technology

---

## 1. Introduction

Developing this Generative AI portfolio gave me practical experience in applying AI to prompt engineering, software development, document processing and productivity.

Throughout the programme, I experimented with different AI tools, refined prompts, developed AI-assisted applications, evaluated outputs and built a stock-price analysis application.

More importantly, I learned that using AI effectively involves more than generating responses. It requires critical thinking, technical verification, testing and responsibility for the final outcome.

## 2. What AI Did Well

My experiments demonstrated several areas where Generative AI can be useful:

- **Prompt Engineering:** Structured prompts with clear roles, tasks, constraints and output formats helped produce more consistent responses. My invoice extraction experiments demonstrated the value of improving prompt instructions.
- **Expense Categorisation:** Both prompt versions achieved 14/14 in my 14 live test inputs, including refunds with negative amounts and descriptions that could fit multiple categories.
- **Practical Recommendations:** AI generated useful saving suggestions based on expense category totals.
- **AI-Assisted Development:** AI helped me structure application components, improve code, debug issues, prepare automated tests and document functionality.
- **AI-Powered Explanations:** My AI-48 Stock Price Trend Narrator demonstrated how AI can explain historical financial information and calculated statistics in beginner-friendly language.
- **Productivity and Communication:** AI helped organise information, prepare professional content and structure presentation material.

## 3. Where AI Failed

My practical experiments also revealed important limitations:

- **Outdated Model Information:** An AI-generated implementation used the retired Groq model `llama-3.3-70b-versatile`, resulting in a `404 model_not_found` error.
- **Misleading Explanations:** During an expense application demonstration, AI described a monthly budget as an annual budget. Although the numerical values were correct, the explanation was misleading, and my number-checking guard did not detect the wording error.
- **Limited Prompt Improvement:** Changing the expense categorisation prompt from Version 1 to Version 2 did not improve the results on my test set. The small and relatively easy dataset was insufficient to establish a meaningful improvement.
- **Inconsistent Output Formats:** Basic prompts sometimes generated tables and additional explanations instead of the requested structured JSON.
- **Unverified Code:** AI-generated code and explanations sometimes required corrections, additional validation and testing before they could be trusted.

These experiences taught me that AI-generated responses should never be accepted without appropriate verification.

## 4. Key Lessons Learned

The most important lessons I gained from this programme were:

1. **Accuracy requires verification.** A confident AI response can still contain incorrect, outdated or misleading information.

2. **Calculations and explanations should be separated.** Python and pandas should handle numerical calculations, while AI should explain the calculated results. This reduces the risk of AI generating unsupported numerical information.

3. **Testing is more important than impressive scores.** A perfect score on a small test dataset does not establish application reliability.

4. **Prompt improvements must be evidence-based.** Prompt versions should be evaluated using consistent test cases and measurable criteria. Results should be reported honestly, even when an improvement is not achieved.

5. **Privacy must be protected through implementation.** My expense application includes checks to block UPI IDs and account numbers before information reaches the AI service.

6. **Reliable software requires more than generated code.** Input validation, error handling, automated testing, documentation and practical verification are essential.

7. **Human judgement remains essential.** AI can support development and decision-making, but responsibility for the final application remains with its developer.

## 5. What I Would Improve in Future Projects

If I were developing these projects again, I would:

- Verify AI provider documentation and model availability before implementation.
- Use larger and more challenging datasets when evaluating prompts and applications.
- Add checks for misleading wording, context and time periods, in addition to numerical validation.
- Maintain structured test logs throughout development.
- Test missing inputs, invalid values, API failures and unusual user inputs.
- Preserve actual test results and document failures alongside successful outcomes.
- Strengthen application security through input validation and responsible handling of sensitive information.
- Review and understand AI-generated code before integrating it into an application.

## 6. Learning Through My Portfolio Projects

Each portfolio section helped me develop a different practical skill:

| Portfolio Section | Key Learning |
|---|---|
| **1. Prompt Templates** | Designing structured prompts and evaluating prompt performance using measurable criteria. |
| **2. AI Coding Agent** | Applying AI-assisted coding to document extraction, invoice processing, debugging and software testing. |
| **3. Productivity Samples** | Using AI to prepare technical summaries, professional communication and presentation content. |
| **4. AI-48 Stock Price Trend Narrator** | Combining historical financial data, Python calculations, interactive visualisations and AI-generated explanations. |

Together, these projects helped me connect Generative AI concepts with practical software development and understand the importance of accuracy, reliability, privacy and responsible AI usage.

## 7. Conclusion

The T.I.M.E. Generative AI Programme strengthened my understanding of prompt engineering, AI-assisted development and practical AI applications.

Through experimentation and project development, I learned that Generative AI is a powerful tool for improving productivity and supporting software development, but it cannot replace technical understanding, testing or human judgement.

My biggest takeaway is that a successful AI application should do more than generate impressive responses. It should produce reliable results, handle failures appropriately, protect user information and work as intended in practical situations.

I look forward to strengthening my Python, software engineering and Generative AI skills by building more practical applications, exploring emerging technologies and continuously improving my approach to testing and verification.

---

**My Approach:** Build with AI, verify with evidence, improve through experimentation and take responsibility for the final result.
