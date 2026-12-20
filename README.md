Meridian AI

An AI-powered document intelligence and procurement auditing application.

Meridian AI is a small AI-powered web application that performs two main jobs:

Ask questions about your documents. Upload PDFs (policies, contracts, reports), then ask questions in plain English. The application retrieves relevant information from your documents and generates context-grounded answers.
Check a purchase before paying. Submit a purchase request. Three AI specialists review it (Risk, Tax, and Control). A final CFO step combines their findings into a consolidated decision memo.

It is built to learn from. The company used in the examples, Aldermoor Industries, is fictional, and the sample documents contain made-up data.

Important: The procurement audit checks are performed by AI using its general knowledge. Only the exchange-rate check uses a live data source. This project demonstrates how such a system can be built; it is not a real compliance tool.

New here? Read the Learner Guide for the project story, file explanations, exercises, and examples.

Table of Contents
Key Features
Learn in Depth
Technologies
Architecture
RAG Evaluation
Project Structure
Run Locally
Docker
Cloud Deployment
Settings
Common Problems
Project Limitations
Acknowledgements
Key Features
1. Document Question Answering (RAG)

Meridian AI implements Retrieval-Augmented Generation (RAG) to answer questions using uploaded PDF documents.

Features include:

Upload and process PDF documents.
Extract text and split documents into smaller chunks.
Convert document chunks into vector embeddings.
Retrieve relevant information using semantic similarity search.
Generate context-grounded answers using Google Gemini.
Support local Chroma and cloud-based Vertex AI Vector Search.
Handle questions whose answers are not present in the documents.
2. Multi-Agent Procurement Auditing

Meridian AI uses multiple AI agents to examine purchase requests from different perspectives.

Agent	Responsibility
Risk Agent	Reviews procurement requests for potential risks.
Tax Agent	Examines tax and customs-related considerations.
Control Agent	Reviews accounting and internal control considerations.
CFO Agent	Consolidates specialist findings into a final decision memo.

The final decision can be:

Approved
Conditional Hold
Rejected
3. Automated RAG Evaluation

Meridian AI includes an evaluation framework for measuring retrieval performance, answer quality, grounding, and refusal behaviour.

It includes:

Golden Dataset for reference questions and answers.
Hit Rate@K and Recall@K.
Evidence Recall@K.
Mean Reciprocal Rank (MRR).
Keyword Recall.
LLM-as-a-Judge evaluation.
Faithfulness, Answer Relevance, and Correctness.
Refusal Accuracy and False Refusal Rate.
JSON and Markdown evaluation reports.
Threshold-based quality gates.

The evaluation framework helps identify weaknesses in document retrieval and answer generation rather than relying only on whether the application appears to work.

Learn in Depth

This README is the short version. The docs/ folder explains everything step by step.

If you want to...	Read
Understand the problem the app solves	The case
See how everything fits together	The big picture
Learn the basic words (repo, .env, API...)	Basics for newcomers
See every folder and why the code is split	Project tour
Understand every file	Backend, Frontend, Root files
Follow a request from button to answer	Follow a request
Learn FastAPI, settings, RAG, and agents	09, 10, 11, 12
Understand Docker and cloud deployment	Docker, GitHub Actions
Understand evaluation	RAG evaluation
Check requirements and costs	Requirements and costs
Practise	Exercises, Runnable examples
Fix an error	Troubleshooting

Is Terraform used? No. Cloud infrastructure is provisioned through GitHub Actions running gcloud commands.

The Technologies, in Plain Words
Technology	What it does
React + TypeScript	Frontend interface
FastAPI	Python backend and API endpoints
Pydantic	Request validation and structured data
LangChain	Connects LLMs, retrieval, prompts, and agents
Google Gemini	Generates answers and performs agent reasoning
Embeddings	Convert text into numerical representations of meaning
Vertex AI Vector Search	Managed cloud vector database
Chroma	Local vector database
RAG	Retrieves relevant document information before generating answers
LangChain Agents and Tools	Enable agents to select and execute tools
LangChain Middleware	Adds safeguards, retries, limits, and logging around agent execution
Google Cloud Storage	Stores uploaded documents
Docker	Packages the application and dependencies
Cloud Run	Hosts the application
Secret Manager	Stores sensitive configuration
GitHub Actions	Automates deployment workflows
structlog	Structured application logging
Pytest	Automated testing
Pydantic structured output	Validates structured LLM evaluation results
How It Fits Together
Overall Architecture

