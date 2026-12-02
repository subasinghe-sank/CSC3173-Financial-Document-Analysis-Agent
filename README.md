# Financial Document Analysis Agent 📊🤖

An intelligent, deterministic AI agent built with **LangGraph** and **Hybrid RAG** to extract, verify, calculate, and visualize financial insights from corporate 10-K SEC filings.

## 🚀 Key Features

- **Hybrid Retrieval Pipeline:** Combines **PyMuPDF (`fitz`)** for page-level PDF text extraction with a semantic retriever powered by **Sentence-Transformers (`MiniLM`) + FAISS** (with an automatic **TF-IDF** fallback for robustness).
- **Deterministic Agentic Workflow (LangGraph):** Uses a rule-based planner (`planner_node`) to orchestrate iterative data retrieval (`retrieve_node`), pure-Python financial calculations (`calculate_node`), and grounded report generation (`report_node`).
- **Automated Validation & Fact-Checking:** Performs cross-filing consistency checks and sum-of-parts verification to prevent LLM hallucinations on numerical financial data.
- **Visual Analytics:** Automatically generates comparative financial charts (Revenue trends, Segment breakdowns, YoY growth) using **Matplotlib**.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Agent Orchestration:** LangGraph
- **Retrieval & Embeddings:** PyMuPDF (`fitz`), FAISS, Sentence-Transformers, Scikit-learn (TF-IDF)
- **Data Processing & Visualization:** NumPy, Pandas, Matplotlib
- **Environment:** Google Colab / Jupyter Notebook

## 📂 Repository Structure

- `Financial_Document_Agent _s21516.ipynb` — Main Jupyter Notebook containing the complete pipeline: PDF ingestion, vector indexing, LangGraph state machine, financial validation logic, and visualization outputs.

## ▶️ How to Run

1. Open the notebook in **Google Colab** or **JupyterLab**.
2. Install the required dependencies listed in the first setup cell (`langgraph`, `pymupdf`, `faiss-cpu`, `sentence-transformers`, `matplotlib`).
3. Upload your target financial PDF documents (e.g., 10-K filings) to the working directory.
4. Run all cells sequentially to initialize the retriever, execute sample financial queries, and view the generated reports and charts.
