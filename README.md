# MDI AI Capstone: Evaluating Source-Grounded Question Answering in a Generative AI Nonprofit Document Assistant using AI Observability Tools

**University of Rochester | Simon Business School**  
**Program:** Master of Science in Business Analytics & Applied AI  
**Course:** GBA 475P — Capstone Project  
**Academic Term:** Fall 2026  
**Sponsor Organization:** Mission Document Intelligence AI, LLC (MDI AI)  
**Project:** AI Nonprofit Document Assistant  
**Development Environment:** Visual Studio Code (VS Code), Python, Streamlit  
**AI Evaluation & Observability Tools:** Arize Phoenix, DeepEval  
**Data Visualization:** Tableau  

---

## 1. Project Overview

This capstone project evaluates the **accuracy, source-grounded faithfulness, answer relevancy, and response latency** of the **AI Nonprofit Document Assistant**, a generative AI application developed by **Mission Document Intelligence AI, LLC (MDI AI)**. The application uses a **hybrid Retrieval-Augmented Generation (RAG)** pipeline to retrieve information from nonprofit organizational documents and generate responses grounded in retrieved content.

The broader MDI AI platform is designed to support three interconnected nonprofit workflows:
* **Document Management:** Organizing and accessing nonprofit organizational knowledge.
* **Document Creation:** Generating drafts of nonprofit documents using organizational context.
* **Document Intelligence:** Retrieving, interpreting, and answering questions about organizational documents. *(This capstone focuses specifically on evaluating source-grounded question answering).*

> **Project Scope Note:** The existing Streamlit-based RAG application was developed prior to the capstone. The **primary new technical and analytical contribution** of this project is the integration of AI observability and evaluation tools, the development of a structured testing methodology, and the quantitative analysis of the RAG system's performance.

---

## 2. Business Problem Statement & Objectives

Nonprofit organizations frequently manage large collections of strategic plans, program evaluations, policies, operational manuals, volunteer records, and advocacy documents. Retrieving accurate information across multiple files requires considerable administrative effort. While generative AI can accelerate retrieval and summarization, unverified outputs may contain **factual inaccuracies, unsupported statements, incomplete answers, or incorrect citations**—creating compliance and reporting risks for evidence-based nonprofits.

### Primary Business Objective
Evaluate the reliability of the AI Nonprofit Document Assistant's hybrid RAG pipeline in answering questions using nonprofit organizational documents by addressing four core questions:
1. **Faithfulness:** How consistently are generated answers supported by retrieved organizational documents?
2. **Answer Relevancy:** How relevant are generated answers to users' questions?
3. **Latency:** How quickly does the language model generate responses?
4. **System Diagnostics:** What limitations and opportunities for improvement can be identified through AI observability and evaluation?

---

## 3. Technology Stack & Architecture

| Technology | Role |
| :--- | :--- |
| **Python** | Primary programming language |
| **Visual Studio Code** | Local development and debugging environment |
| **Streamlit** | Web application and evaluation dashboard |
| **OpenAI API** | Language model inference and embeddings |
| **Hybrid RAG** | Document retrieval and source-grounded answer generation |
| **Arize Phoenix** | AI observability, tracing, and latency monitoring |
| **DeepEval** | Automated LLM evaluation |
| **Tableau** | Business analytics and results visualization |
| **GitHub** | Version control and technical artifact repository |

### Technical Architecture

```text
Nonprofit PDF Documents
          │
          ▼
Document Processing and Indexing
          │
          ▼
Hybrid RAG Retrieval Pipeline
          │
          ▼
Relevant Document Context
          │
          ▼
OpenAI Language Model
          │
          ▼
Source-Grounded Answer
          │
          ├──────────────────────┐
          │                      │
          ▼                      ▼
    Arize Phoenix            DeepEval
    Observability            Evaluation
          │                      │
          └───────────┬──────────┘
                      │
                      ▼
              Evaluation Results
                      │
             ┌────────┴────────┐
             │                 │
             ▼                 ▼
       Streamlit           Tableau
       Dashboard           Dashboard
```

**Arize Phoenix** captures observable model activity and execution traces, while **DeepEval** evaluates recorded answers against retrieved context. Results are exported for quantitative analysis and visualization.

---

## 4. Evaluation Methodology

### 4.1 Evaluation Design
The project uses a **single-system evaluation methodology** designed to establish measurable baseline evidence of the application's current performance and identify targeted opportunities for future improvement.

### 4.2 Evaluation Dataset
The evaluation utilized **eight fictional Northbridge Community Alliance** nonprofit PDF documents uploaded to the Streamlit application:

| Document Type | Evaluation Purpose |
| :--- | :--- |
| **Strategic Plan** | Strategic priorities and organizational objectives |
| **Program Evaluation Report** | Program outcomes and numerical evidence |
| **Internal Operations FAQ** | Pantry policies and procedures |
| **Food Access Policy Brief** | Community needs and policy recommendations |
| **Volunteer Onboarding Manual** | Volunteer certification and assignment requirements |
| **Volunteer Policy Brief** | Volunteer participation barriers and recommendations |
| **Advocacy FAQ** | Organizational advocacy positions |
| **Content Integrity & Citation Standard** | Citation requirements and evidence limitations |