The application has two main workflows: Document Question Answering and Procurement Auditing.

text
                   USER (Browser)
                         |
                         v
                 FRONTEND (React)
                         |
                         v
                 BACKEND (FastAPI)
                         |
             +-----------+-----------+
             |                       |
             v                       v
       DOCUMENT Q&A             PROCUREMENT AUDIT
             |                       |
             v                       v
       PDF INGESTION             RISK AGENT
             |                       |
             v                       v
       TEXT CHUNKING             TAX AGENT
             |                       |
             v                       v
       EMBEDDINGS               CONTROL AGENT
             |                       |
             v                       v
       VECTOR DATABASE          CFO AGENT
             |                       |
             v                       v
       DOCUMENT RETRIEVAL        FINAL AUDIT MEMO
             |
             v
       GEMINI GENERATION
             |
             v
       GROUNDED ANSWER

RAG Evaluation Architecture

The evaluation framework operates independently of the frontend and evaluates the existing RAG implementation.

text
               GOLDEN DATASET
                      |
                      v
               EVALUATION RUNNER
                      |
                      v
             MERIDIAN RAG PIPELINE
                      |
              +-------+-------+
              |               |
              v               v
        DOCUMENT         ANSWER
        RETRIEVAL        GENERATION
              |               |
              v               v
       RETRIEVAL          LLM JUDGE
        METRICS                |
              |               v
              |          ANSWER METRICS
              |               |
              +-------+-------+
                      |
                      v
              METRIC AGGREGATION
                      |
                      v
               QUALITY GATE
                      |
              +-------+-------+
              |               |
              v               v
         JSON REPORT     MARKDOWN REPORT

What Happens During Document Q&A?
The user uploads PDF documents.
The backend extracts their text and splits it into smaller chunks.
Each chunk is converted into an embedding.
The embeddings are stored in Chroma or Vertex AI Vector Search.
When the user asks a question, the system retrieves relevant chunks.
Gemini receives the question and retrieved context.
The generated answer is returned to the frontend.
What Happens During a Procurement Audit?
The user submits a purchase request.
Risk, Tax, and Control agents independently examine it.
Each agent can select relevant tools.
Their findings are passed to the CFO agent.
The CFO produces a consolidated decision memo.
RAG Evaluation

One of the major additions to Meridian AI is an automated evaluation framework inspired by the evaluation architecture of AuditTrail-AI.

The purpose is to measure whether the RAG system retrieves relevant information and generates answers that are grounded in the supplied documents.

Evaluation Components
Component	Purpose
Golden Dataset	Stores questions, reference answers, expected sources, and evidence
Retrieval Metrics	Measures the quality and ranking of retrieved documents
Evidence Recall	Measures whether supporting passages are retrieved
Keyword Recall	Checks whether important expected facts appear in generated answers
LLM Judge	Evaluates generated answers using an LLM
Faithfulness	Measures whether answer claims are supported by retrieved context
Answer Relevance	Measures how well the answer addresses the question
Correctness	Compares the generated answer against the reference answer
Refusal Accuracy	Evaluates appropriate handling of unanswerable questions
Quality Gate	Checks evaluation scores against predefined thresholds
Retrieval Evaluation Results

The following results were obtained from the completed similarity-based evaluation run.

Metric	Score
Hit Rate@1	97.67%
Recall@1	94.19%
Evidence Recall@1	55.81%
Hit Rate@3	97.67%
Recall@3	96.51%
Evidence Recall@3	87.21%
Hit Rate@5	97.67%
Recall@5	97.67%
Evidence Recall@5	90.70%
Mean Reciprocal Rank (MRR)	97.67%
Answer Quality Results
Metric	Score
Keyword Recall	86.05%
Faithfulness	99.28%
Answer Relevance	94.02%
Correctness	89.67%
Refusal Accuracy	100%
False Refusal Rate	9.30%
Evaluation Outcome

