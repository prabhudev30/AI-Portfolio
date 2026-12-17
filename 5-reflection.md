\# 5. Reflection — Generative AI Portfolio



\*\*Name:\*\* B. Prabhudev

\*\*Course:\*\* T.I.M.E. Generative AI Programme — Batch TI10

\*\*Institution:\*\* Sathyabama Institute of Science and Technology



\## 1. Introduction



Working on this Generative AI portfolio helped me understand how AI tools can support software development, problem-solving, document processing and productivity. I used AI tools to improve prompts, assist with coding, analyse outputs, prepare content and develop AI-based applications.



The experience taught me that using AI is not simply about getting an answer. It is also about checking accuracy, testing the result, identifying limitations and taking responsibility for the final outcome.



\## 2. What AI Did Well



\- \*\*Prompt engineering:\*\* Structured prompts with a clear role, task, constraints and output format helped produce more consistent responses. My invoice extraction experiment demonstrated the difference between a basic prompt and an improved prompt.

\- \*\*Expense categorisation:\*\* In my 14 live test inputs, both prompt versions achieved 14/14, including refunds with negative amounts and descriptions that could fit two categories.

\- \*\*Practical recommendations:\*\* AI generated clear and useful saving suggestions based on expense category totals.

\- \*\*Coding assistance:\*\* AI helped me structure application components, including validation, pandas calculations, Streamlit screens, automated tests and documentation.

\- \*\*AI-powered explanations:\*\* The AI-48 Stock Price Trend Narrator demonstrated how AI can turn historical financial data and calculated statistics into understandable explanations.

\- \*\*Productivity:\*\* AI helped me organise information, prepare written content and structure presentation material.



\## 3. Where AI Failed



\- \*\*Outdated model information:\*\* AI-generated code used the Groq model name `llama-3.3-70b-versatile`, which had been retired. The application returned a `404 model\_not\_found` error.

\- \*\*Incorrect wording:\*\* During the expense application's live demonstration, the AI described a monthly budget as an annual budget. Although the numerical values were correct, the explanation was misleading. My number-checking guard did not identify this wording error.

\- \*\*Limited prompt evaluation:\*\* Changing the expense categorisation prompt from version 1 to version 2 did not improve the results on my test set. The test set was small and relatively easy, so it was not sufficient to demonstrate a meaningful improvement.

\- \*\*Output-format inconsistency:\*\* Basic prompts sometimes produced tables and additional explanations instead of the requested structured JSON.

\- \*\*Need for verification:\*\* AI-generated code and explanations sometimes required corrections, testing and additional validation before they could be trusted.



\## 4. What I Learned



1\. \*\*AI output must be verified.\*\* A confident response can still contain incorrect, outdated or misleading information.

2\. \*\*Separate calculations from language generation.\*\* Normal code using pandas should handle numerical calculations, while AI should explain the results in natural language. This reduces the risk of AI inventing numbers.

3\. \*\*Testing matters more than impressive scores.\*\* A perfect score on a small and easy test set does not prove that an application is reliable.

4\. \*\*Prompt engineering needs evidence.\*\* An improved prompt should be evaluated using the same test cases and measurable criteria. A change that produces no improvement should be reported honestly.

5\. \*\*Privacy must be enforced in code.\*\* My expense application includes checks to block UPI IDs and account numbers before information reaches the AI service.

6\. \*\*Software development requires more than generated code.\*\* Validation, error handling, automated testing, documentation and actual application checks are essential.

7\. \*\*Human review remains important.\*\* AI can assist with development and decision support, but the developer remains responsible for the final application.



\## 5. What I Would Do Differently



\- Verify current model names and API documentation before integrating an AI provider.

\- Build a larger and more challenging test dataset before comparing prompt versions.

\- Add checks for incorrect wording, context and time periods, not just numerical values.

\- Maintain a test log from the beginning of each project.

\- Test missing inputs, invalid values, API failures and unusual user inputs.

\- Preserve actual test outputs and document failures instead of reporting only successful results.

\- Improve application security by validating inputs and preventing sensitive information from being sent to external AI services.

\- Review AI-generated code before integrating it into a project.



\## 6. Overall Learning from My Portfolio Projects



My portfolio gave me practical experience with different uses of Generative AI:



\- \*\*Prompt Templates:\*\* I learned to create structured prompts and compare original and improved versions using measurable criteria.

\- \*\*AI Coding Agent:\*\* I gained experience working with AI-assisted coding, application functionality, debugging and software testing.

\- \*\*Productivity Tasks:\*\* I explored how AI can support summarisation, professional communication and presentation preparation.

\- \*\*AI-48 Stock Price Trend Narrator:\*\* I learned how historical financial data, Python calculations and AI-generated explanations can work together in an application.



These projects helped me connect Generative AI concepts with practical software development. They also showed me the importance of accuracy, reliability, privacy and responsible AI usage.



\## 7. Conclusion



This programme improved my understanding of prompt engineering, AI-assisted development and practical Generative AI applications. I learned that AI is a powerful development assistant, but it is not a replacement for technical understanding, testing or human judgement.



My biggest takeaway is that a successful AI application is not defined only by how well it generates responses. It must also produce accurate results, handle failures, protect user information and work reliably in real situations.



I plan to continue improving my Python, software engineering and Generative AI skills by building more practical projects and evaluating them with stronger testing methods.