### 4.3 Test Questions
A structured dataset of **15 nonprofit document questions** was developed across four functional categories, encompassing single-document retrieval, cross-document synthesis, numerical interpretation, and insufficient-evidence boundary testing:

| Category | Questions | Evaluation Focus |
| :--- | :--- | :--- |
| **Strategic planning and program evaluation** | **Q1–Q5** | Numerical accuracy and cross-document reasoning |
| **Food pantry operations and policies** | **Q6–Q9** | Policy retrieval and procedural accuracy |
| **Volunteer management and advocacy** | **Q10–Q13** | Organizational policies and advocacy interpretation |
| **Citation integrity and hallucination resistance** | **Q14–Q15** | Evidence attribution and unsupported claims |

> **Data Reconciliation Note:** Exported evaluation records use trace identifiers **`Q02–Q16`**. These identifiers must be reconciled with the original **`Q1–Q15`** test-question numbering before making question-specific claims.

### 4.4 Evaluation Procedure
1. Launch the AI Nonprofit Document Assistant locally using **Streamlit**.
2. Upload the eight Northbridge nonprofit PDF documents.
3. Select the **Question Answering** workflow.
4. Submit the **15 predefined evaluation questions**.
5. Record model execution traces using **Arize Phoenix**.
6. Export the 15 question-answering records in **JSONL format**.
7. Prepare the recorded answers and retrieved context for **DeepEval**.
8. Evaluate **faithfulness** and **answer relevancy** using DeepEval.
9. Export evaluation results to **CSV**.
10. Analyze and visualize the results using **Streamlit** and **Tableau**. *(Scoring was conducted on static recorded responses to ensure reproducibility without repeated LLM regeneration).*

---

## 5. AI Observability & Automated Evaluation

### Arize Phoenix (Observability)
**Arize Phoenix** is an open-source AI observability platform integrated into the local development environment to inspect and monitor LLM execution traces—capturing user inputs, generated answers, retrieved context, model execution activity, response latency, and trace/span identifiers rather than relying solely on UI text.

```text
Streamlit Application ──▶ Hybrid RAG QA ──▶ Phoenix Tracing ──▶ 15 ChatCompletion Records ──▶ JSONL Export ──▶ DeepEval Scoring
```

### DeepEval (Automated LLM Evaluation)
**DeepEval** was used to score two primary metrics:
* **Faithfulness:** Measures whether generated answers are supported by the retrieved context.
* **Answer Relevancy:** Measures how directly the generated response addresses the user's question.

> **Important Evaluation Distinction:** Faithfulness and answer relevancy are automated LLM-as-a-judge metrics. They **do not independently verify** that every factual claim is true or that every cited document and page number is accurate. A separate **manual source-citation review** is required to validate citation integrity.

---

## 6. Evaluation Results

| Metric | Result |
| :--- | :--- |
| **Total questions evaluated** | **15** |
| **Average faithfulness** | **99.26%** |
| **Average answer relevancy** | **93.86%** |
| **Average recorded LLM latency** | **2.10 seconds** |
| **Highest recorded LLM latency** | **3.954 seconds** |

### 6.1 Faithfulness Findings
* The average faithfulness score was **99.26%**, with **14 of 15** evaluated responses achieving a perfect automated score and one response scoring approximately **88.89%**.
* While this indicates strong consistency with retrieved context, it should **not** be interpreted as a 99.26% independently verified factual accuracy rate.

### 6.2 Answer Relevancy Findings
* The average answer relevancy score was **93.86%**. Several questions demonstrated opportunities for tighter alignment between retrieved facts and user intent:
  * **Q05:** `66.67%`
  * **Q03:** `77.78%`
  * **Q07:** `83.33%`
  * **Q14:** `85.71%`

### 6.3 Response Latency Findings
* Average recorded LLM completion latency was approximately **2.10 seconds**, peaking at **3.954 seconds** on **Q13**.
* **Scope Caveat:** This metric reflects recorded LLM completion spans only and does not capture full end-to-end user-facing response time (document retrieval, preprocessing, and UI rendering).

---

## 7. Tableau Data Visualization

Four worksheets were consolidated into the **MDI AI Hybrid RAG Evaluation Dashboard**:
1. **Worksheet 1 — Faithfulness by Question:** Bar chart displaying DeepEval faithfulness scores across all 15 questions to pinpoint weaker context grounding.
2. **Worksheet 2 — Answer Relevancy by Question:** Bar chart comparing answer relevancy scores across the dataset to identify less directly responsive outputs.
3. **Worksheet 3 — Response Latency by Question:** Bar chart displaying recorded LLM response latency (in seconds) to spot variation and slow completions.
4. **Worksheet 4 — Answer Relevancy vs. Response Latency:** Exploratory scatter plot examining whether slower completions correlate with higher answer relevancy *(exploratory only due to $N = 15$ sample size)*.

---

## 8. Key Findings & Business Insights

