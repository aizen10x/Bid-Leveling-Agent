# Bid-Leveling-Agent

**AI-Powered Vendor Bid Comparison and Procurement Risk Analysis**

An evidence-backed AI procurement assistant that helps organizations analyze vendor quotations, identify hidden exclusions, compare commercial offers, and make better-informed purchasing decisions.

---

## Problem Statement

Comparing multiple vendor quotations manually is time-consuming and error-prone.

Different vendors often present their bids using different formats, pricing structures, terms, and conditions.

Important details such as missing scope items, hidden exclusions, delivery delays, and additional costs can be overlooked during manual comparison.

## Our Solution

Bid-Leveling-Agent automates the vendor bid analysis process using AI-powered document extraction, evidence verification, and structured comparison.

The system analyzes vendor quotations against a Request for Quotation (RFQ) and produces transparent, evidence-backed findings.

## Core Features

- **PDF Document Extraction:** Extract information from RFQ and vendor quotation PDFs.
- **AI-Powered Analysis:** Identify prices, quantities, technical specifications, exclusions, and commercial conditions.
- **RFQ vs Bid Comparison:** Compare vendor offers requirement by requirement.
- **Evidence Verification:** Verify extracted findings against original PDF text and page references.
- **Risk Detection:** Identify missing requirements, exclusions, delivery risks, and unclear conditions.
- **Price Analysis:** Compare quoted prices and identify pricing gaps without inventing missing values.
- **Vendor Recommendation:** Generate explainable recommendations based on evidence and defined evaluation criteria.
- **Human Review:** Flag uncertain or unverified findings for manual verification.

## How It Works

1. Upload the RFQ document.
2. Upload multiple vendor quotation PDFs.
3. Extract relevant information using AI.
4. Verify findings against original documents.
5. Compare each vendor against RFQ requirements.
6. Identify commercial and technical risks.
7. Generate an evidence-backed comparison and recommendation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Anthropic Claude API | AI-powered document analysis |
| Pydantic | Structured data validation |
| PyPDF | PDF text extraction |
| Pandas | Data comparison |
| Streamlit | User interface |
| ReportLab | Synthetic PDF generation |
| Pytest | Automated testing |
| MCP | AI tool integration |

## Project Architecture

RFQ + Vendor PDFs  
↓  
Document Extraction  
↓  
Evidence Verification  
↓  
Bid Leveling Engine  
↓  
Risk Analysis  
↓  
Vendor Recommendation  
↓  
Structured Results

## Repository Structure

```text
Bid-Leveling-Agent/
├── data/
│   ├── rfq/
│   ├── set_a/
│   ├── set_b/
│   └── answer_keys/
├── src/
├── tests/
├── docs/
├── app.py
├── server_mcp.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Evaluation Metrics

The project will be evaluated using:

- Precision and Recall of issue detection
- Evidence and citation accuracy
- Number of unsupported or fabricated findings
- Processing time per analysis
- API cost per run

## Reliability and Safety

- Every finding should include traceable source evidence.
- Missing prices must never be treated as zero.
- Unsupported information must not be presented as fact.
- Uncertain findings must be flagged for human review.
- API credentials must remain outside version control.

## Test Data

Initial test documents will use synthetic vendor names and fictional quotations.

Independent test datasets will be used to evaluate the system without tuning specifically for the test cases.

## Project Status

**Development in Progress**

Features and evaluation results will be updated as implementation and testing are completed.

## Future Scope

- Support for additional procurement categories
- Advanced table extraction
- Improved scanned PDF processing
- Enterprise procurement integrations
- More advanced risk analysis

---

**Built as a hackathon project focused on reliable AI-powered procurement intelligence.**
