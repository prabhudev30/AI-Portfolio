\# Prompt Engineering Portfolio



\*\*B. Prabhudev\*\*

B.E. Electronics and Communication Engineering — Sathyabama Institute of Science and Technology

T.I.M.E. Generative AI Programme — Batch TI10



\## 1. About This Section



This portfolio demonstrates how structured prompts improve the relevance, clarity, accuracy, and usefulness of AI-generated responses.



Each example compares a basic prompt with an improved prompt that specifies context, task, constraints, and output format.



\*\*Evaluation note:\*\* Outputs are illustrative demonstrations. Scores are qualitative self-evaluations, not independently measured benchmark results.



\## 2. Evaluation Method



| Criterion | Points |

|---|---:|

| Relevance | 2 |

| Accuracy and completeness | 3 |

| Clarity and organization | 2 |

| Following instructions | 2 |

| Practical usefulness | 1 |

| \*\*Total\*\* | \*\*10\*\* |



\---



\## Example 1 — Technical Document Summarization



\*\*Objective:\*\* Convert technical information into a clear summary.



\*\*Original prompt:\*\*



"Summarize this technical document."



\*\*Improved prompt:\*\*



"You are a technical documentation assistant. Summarize the supplied document for a third-year engineering student. Explain its purpose, important concepts, technical details, and practical applications. Use simple but technically correct language. Include five key takeaways. Do not invent information. Identify unclear details rather than guessing."



\*\*Demonstration input:\*\* A document explaining how an API accepts a request, validates input, processes data, and returns a response.



\*\*Illustrative basic output:\*\*



"An API receives requests, processes information, and returns responses to applications."



\*\*Illustrative improved output:\*\*



\*\*Purpose:\*\* An API provides a structured way for applications to communicate.



\*\*Main process:\*\*

1\. A client sends a request to an API endpoint.

2\. The server validates the input.

3\. The application processes the request.

4\. The server returns a response.



\*\*Key takeaways:\*\*

\- APIs enable communication between software systems.

\- Input validation helps prevent invalid requests.

\- Responses communicate operation results.

\- Error handling helps manage failures.

\- Documentation helps developers integrate services.



| Version | Self-evaluation |

|---|---:|

| Original | 4/10 |

| Improved | 9/10 |



\*\*Learning:\*\* Specifying the audience, structure, and detail level produces a more useful summary.



\---



\## Example 2 — Python Bug Identification and Correction



\*\*Objective:\*\* Identify a programming error and obtain a minimal, understandable correction.



\*\*Original prompt:\*\*



"Fix this Python code."



\*\*Improved prompt:\*\*



"Act as a Python debugging assistant. Identify the exact cause of the error. Explain why it occurs, provide the smallest safe correction, and show corrected code. Preserve the intended behavior and do not rewrite unrelated sections. Include one test case."



\*\*Demonstration input:\*\*



```python

numbers = \[10, 20, 30]

total = 0



for i in range(len(numbers) + 1):

&#x20;   total += numbers\[i]



print(total)

```



\*\*Illustrative basic output:\*\*



"Change the loop range to `range(len(numbers))`."



\*\*Illustrative improved output:\*\*



\*\*Bug:\*\* The loop attempts to access an index that does not exist.



\*\*Cause:\*\* `range(len(numbers) + 1)` includes an index equal to the list length, causing an `IndexError`.



\*\*Corrected code:\*\*



```python

numbers = \[10, 20, 30]

total = 0



for i in range(len(numbers)):

&#x20;   total += numbers\[i]



print(total)

```



\*\*Expected output:\*\*



```text

60

```



| Version | Self-evaluation |

|---|---:|

| Original | 5/10 |

| Improved | 9/10 |



\*\*Learning:\*\* Requesting the cause, minimal correction, and test case makes debugging easier to verify.



\---



\## Example 3 — Data Analysis and Insights



\*\*Objective:\*\* Extract useful numerical insights from a small dataset.



\*\*Original prompt:\*\*



"Analyze this sales data."



\*\*Improved prompt:\*\*



"Act as a data analysis assistant. Analyze the supplied sales figures. Calculate total sales, average sales, highest value, and lowest value. Identify the main trend using only the supplied data. Present calculations in a table and provide three observations. Do not invent missing values or unsupported explanations."



\*\*Demonstration input:\*\*



| Month | Sales |

|---|---:|

| January | 100 |

| February | 150 |

| March | 120 |

| April | 180 |



\*\*Illustrative basic output:\*\*



"Sales generally increased over the four months, with April recording the highest sales."



\*\*Illustrative improved output:\*\*



| Metric | Result |

|---|---:|

| Total sales | 550 |

| Average monthly sales | 137.5 |

| Highest sales | 180 (April) |

| Lowest sales | 100 (January) |



\*\*Observations:\*\*

1\. April recorded the highest sales.

2\. January recorded the lowest sales.

3\. Sales increased overall from January to April, although March was lower than February.



\*\*Calculation:\*\* Average = (100 + 150 + 120 + 180) / 4 = 137.5.



