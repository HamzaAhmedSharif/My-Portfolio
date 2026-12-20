<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/5e699336-d7ee-4aa9-8912-fec0a6ea15b1">

# Hi, I'm Hamza Ahmed Sharif

**Full-Stack AI Engineer | RAG Systems, LLM Evaluation & Fine-Tuning | Open to Remote Roles**

I build AI systems end to end — classical ML, computer vision, RAG services, and LLM fine-tuning — and I report what they actually measured, including the hypotheses that were refuted. Every completed project below is public, with its result, its limits, and a way to check it.

**📍 Chengdu, China (GMT+8) · 🌍 Remote · 💬 English (native), Urdu (native), Mandarin (HSK5)**

---

### Try it live — in under 2 minutes

| Demo | What you can do |
| :--- | :--- |
| **[DocMind Service — live demo](https://hamzaahmedsharif-docmind-service.hf.space/)** | Ask questions over a seeded document set and get answers with page-level citations, from the real FastAPI service (Project 7). |
| **[DocMind-FT model — Hugging Face](https://huggingface.co/HamzaAhmedSharif/Llama-3.2-3B-DocMind-Grounded-QLoRA)** | The published QLoRA adapter from Project 8: Llama 3.2 3B fine-tuned for citation-grounded answers with calibrated abstention. |
| **[DocMind Agent — live demo](https://huggingface.co/spaces/HamzaAhmedSharif/DocMind-Agent)** | Upload a PDF, ask a question, get an answer with sources. Multi-agent RAG (LangGraph) with web search when a question needs it (Project 6). |
| **[PaperQA — live demo](https://project-5-paperapp-rag-system.streamlit.app/)** | Upload a PDF, ask a question, get an answer with page-number citations. Built from scratch, no LangChain (Project 5). |

No demo link here is a screenshot or a promise — these apps and this model are running now.

### For recruiters — the 60-second version

- **Target roles:** AI Engineer / ML Engineer / Applied AI Engineer — remote, full-time or contract. Interviewing now.
- **Strongest evidence:** a published fine-tuned model with sealed-test evaluation (Project 8), a measured RAG service with a live demo (Project 7), and evaluations that report refuted hypotheses, not just wins.
- **Languages:** English (native), Urdu (native), Mandarin (HSK5) — effective with APAC-facing teams and clients.
- **Availability:** based in Chengdu, China (UTC+8); returning to Karachi after graduation in March 2027; long-term EU relocation goal.
- **Contact:** ha684985@gmail.com · [LinkedIn](https://www.linkedin.com/in/hamza-ahmed-sharif)

---

### Featured Projects

| Project | What it is | Verified result |
| :--- | :--- | :--- |
| **[Present but Not Answerable (Project 9)](https://github.com/HamzaAhmedSharif/Project-9-DocMind-Eval)** | Held-out RAG evaluation on 96 post-cutoff questions separating retrieval failure from answer failure; pre-registered hypotheses, sealed traces, paper-cluster bootstrap CIs | Retrieval bearing rose **53/85 → 77/85** from dense baseline to hybrid + aligned chunking; presence 82/85. Hybrid gain confirmed, chunking gain inconclusive, RAGAS arm dropped by pre-registered reliability rule — all reported at the same prominence. |
| **[DocMind FineTune (Project 8)](https://github.com/HamzaAhmedSharif/Project-8-DocMind-FineTune)** | QLoRA fine-tune of Llama 3.2 3B for citation-grounded scientific-paper QA, evaluated with pre-registered hypotheses on sealed one-shot test sets (Q-TEST 400 questions, HOLD 96, PAPER16 16) | Format validity **0.300 → 0.998**, citation validity **0.696 → 1.000**, abstention accuracy **0.045 → 0.636** vs the raw base model. Answer-quality gain was small and not significant (+0.027 F1, 95% CI [-0.004, 0.058]); HY1 and HY5 confirmed, HY2, HY3, HY4 and HY6 refuted — all reported at the same prominence. Adapter published on Hugging Face (link above), GitHub Release v1.0.0, teacher-label audit corrected to 23/100 defects by full close read. |
| **[DocMind Service (Project 7)](https://github.com/HamzaAhmedSharif/Project-7-DocMind-Service)** | Production-style RAG service on free tiers: FastAPI + pgvector + ONNX embeddings and reranker, API keys, rate limits, guardrails, semantic cache, Docker image, CI quality gates | Answer-quality gate met in both shipped runs: **23/26 and 24/26 key facts** (gate ≥22/26), valid citations **1.000**, abstentions **3/4** under the corrected scorer (erratum published Dec 2026). Red-team: **0/15 injection attacks succeeded with guardrails on** (7/15 with them off). 318 tests passing, 82% unit line coverage, live demo above. Single-instance, free-tier limits are documented in the repo. |
| **[DocMind Agent (Project 6)](https://github.com/HamzaAhmedSharif/Project-6-DocMind-Agent)** | LangGraph multi-agent RAG (supervisor / researcher / writer) with FAISS retrieval and Tavily web search, plus a controlled baseline-vs-multi-agent evaluation | On 20 questions / 26 key facts, strict coverage was a tie within noise: baseline 84.6% (22/26), single-call 88.5% (23/26), multi-agent 84.6% (22/26). Multi-agent costs 2.3–3.5× the tokens and 2.9–3.9× the API time, routes correctly 20/20, and is the only system that can search the web. The original "multi-agent abstains 4/4" headline was withdrawn under a corrected scorer — erratum in the repo. 52 tests, GitHub Actions CI green, MIT license. |
| **[PaperQA RAG System (Project 5)](https://github.com/HamzaAhmedSharif/Project-5-PaperQA-RAG-System)** | PDF question answering built from scratch — no LangChain — with BGE embeddings, FAISS search and page-number citations | Live on Streamlit Community Cloud (link above). |
| **[CIFAR-100 Image Classification (Project 4.5)](https://github.com/HamzaAhmedSharif/Project-4.5-CIFAR-100-Image-Classification)** | Three-architecture benchmark; winner is ViT-Base fine-tuned with LoRA (parameter-efficient transfer) | **92.49% test accuracy** with only ~1.49% of parameters trainable; LoRA adapter published on [Hugging Face](https://huggingface.co/HamzaAhmedSharif/cifar100-vit-lora-adapter) |
| **[CIFAR-10 Image Classification (Project 4)](https://github.com/HamzaAhmedSharif/Project-4---CIFAR-10-Image-Classification)** | 3-stage pipeline benchmarking a from-scratch CNN, Wide ResNet-28-10 and EfficientNet-V2-S, with GPU throughput benchmarks | **EfficientNet-V2-S: 95.85% test accuracy** |
| **[Customer Churn Prediction + LLM Explainability (Project 3)](https://github.com/HamzaAhmedSharif/Project-3---Customer-Churn-Prediction)** | XGBoost churn prediction on ~982K customers, with flan-t5-large generating plain-language explanations of individual predictions | **ROC-AUC 0.9101, accuracy 82.31%, F1 0.6780 at tuned threshold** |
| **[Retail Sales Forecasting (Project 2)](https://github.com/HamzaAhmedSharif/Project-2---Retails-Sales-Forecasting)** | XGBoost time-series forecasting with lag and rolling features over 100K sales records (10 stores × 10 categories × 5 years) | **R² 0.7552, MAE $547.51, RMSE $773.66** |
| **[Bank Loan Default Prediction (Project 1)](https://github.com/HamzaAhmedSharif/Project-1-Bank-Loan-Default-Prediction)** | Model comparison (Logistic Regression vs Random Forest vs XGBoost) with engineered risk features on 10,000 loan applicants | **Logistic Regression won: 89.35% accuracy, ROC-AUC 0.934** — the simplest model beat both ensembles |

**How to judge this work in 2 minutes:** open Project 8 or Project 7 and read the Results and Limitations sections. Refuted hypotheses, corrected scorers, and known limits are documented there — not hidden behind the headline numbers.

---

### Currently Building

**[Project 9 — DocMind-Eval](https://github.com/HamzaAhmedSharif/Project-9-DocMind-Eval)** — held-out RAG evaluation that separates retrieval failure from answer failure, on papers published after the model's knowledge cutoff. **[Project 9 — Present but Not Answerable](https://github.com/HamzaAhmedSharif/Project-9-DocMind-Eval)** — held-out RAG evaluation separating retrieval failure from answer failure on 96 post-cutoff questions (85 annotated facts), pre-registered hypotheses, sealed traces. Hybrid retrieval confirmed (bearing 62/85 → 71/85, +0.106, 95% CI [0.051, 0.157]); aligned chunking reached bearing 77/85 with the gain inconclusive (CI touches 0). A RAGAS judging arm was dropped by its own pre-registered reliability rule. Final close-out pending.

**[docsearch-mcp](https://github.com/HamzaAhmedSharif/docsearch-mcp)** — MCP server for citation-grounded document search: BM25 from scratch, verbatim citations, explicit abstention, untrusted-content labels. 8 tests; labelled eval is a harness sanity check on a 12-document CC0 corpus, not a retrieval-quality claim.

---

### About Me

- Full-Stack AI Engineer (independent, self-directed portfolio) based in Chengdu, China; originally from Pakistan.
- 9 numbered portfolio projects (Projects 1–9, with Project 4.5 as a CIFAR-100 extension; Project 9's sealed evaluation is published, final close-out pending): ML forecasting and classification, computer vision with parameter-efficient fine-tuning, RAG systems from scratch, a LangGraph multi-agent system, a production-style RAG service, and a QLoRA fine-tune published on Hugging Face.
- Projects 6–9 ship with a `DECISIONS.md` and a single source of truth for numbers (`FACTS.md` / generated results blocks) — each engineering choice is recorded with its evidence, the rejected alternatives, and the trade-off accepted. When a measurement was wrong, the correction is published as an erratum in the repo.
- Final-year Bachelor's student (2+2 program, Sichuan Normal University, Chengdu, graduating March 2027), completing a thesis on Pakistani students' Chinese character-writing difficulties.
- Languages: English (native), Urdu (native), Mandarin Chinese (HSK5).
- Open to remote AI engineering roles (also listed as ML Engineer / AI Engineer / Applied AI Engineer), and to freelance RAG and LLM-evaluation work.

---

### Tech Stack — only what these repos actually use

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-%23EB4227.svg?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-%231C3C3C.svg?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![FAISS](https://img.shields.io/badge/FAISS-%23004699.svg?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-%23FF4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23181717.svg?style=for-the-badge&logo=github&logoColor=white)

Also in the repos: pgvector / Postgres, ONNX (fastembed embeddings and cross-encoder reranking), PEFT / QLoRA, Hugging Face Transformers, pytest, GitHub Actions.

### Current Focus

Held-out LLM evaluation (Project 9), agentic RAG systems, and production AI engineering — measuring retrieval and answer quality separately, on data the model cannot already know.

---

### GitHub Stats

![](https://github-readme-stats.vercel.app/api?username=HamzaAhmedSharif&show_icons=true&theme=radical)
![](https://github-readme-stats.vercel.app/api/top-langs/?username=HamzaAhmedSharif&layout=compact&theme=radical)

---

### Connect

- LinkedIn: https://www.linkedin.com/in/hamza-ahmed-sharif
- Email: ha684985@gmail.com
- Hugging Face: https://huggingface.co/HamzaAhmedSharif