* **Finding 1 — Strong Automated Source Grounding:** High average faithfulness (**99.26%**) indicates the hybrid RAG pipeline consistently anchors answers in retrieved document context, making it significantly safer for nonprofit staff than ungrounded LLMs.
* **Finding 2 — Faithfulness and Relevancy Are Distinct Dimensions:** High faithfulness alongside lower answer relevancy (e.g., **Q05 at 66.67%**) proves an answer can be strictly grounded in source text without fully answering the user's specific question. MDI AI must track both metrics.
* **Finding 3 — Targeted Diagnostics Beat Broad Overhauls:** Lower-scoring questions provide clear entry points to inspect retrieved chunks, prompt templates, and generation formatting rather than rebuilding the entire pipeline.
* **Finding 4 — Observability Enables Technical Transparency:** Phoenix traces create an auditable execution record that supports systematic debugging, latency monitoring, and ongoing quality assurance.

---

## 9. Project Limitations

* **Small Evaluation Dataset:** Limited to **15 questions** and **8 fictional documents**; findings cannot be generalized across all nonprofit document types or production workloads.
* **Single-System Evaluation:** Evaluates current baseline performance without A/B testing against alternative retrieval or prompting configurations.
* **Automated Scoring Variance:** DeepEval relies on LLM judgments that can vary across judge models, prompts, and configurations.
* **Citation Verification Gap:** Automated faithfulness scores do not substitute for human verification of document titles, page numbers, and exact factual claims.
* **Partial Latency Coverage:** Recorded span latency measures LLM inference only, excluding retrieval and preprocessing overhead.

---

## 10. Recommendations & Future Improvements

*(Note: The following represent recommended future engineering steps, not changes implemented in the current evaluation).*

1. **Expand the Evaluation Dataset:** Scale testing to cover more questions, diverse nonprofit document formats, and complex cross-document synthesis scenarios.
2. **Improve Answer Relevancy:** Audit lower-scoring traces (**Q05, Q03, Q07, Q14**) to refine chunk retrieval, prompt instructions, and response formatting.
3. **Strengthen Citation Verification:** Build automated or human-in-the-loop verification checks that validate generated citations directly against source passages.
4. **Evaluate Retrieval Performance:** Introduce dedicated retrieval metrics (e.g., Context Precision and Context Recall) to verify whether the retriever selects optimal passages.
5. **Measure End-to-End Latency:** Instrument full-stack tracing from initial user query submission through retrieval and final UI rendering.
6. **Repeat Multi-Run Evaluations:** Execute repeated evaluation runs to quantify non-deterministic variance and output consistency.

---

## 11. Repository Structure

```text
MDI-AI-Capstone-Evaluation/
│
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
│
├── app.py
├── hybrid_rag_pipeline.py
├── observability.py
├── deepeval_scoring_capstone.py
├── evaluation_dashboard_capstone.py
│
├── evaluation/
│   ├── evaluation_methodology.md
│   └── 15_test_questions.csv
│
├── test_docs/
│   └── Northbridge/
│
├── results/
│   ├── MDI_AI_DeepEval_Input.jsonl
│   ├── MDI_AI_DeepEval_Input_judged.json
│   └── MDI_AI_Tableau_Clean_15_Questions.csv
│
├── dashboards/
│   ├── MDI_AI_Tableau_Dashboard.twbx
│   └── dashboard_screenshot.png
│
├── reports/
│   └── MDI_AI_Capstone_Executive_Summary.pdf
│
└── presentation/
    ├── MDI_AI_Capstone_Presentation.pptx
    └── presentation_recording_link.md
```

*(Note: Repository structure reflects the recommended final layout; individual file names may be updated to match final project artifacts).*

---

## 12. Capstone Deliverables

* **Working Streamlit AI Nonprofit Document Assistant** & hybrid RAG Python codebase
* **Arize Phoenix** observability and trace-logging integration
* **DeepEval** automated scoring scripts and exported JSONL/JSON/CSV evaluation artifacts
* **15-question evaluation dataset** and structured testing methodology
* **Streamlit** & **Tableau** interactive evaluation dashboards
* **Two-page executive summary** detailing business problems, findings, and impact
* **Recorded PowerPoint presentation** and documented **GitHub repository**

---

## 13. Business Impact & Academic Context

### Business Impact
This project establishes an **initial, measurable evaluation framework** for MDI AI's source-grounded question-answering pipeline. It demonstrates how open-source observability (**Arize Phoenix**) and automated LLM evaluation (**DeepEval**) can be embedded into a generative AI application to benchmark quality and diagnose weaknesses. While these findings do not yet establish verified staff time savings or full production readiness, they provide MDI AI with a repeatable QA foundation for future product iteration.

### Project Ownership & Academic Attribution
* **Mission Document Intelligence AI, LLC (MDI AI)** is an independently developed AI startup focused on document intelligence for nonprofit organizations. The AI Nonprofit Document Assistant prototype was developed prior to this capstone.
* This repository documents the academic evaluation conducted during **Fall 2026** as part of **GBA 475P — Capstone Project** in the **Master of Science in Business Analytics & Applied AI** program at the **University of Rochester, Simon Business School**.
