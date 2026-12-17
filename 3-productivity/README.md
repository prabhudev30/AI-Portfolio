# 3. Productivity Samples



I used AI tools to prepare productivity samples based on my **Stock Price Trend Narrator (AI-48)** mini-project. These samples demonstrate how AI can help summarise technical work, prepare professional communication, and organise a project presentation.



I reviewed the project details against my presentation and available project records. Reported test figures are identified as reported evidence rather than new test runs.



---



### 3.1 AI-Generated Project Summary



**Source:** `../4-ai-mini-project/` — Stock Price Trend Narrator project documentation.



**Summary:**



- Accepts historical stock data through the built-in global dataset, sample dataset, or a user's CSV upload.

- Uses Python and pandas to calculate daily returns, 20-day moving averages, volatility, period changes, highs, lows, and volume.

- Uses the Groq API with the configured `openai/gpt-oss-120b` model to generate natural-language explanations.

- Supports historical trend narration, comparisons between two stock symbols, financial terminology explanations, and learning questions.

- Sends summary statistics to the AI instead of the complete uploaded CSV.

- Includes input validation and safety checks to prevent unsupported forecasts and investment recommendations.



**Key Takeaway:**



Python and pandas handle numerical calculations, while AI explains the calculated historical information in beginner-friendly language. This separation helps keep numerical analysis controlled and explanations understandable.



**Manual Verification:**



- [x] Project name and purpose match the presentation.

- [x] Technology stack matches the presentation.

- [x] Configured AI model matches the presentation.

- [x] Numerical analysis is performed using Python and pandas.

- [x] The AI is restricted from providing price predictions or buy, sell, or hold recommendations.

- [x] The data boundary is described accurately.



---



### 3.2 AI-Generated Professional Email



**Purpose:** Share my Generative AI project and portfolio with my trainer and request a convenient project demonstration slot.



**Subject:** Submission of Generative AI Portfolio and Request for Project Demo



Dear Sir/Madam,



I have prepared my Generative AI individual deliverables for Batch TI10.



My mini-project, **Stock Price Trend Narrator (AI-48)**, analyses historical stock data using Python and pandas and uses AI to explain the results in simple language.



My project repository is available here:



**Project GitHub:** https://github.com/prabhudev30/AI-Stock-Price-Trend-Narrator



I am also preparing my GitHub portfolio containing my prompt templates, AI-assisted coding work, productivity samples, mini-project, testing evidence, and reflection.



Could you please let me know a convenient time for my project demonstration?



Thank you for your time and guidance.



Regards,

**B. Prabhudev**



**Manual Verification:**



- [x] Project name and GitHub username are correct.

- [x] Email describes the actual mini-project.

- [x] No unsupported claims about portfolio completion are made.

- [x] The email is professional and concise.

- [ ] Add the final portfolio URL after the portfolio repository is published.



---



### 3.3 AI-Generated Presentation Outline



**Topic:** 3-Minute Project Demonstration – Stock Price Trend Narrator



**Source:** `Stock_Price_Trend_Narrator_Pro.pptx`



#### Slide 1 – Introduction



- Introduce the Stock Price Trend Narrator mini-project.

- Explain that it converts historical market data into understandable explanations.

- Introduce the project owner and GitHub repository.



#### Slide 2 – Problem



- Historical stock-market datasets contain large amounts of information.

- Beginners may find charts and financial metrics difficult to interpret.

- Unconstrained AI can generate unsupported forecasts or investment recommendations.

- The project aims to explain historical data rather than predict the market.



#### Slide 3 – Solution



- Users can select global data, a sample dataset, or upload a CSV.

- The application validates columns, dates, and price values.

- Python calculates historical metrics.

- Groq AI generates explanations and comparisons.

- Safety checks are applied before generated content is displayed.



#### Slide 4 – Technical Architecture



- Python and pandas perform numerical calculations.

- NumPy supports numerical operations.

- Plotly displays interactive charts.

- Streamlit provides the application interface.

- Groq API provides AI narration.

- The AI receives summary statistics instead of the complete uploaded CSV.



#### Slide 5 – Live Demonstration



- Select the ALPHA sample dataset.

- Review the historical price chart and moving average.

- Examine the period change, daily return volatility, and highest closing price.

- Ask AI to explain the historical movement.



**Sample figures from the presentation:**



- Dataset: 300 synthetic trading days.

- Date range: 2 January 2025 – 25 February 2026.

- Period change: +7.44%.

- Daily return volatility: 1.20%.

- Highest close: 139.56.



#### Slide 6 – Testing and Results



- The presentation reports 39 automated tests.

- The presentation reports 13/13 safety-filter checks.

- Manual checks include sample data, CSV uploads, two-symbol detection, invalid-file rejection, narration, comparisons, and learning questions.

- These figures are reported in the supplied presentation and should be checked against the final submitted version.



#### Slide 7 – Responsible AI



- No buy, sell, or hold recommendations.

- No stock-price predictions.

- AI receives summary statistics rather than the complete CSV.

- API keys are kept out of source code.

- Remaining work includes testing timeout and rate-limit errors, handling stock-split edge cases, and redeploying the latest changes.



#### Slide 8 – Conclusion



- Python and pandas calculate the evidence.

- AI explains the results in plain language.

- Input validation and output restrictions support responsible AI use.

- Share the GitHub project and invite questions.



**Manual Verification:**



- [x] Presentation follows the eight-slide project structure.

- [x] Project architecture matches the supplied presentation.

- [x] Sample dataset figures match the presentation.

- [x] Responsible-AI limitations are included.

- [x] Testing figures are identified as reported results.

- [x] No market predictions or investment recommendations are presented as project capabilities.



---



### 3.4 Overall Reflection



These productivity samples demonstrate how I used AI tools to organise and communicate my Stock Price Trend Narrator project.



The AI-generated project summary helped present the technical architecture and explain the separation between numerical calculations and AI-generated narration. The professional email provided a clear way to communicate my project work and request a demonstration. The presentation outline organised the project into a structured explanation covering the problem, solution, implementation, demonstration, testing, and responsible-AI principles.



One important lesson I learned is that AI-generated content must be checked against the actual implementation and available evidence. Technical details, numerical results, test counts, model names, and project links should not be accepted without verification.



**My Approach:** Use AI to improve productivity and communication while taking responsibility for checking the accuracy of the final output.