\*\*Limitation:\*\* Four monthly values do not establish why sales changed or predict future performance.



| Version | Self-evaluation |

|---|---:|

| Original | 4/10 |

| Improved | 9/10 |



\*\*Learning:\*\* Defining calculations and preventing unsupported assumptions improves analytical usefulness.



\---



\## Example 4 — Professional Email Writing



\*\*Objective:\*\* Generate a polite, clear, and professional email.



\*\*Original prompt:\*\*



"Write an email asking for an assignment extension."



\*\*Improved prompt:\*\*



"Act as a professional email-writing assistant. Write a polite email to a college faculty member requesting a two-day extension for an assignment. Briefly explain that I need additional time to complete and review the work properly. Acknowledge the original deadline, make the request respectfully, and thank the faculty member. Keep the email under 150 words. Do not invent personal or medical reasons."



\*\*Illustrative basic output:\*\*



"Hello Sir, I need more time to complete my assignment. Please give me an extension. Thank you."



\*\*Illustrative improved output:\*\*



\*\*Subject: Request for Assignment Extension\*\*



Dear Sir/Madam,



I am writing to respectfully request a two-day extension for submitting the assignment. I would appreciate the additional time to complete the remaining work and review it carefully.



I understand the importance of the original deadline and apologize for requesting an extension. I would be grateful if you could consider my request.



Thank you for your time and understanding.



Regards,

Prabhudev



| Version | Self-evaluation |

|---|---:|

| Original | 5/10 |

| Improved | 9/10 |



\*\*Learning:\*\* Specifying the recipient, purpose, tone, and length produces a more appropriate email.



\---



\## Example 5 — Presentation Outline Generation



\*\*Objective:\*\* Generate a structured presentation plan for an academic audience.



\*\*Original prompt:\*\*



"Make slides about artificial intelligence."



\*\*Improved prompt:\*\*



"Act as a presentation planning assistant. Create an eight-slide outline for a 5–7 minute introductory presentation on Generative AI for undergraduate engineering students. For every slide, provide a title, three concise bullet points, and one suggested visual. Include an introduction, how Generative AI works at a high level, practical applications, benefits, limitations, responsible use, and a conclusion. Use student-friendly language and avoid unsupported statistics."



\*\*Illustrative basic output:\*\*



1\. Introduction to AI

2\. Types of AI

3\. Generative AI

4\. Applications

5\. Advantages

6\. Disadvantages

7\. Future of AI

8\. Conclusion



\*\*Illustrative improved output:\*\*



| Slide | Title | Main content |

|---|---|---|

| 1 | Introduction to Generative AI | Definition, purpose, examples |

| 2 | How It Works | Training data, patterns, generated outputs |

| 3 | Types of Generative AI | Text, image, audio, code |

| 4 | Engineering Applications | Coding assistance, prototyping, documentation |

| 5 | Benefits | Productivity, creativity, faster exploration |

| 6 | Limitations | Hallucinations, bias, privacy, accuracy |

| 7 | Responsible Use | Verification, data protection, human review |

| 8 | Conclusion | Key takeaways and future learning |



\*\*Suggested visuals:\*\* AI workflow diagram, text-generation example, image-generation example, engineering application icons, and a responsible-use checklist.



| Version | Self-evaluation |

|---|---:|

| Original | 5/10 |

| Improved | 9/10 |



\*\*Learning:\*\* Defining the audience, duration, slide count, and required content makes presentation planning more organized.



\---



\## 3. Overall Comparison



| Example | Original | Improved |

|---|---:|---:|

| Technical summarization | 4/10 | 9/10 |

| Python debugging | 5/10 | 9/10 |

| Data analysis | 4/10 | 9/10 |

| Professional email | 5/10 | 9/10 |

| Presentation planning | 5/10 | 9/10 |

| \*\*Average\*\* | \*\*4.6/10\*\* | \*\*9/10\*\* |



\*Scores are qualitative self-evaluations for demonstration purposes, not independently measured benchmark results.\*



\## 4. Prompt Engineering Techniques Demonstrated



\- \*\*Role assignment:\*\* Define the role the AI should perform.

\- \*\*Context:\*\* Explain the audience and purpose.

\- \*\*Task clarity:\*\* State exactly what the AI should produce.

\- \*\*Output formatting:\*\* Specify headings, tables, lists, or code.

\- \*\*Constraints:\*\* Set limits and prevent unsupported assumptions.

\- \*\*Verification:\*\* Request calculations, explanations, or test cases.



\## 5. Key Learning Outcomes



Through these examples, I learned that effective prompt engineering involves more than asking a simple question.



Providing context, defining the task, specifying the expected format, and setting constraints can improve the relevance and usefulness of AI-generated responses.



I also learned to evaluate AI-generated content critically, verify important information, and avoid assuming that every AI response is correct.



\## 6. Author



\*\*B. Prabhudev\*\*

B.E. Electronics and Communication Engineering

Sathyabama Institute of Science and Technology, Chennai

T.I.M.E. Generative AI Programme — Batch TI10