Quality Gate: PASSED

The results indicate strong document retrieval and answer grounding performance.

Evidence Recall improves from 55.81% at K=1 to 90.70% at K=5, suggesting that retrieving additional chunks helps recover supporting evidence.

The results also highlight opportunities for improvement in:

First-result evidence retrieval.
Answer correctness.
False refusal behaviour.

These scores represent one evaluation run on the project's Golden Dataset. They are not a guarantee of performance on unseen documents or questions.

Evaluation Reports

Each evaluation run generates:

A JSON report containing detailed evaluation results.
A Markdown report summarising the results.

Reports are stored in:

text
evals/
└── results/
    ├── eval_<timestamp>_similarity.json
    └── eval_<timestamp>_similarity.md

Why Is the Code Split into Many Files?

You could put everything in one file. For a ten-line experiment that is fine. For a larger application, it becomes a problem.

The application is split so that each folder and file has one job.

Problem with one big file	How splitting helps
Hard to find things	File names tell you where to look
Changing one thing can break another	Changes stay within their respective modules
Hard to test	Components can be tested independently
Copy-pasted code drifts apart	Functions are written once and reused
Multiple developers editing the same file clash	Work can be divided across modules
Intimidating to read	Each component can be understood separately

Rule of thumb: One file, one job.

What's in This Repo?
text
Meridian-AI-Project/
│
├── backend/
│   ├── api/
│   │   ├── main.py
│   │   ├── endpoints.py
│   │   └── schemas.py
│   │
│   ├── rag/
│   │   ├── llm.py
│   │   ├── embeddings.py
│   │   ├── vector_store.py
│   │   ├── data_ingestion.py
│   │   └── retrieval.py
│   │
│   ├── agent/
│   │   ├── tools.py
│   │   ├── prompts.py
│   │   └── agents.py
│   │
│   ├── config/
│   │   └── settings.py
│   │
│   ├── logger/
│   │   └── custom_logger.py
│   │
│   └── tests/
│
├── frontend/
│   └── src/
│
├── evals/
│   ├── golden_dataset.jsonl
│   ├── dataset.py
│   ├── metrics.py
│   ├── grounding.py
│   ├── judge.py
│   ├── report.py
│   ├── run_eval.py
│   ├── thresholds.json
│   ├── results/
│   └── tests/
│
├── sample_docs/
│
├── docs/
│
├── .github/
│   └── workflows/
│
├── Dockerfile
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── DEPLOY.md
└── README.md


The evals/ directory is responsible for evaluating the RAG pipeline. It is separate from the application runtime.

Run It on Your Computer
What You Need
For	Requirement
Backend	Python 3.12 and Git
Frontend	Node.js 20+
Local AI functionality	Gemini API key
Cloud deployment	Google Cloud project
Quick Start: Local Mode

Step 1: Clone the repository

bash
git clone https://github.com/PranavDataFootballer/Meridian-AI-Project.git

cd Meridian-AI-Project


Step 2: Create a virtual environment

bash
python3.12 -m venv .venv


Step 3: Activate the virtual environment

Linux/macOS:

bash
source .venv/bin/activate


Windows PowerShell:

powershell
.venv\Scripts\Activate.ps1


Step 4: Install dependencies

bash
pip install -r requirements-dev.txt


Step 5: Create environment configuration

Linux/macOS:

bash
cp .env.example .env


Windows:

powershell
copy .env.example .env

Configure Your Gemini API Key

Open the .env file and add your Gemini API key:

env
GOOGLE_API_KEY=your-gemini-api-key
APP_MODE=local

Start the Backend

Run the following command from the repository root:

bash
uvicorn api.main:app --app-dir backend --reload --port 8080


Open the backend API documentation:

http://localhost:8080/docs

Start the Frontend

Open another terminal:

bash
cd frontend

npm install

npm run dev


Open the frontend:

http://localhost:3000

Try Document Q&A
Upload the sample PDFs from sample_docs/.
Ask questions about Aldermoor Industries.
Test questions whose answers aren't present in the documents.
Run Backend Tests
bash
pytest backend/tests -q

