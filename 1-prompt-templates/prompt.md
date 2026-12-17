\# Invoice Extraction — Prompt Engineering Experiment



\*\*Name:\*\* B. Prabhudev

\*\*Programme:\*\* T.I.M.E. Generative AI Programme — Batch TI10

\*\*Experiment date:\*\* 17 December 2026



\## 1. Objective



Compare a basic invoice-extraction prompt with a structured prompt across AI tools. Evaluate whether the improved prompt produces more consistent, accurate, and machine-readable results.



\## 2. Test Invoice



```text

Invoice Number: INV-TEST-3001

Invoice Date: 17-12-2026

Due Date: 31-12-2026

Customer Name: Ananya Rao

Customer Email: ananya.test@example.com

Description: Website maintenance

Subtotal: INR 10,000

GST: INR 1,800

Total Amount: INR 11,800

```



Expected arithmetic validation: INR 10,000 + INR 1,800 = INR 11,800.



\## 3. Original Prompt



```text

Extract the details from this invoice:



Invoice Number: INV-TEST-3001

Invoice Date: 17-12-2026

Due Date: 31-12-2026

Customer Name: Ananya Rao

Customer Email: ananya.test@example.com

Description: Website maintenance

Subtotal: INR 10,000

GST: INR 1,800

Total Amount: INR 11,800

```



\## 4. Improved Prompt



```text

ROLE:

You are a professional invoice data extraction assistant.



TASK:

Extract and validate the invoice details provided below.



CONTEXT:

This is a test for an AI Coding \& Document Extraction Agent.



INSTRUCTIONS / CONSTRAINTS:

1\. Extract invoice number, invoice date, due date, customer name, customer email, description, subtotal, GST and total amount.

2\. Do not invent missing information.

3\. Do not add calculations that are not requested.

4\. Verify whether subtotal + GST equals total amount.

5\. Report missing fields or validation failures clearly.

6\. Preserve the original values.



FORMAT / AUDIENCE / TONE:

Return valid JSON only.

Use clear field names.

Include a validation\_status field and validation\_errors array.

Do not add explanations outside the JSON.



INVOICE:

Invoice Number: INV-TEST-3001

Invoice Date: 17-12-2026

Due Date: 31-12-2026

Customer Name: Ananya Rao

Customer Email: ananya.test@example.com

Description: Website maintenance

Subtotal: INR 10,000

GST: INR 1,800

Total Amount: INR 11,800

```



\## 5. AI Tool Results



\### 5.1 ChatGPT



\*\*Original prompt — observed result\*\*



The response presented the extracted information in a Markdown table. It also calculated the GST percentage and added a 14-day payment-window observation. The result was not JSON-only.



\*\*Improved prompt — observed result\*\*



The response returned the requested JSON structure:



```json

{

&#x20; "invoice\_number": "INV-TEST-3001",

&#x20; "invoice\_date": "17-12-2026",

&#x20; "due\_date": "31-12-2026",

&#x20; "customer\_name": "Ananya Rao",

&#x20; "customer\_email": "ananya.test@example.com",

&#x20; "description": "Website maintenance",

&#x20; "subtotal": "INR 10,000",

&#x20; "gst": "INR 1,800",

&#x20; "total\_amount": "INR 11,800",

&#x20; "validation\_status": "valid",

&#x20; "validation\_errors": \[]

}

```



\### 5.2 Google Gemini



\*\*Original prompt — observed result\*\*



The response presented the extracted information in a table. It displayed GST as `INR 1,800 (18%)`, rather than preserving only the original value.



\*\*Improved prompt — observed result\*\*



Gemini displayed the requested fields in its JSON/tree view, with `validation\_status` set to `valid` and `validation\_errors` empty. The JSON shown in the interface matched the expected invoice values.



\*Evidence note: This is a transcription of the displayed result, not a separately saved raw JSON response.\*



\### 5.3 Microsoft Copilot



\*\*Status:\*\* Pending — actual original-prompt and improved-prompt outputs have not yet been added.



\### 5.4 Other AI Tools



Add a separate subsection for each additional AI tool only after collecting its actual outputs. Do not fill in results or scores from assumptions.



\## 6. Observations



1\. The original prompt communicated the task but did not specify a strict output format.

2\. The improved prompt clearly defined the role, task, constraints, required fields and output format.

3\. The observed ChatGPT improved-prompt response followed the requested JSON structure.

4\. Gemini's improved-prompt result displayed the expected values and validation fields.

5\. The original-prompt responses included additional information that was not requested.

6\. Structured instructions make the expected output easier to evaluate and reuse.



\## 7. Limitations and Evidence



\- Results in this document are limited to the outputs actually observed and recorded above.

\- Copilot and any other unrecorded tool results remain pending.

\- No unsupported numerical performance claims are made.

\- Scoring should be performed using the reproducible checklist and Python code in `scorecode.md`.

\- The experiment uses a test invoice and does not establish accuracy on all real-world invoices.



\## 8. Conclusion



The experiment demonstrates that a structured prompt can improve output consistency and format compliance for invoice extraction. The improved prompt explicitly requests JSON, preserves source values and checks the invoice arithmetic. Further tool comparisons should be added only after their actual outputs have been collected.
