# Trinamix-OA-Submission


# Supply Chain Governance & Performance Chatbot
**Candidate:** Sahil Ahmed  
**Role / Assessment:** Trinamix Online Assessment – Case Study Solution

---

## 🛠️ System Architecture & Engineering Overview
This solution delivers a robust, production-ready Retrieval-Augmented Generation (RAG) pipeline built using **Flowise** and powered by the **Google Gemini-2.5-Flash** reasoning engine. 

The architecture is deliberately engineered to handle two distinct types of enterprise inputs concurrently:
1. **Qualitative Data:** Unstructured regulatory text from the `SupplyChain_Governance_Policy.pdf`.
2. **Quantitative Data:** Structured operational metrics from the supplier performance dataset.

### The Pre-Processing / ETL Strategy
Vector stores excel at semantic text matching but are fundamentally flawed when performing large-scale numerical aggregations (e.g., executing sums or calculating averages across thousands of raw data rows). 

To bypass this structural limitation and prevent the AI from hallucinating math, an **ETL (Extract, Transform, Load)** approach was implemented:
* Raw data from the provided `supplier_performance_data.csv` was pre-processed into a localized deterministic summary file (`analytics_summary.txt`).
* This processed data was ingested alongside the governance PDF into a unified embedding pipeline (`gemini-embedding-001`) and indexed within an **In-Memory Vector Store**.
* This approach ensures the chatbot delivers mathematically absolute metrics, while seamlessly cross-referencing qualitative rules (such as regional concentration limits).

---

## 🧩 Flowise Blueprint Configuration (8-Block Setup)
The exported JSON contains a highly stable, deterministic 8-block architecture:

1. **Pdf File Loader:** Ingests the core compliance and governance framework document.
2. **Recursive Character Text Splitter:** Configured with `Chunk Size: 1000` and `Chunk Overlap: 200`. *Note: This is strictly applied to the PDF to manage token limits. The text file bypasses this splitter to ensure calculated metrics are not accidentally fractured across chunks.*
3. **Text File Loader:** Ingests the pre-aggregated supplier performance data summary.
4. **Google Gemini Embedding:** Generates high-fidelity vector representations utilizing `gemini-embedding-001`.
5. **In-Memory Vector Store:** Functions as the operational knowledge base, combining structured and unstructured text vectors.
6. **Google Gemini Chat Model:** Configured with `Temperature: 0` for completely rigid, factual, and deterministic outputs.
7. **Buffer Memory:** Holds localized short-term conversational context.
8. **Conversational Retrieval QA Chain:** The core execution block processing user inputs against vector data and state memory.

---

## 🚀 Verification & Test Suite
The system was validated against a testing array to verify data cross-referencing and rule application:

* **Data Integrity Check:** Extracting localized component metrics.
* **Policy Boundary Check:** Identifying precise qualification terms for the volume rebate program.
* **Compliance Audit Check:** Retrieving lowest-performing metrics and routing them through documented governance response tracks.
* **The Composite Challenge:** Dynamically mapping the highest regional PO value against the PDF’s concentration limit threshold to evaluate breaches.