Run RAG Evaluation

The evaluation framework can be executed separately from the frontend.

1. Run offline dataset and evidence validation

bash
python -m evals.run_eval --offline


2. Run a small evaluation

bash
python -m evals.run_eval --limit 5


3. Run the complete evaluation

bash
python -m evals.run_eval


4. Run evaluation unit tests

bash
pytest evals/tests -q


The complete evaluation requires the configured Gemini API key and the local document/vector-store setup expected by the evaluation runner.

Evaluation reports are generated in evals/results/.

Run with Docker

Build the Docker image:

bash
docker build -t meridian-ai .


Run the container:

bash
docker run -p 8080:8080 \
  --env-file .env \
  -v "$(pwd)/.meridian:/app/.meridian" \
  meridian-ai

Cloud Deployment
Why Would You Need the Cloud?

Local mode is sufficient for learning and testing.

Cloud mode is useful for:

Reason	Explanation
Managed vector database	Vertex AI Vector Search provides managed retrieval infrastructure
Sharing	Other users can access the hosted application
Availability	Cloud services remain accessible independently of your laptop
Automated delivery	GitHub Actions can build and deploy the application
Scaling	Cloud Run can scale application instances
Cost consideration: Cloud services may incur costs. Vertex AI Vector Search can incur charges while provisioned, even when the application is idle.

See DEPLOY.md for deployment instructions and cost considerations.

Deploying to a Brand New GCP Project

For a fresh Google Cloud project, the initial infrastructure and deployment setup is documented in DEPLOY.md.

The deployment workflow uses GitHub Actions and Google Cloud tooling to:

Provision resources.
Build the Docker image.
Deploy the application to Cloud Run.
Security Note

Prefer Workload Identity Federation for GitHub Actions instead of long-lived service account JSON keys.

Never commit service account credentials or API keys to the repository.

Settings

Settings are configured through .env, based on .env.example.

Setting	Meaning
APP_MODE	local or cloud
GOOGLE_API_KEY	Gemini API key
VERTEX_LLM_MODEL_NAME	Chat model configuration
LLM_TEMPERATURE	Controls response variability
LOCAL_EMBEDDING_MODEL_NAME	Local embedding model
LOCAL_DATA_DIR	Local database and upload directory
GCP_PROJECT_ID	Google Cloud project
GCP_REGION	Google Cloud region
GCS_BUCKET_NAME	Cloud Storage bucket
VECTOR_SEARCH_INDEX_ID	Vertex AI Vector Search index
VECTOR_SEARCH_INDEX_ENDPOINT_ID	Vector Search endpoint

For additional configuration details, refer to .env.example and DEPLOY.md.

Common Problems
Problem	Solution
ModuleNotFoundError: No module named 'api'	Run Uvicorn from the repository root with --app-dir backend
Settings appear empty	Check that .env exists in the project root
Missing Python packages	Activate .venv and install requirements
Gemini API errors	Verify your API key and model configuration
503 in cloud mode	Verify cloud configuration and credentials
Old document answers	Re-index documents after changing the source PDFs
Google Cloud 403	Check IAM permissions and project configuration
Port already in use	Stop the existing process or use another port
Evaluation grounding failure	Verify expected source filenames and evidence against the PDFs
Evaluation quality gate failure	Inspect individual JSON and Markdown evaluation reports
Project Limitations
Aldermoor Industries and all sample business data are fictional.
Procurement audit findings are AI-generated demonstrations, not verified compliance decisions.
The evaluation dataset is finite and cannot represent every possible user query.
LLM-based evaluation scores are estimates and may vary between runs.
Strong evaluation scores do not guarantee correctness on unseen documents.
Acknowledgements

This project was developed as a learning-oriented exploration of:

Retrieval-Augmented Generation.
Multi-agent AI systems.
LangChain and Google Gemini.
Vector databases and semantic search.
Automated LLM evaluation.
Cloud deployment and DevOps.

The evaluation architecture was inspired by AuditTrail-AI.

Aldermoor Industries and all sample data are fictional.
