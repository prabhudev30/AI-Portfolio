# 3. Productivity Samples

I used AI tools to prepare three productivity samples based on my **Stock Price Trend Narrator (AI-48)** mini-project. These samples demonstrate how AI can support technical documentation, professional communication, and project presentations.

I reviewed the generated content against my project documentation, presentation, and available test records. Numerical results and test figures are identified by their respective sources rather than presented as newly verified results.

---

## 3.1 AI-Generated Project Summary

**Source:** [Stock Price Trend Narrator – Project Documentation](../4-ai-mini-project/README.md)

### Project Summary

Stock Price Trend Narrator is a Streamlit application that analyses historical stock-price data and uses AI to explain the results in beginner-friendly language.

**Key capabilities:**

- Accepts historical stock data through the included synthetic sample dataset or user-uploaded CSV files.
- Uses Python and pandas to calculate daily returns, 20-day moving averages, historical volatility, period changes, highs, lows, and volume-related statistics.
- Uses the Groq API with the configured `openai/gpt-oss-120b` model to generate natural-language explanations.
- Supports historical trend narration, comparisons between two stock symbols, financial terminology explanations, and learning questions.
- Sends calculated summary statistics to the AI rather than the complete uploaded CSV.
- Uses input validation and safety checks to restrict unsupported forecasts and investment recommendations.

### Technical Architecture

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | User interface |
| Pandas | Data processing and financial calculations |
| NumPy | Numerical operations |
| Plotly | Interactive visualisations |
| Groq API | AI-generated explanations |
| Pytest | Automated testing |

### Key Takeaway

Python and pandas are responsible for numerical calculations, while AI explains the calculated historical information in accessible language. This separation helps keep the numerical analysis controlled and makes the results easier for beginners to understand.

### Manual Verification

- [x] Project name and purpose checked against project documentation.
- [x] Technology stack checked against project documentation.
- [x] Configured AI model identified.
- [x] Numerical calculations attributed to Python and pandas.
- [x] AI data boundary explained.
- [x] Forecasting and investment-recommendation limitations included.

---

## 3.2 AI-Generated Professional Email

**Purpose:** Share my Generative AI project and published portfolio with my trainer and request a convenient project demonstration slot.

**Subject:** Submission of Generative AI Portfolio and Request for Project Demo

Dear Sir/Madam,

I have completed my Generative AI individual deliverables for Batch TI10.

My mini-project, Stock Price Trend Narrator (AI-48), analyses historical stock data using Python and pandas and uses AI to explain the results in simple language.

Project GitHub: https://github.com/prabhudev30/AI-Stock-Price-Trend-Narrator

My published GitHub portfolio contains my prompt templates, AI-assisted coding work, productivity samples, mini-project documentation, testing evidence, and project reflection.

Portfolio GitHub: https://github.com/prabhudev30/AI-Portfolio

Could you please let me know a convenient time for my project demonstration?

Thank you for your time and guidance.

Regards,  
B. Prabhudev

### Manual Verification

- [x] Project name and GitHub repository checked.
- [x] Published portfolio link included.
- [x] Email describes the actual mini-project.
- [x] Professional tone and concise wording maintained.
- [x] No unsupported project-completion or performance claims added.

---

## 3.3 AI-Generated Presentation Outline

**Topic:** Three-Minute Project Demonstration – Stock Price Trend Narrator

**Source:** `Stock_Price_Trend_Narrator_Pro.pptx`

### Slide 1 – Introduction

- Introduce the Stock Price Trend Narrator mini-project.
- Explain its purpose: turning historical market data into understandable explanations.
- Introduce the project and its GitHub repository.

### Slide 2 – Problem Statement

- Historical stock-market datasets contain large amounts of information.
- Beginners may find charts and financial metrics difficult to interpret.
- Unconstrained AI can produce unsupported forecasts or investment recommendations.
- The project focuses on explaining historical information rather than predicting the market.

### Slide 3 – Proposed Solution

- Load the included synthetic sample dataset or upload a CSV.
- Validate the input columns, dates, and price values.
- Calculate historical metrics using Python and pandas.
- Generate explanations and comparisons using Groq AI.
- Apply safety checks to generated content.

### Slide 4 – Technical Architecture

- Python and pandas perform numerical calculations.
- NumPy supports numerical operations.
- Plotly displays interactive charts.
- Streamlit provides the application interface.
- Groq API provides AI-powered narration.
- Only calculated summary statistics are sent to the AI.

### Slide 5 – Live Demonstration

Demonstrate the following workflow:

1. Select the ALPHA sample dataset.
2. Review the historical price chart and moving average.
3. Examine period change, daily return volatility, and highest closing price.
4. Ask AI to explain the historical movement.

**Sample figures reported in the supplied presentation:**

| Metric | Reported value |
|---|---:|
| Dataset | 300 synthetic trading days |
| Date range | 2 January 2025 – 25 February 2026 |
| Period change | +7.44% |
| Daily return volatility | 1.20% |
| Highest closing price | 139.56 |

These are presentation-reported figures, not newly calculated results for this portfolio update.

### Slide 6 – Testing and Results

**Historical presentation evidence:**

- The supplied presentation reports 39 automated tests.
- The supplied presentation reports 13/13 safety-filter checks.
- Manual checks covered sample data, CSV uploads, two-symbol detection, invalid-file rejection, narration, comparisons, and learning questions.

**Project documentation evidence:**

- The current `4-ai-mini-project/README.md` records 24 passed and 0 failed.
- This is a documented project result, not a fresh test run performed for this portfolio update.

The two reported test counts are retained with their original sources; they should not be treated as directly comparable without reconciling their test scope and run history.

### Slide 7 – Responsible AI and Limitations

- The application does not provide buy, sell, or hold recommendations.
- It does not claim to predict future stock prices.
- The AI receives summary statistics rather than the complete uploaded CSV.
- API keys are kept out of source code.
- Safety checks help restrict unsupported financial statements, but cannot guarantee detection of every unsafe response.

**Remaining verification work:**

- Test timeout and API rate-limit error handling.
- Investigate stock-split edge cases.
- Verify that the deployed Streamlit application matches the latest source code.

A demo URL is listed in the portfolio, but the latest deployment has not been independently verified.

### Slide 8 – Conclusion

- Python and pandas calculate the historical evidence.
- AI explains the results in beginner-friendly language.
- Input validation and output restrictions support responsible AI use.
- Share the project repository and invite questions.

### Manual Verification

- [x] Eight-slide outline follows the supplied presentation structure.
- [x] Project architecture is described.
- [x] Presentation sample figures are identified as reported evidence.
- [x] Testing figures are attributed to their respective sources.
- [x] Responsible-AI principles and limitations are included.
- [x] No unsupported prediction or investment-advice capabilities are claimed.

---

## 3.4 Overall Reflection

These productivity samples demonstrate how I used AI tools to organise, explain, and communicate my Stock Price Trend Narrator project.

The AI-generated project summary helped me present the technical architecture and explain the separation between numerical calculations and AI-generated narration. The professional email provided a structured way to communicate my project work and request a demonstration. The presentation outline helped organise the project into a clear sequence covering the problem, solution, implementation, demonstration, testing, and responsible-AI principles.

One important lesson I learned is that AI-generated content should never be accepted without verification. Technical details, numerical results, test counts, model names, and project links must be checked against the actual implementation and available evidence.

This process also helped me understand that using AI effectively involves more than generating content. It requires reviewing outputs, identifying unsupported claims, correcting inaccuracies, and taking responsibility for the final result.

**My Approach:** Use AI to improve productivity and communication while taking responsibility for verifying the accuracy, reliability, and limitations of the final output.
