<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/header-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Syed Sobaan Najmi, AI researcher and machine learning engineer">
</picture>

<p align="center">
  <img src="assets/icon-globe.svg" width="14" height="14" alt=""> <a href="https://portfolio-tau-two-itrp6tf9hg.vercel.app">Portfolio</a>
  &nbsp;·&nbsp;
  <img src="assets/icon-linkedin.svg" width="14" height="14" alt=""> <a href="https://www.linkedin.com/in/syed-sobaan-najmi/">LinkedIn</a>
  &nbsp;·&nbsp;
  <img src="assets/icon-huggingface.svg" width="14" height="14" alt=""> <a href="https://huggingface.co/Sobaan567">Hugging Face</a>
  &nbsp;·&nbsp;
  <img src="assets/icon-kaggle.svg" width="14" height="14" alt=""> <a href="https://www.kaggle.com/sobaannajmi">Kaggle</a>
</p>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" width="100%" alt="1.5B Parameter LLM fine-tuned; 18 Public repositories; 3 Live demos; 2 University exhibitions">
</picture>

<br>

AI researcher, machine learning engineer and Computer Engineering undergraduate at **Sir Syed University of Engineering and Technology (SSUET)**, Karachi.

My work centers on language models and the systems around them: **fine-tuning** with LoRA and QLoRA, **retrieval-augmented generation**, checking model output for **hallucinations**, and **automation**. I'm dedicated and motivated, and I prefer building complete, working projects over one-off exercises.

*Open to internships and collaborations in AI, machine learning and software engineering. More about my work at [my portfolio](https://portfolio-tau-two-itrp6tf9hg.vercel.app).*

## Research Interests

<table>
  <tr>
    <td width="50%" valign="top"><b>LLM Fine-Tuning</b><br>LoRA, QLoRA, 4-bit quantization, and how RLHF and DPO compare with full fine-tuning.</td>
    <td width="50%" valign="top"><b>Retrieval-Augmented Generation</b><br>Chunking, vector embeddings, hybrid search, reranking and context retrieval.</td>
  </tr>
  <tr>
    <td valign="top"><b>Hallucination Detection</b><br>Claim extraction, natural language inference, and verifying generated code by running it.</td>
    <td valign="top"><b>Applied ML and Automation</b><br>Forecasting, energy prediction for IoT networks, LLM agents and local inference.</td>
  </tr>
</table>

## Selected Projects

| Project | Summary |
|:--|:--|
| **[LLM Hallucination Detector](https://github.com/Sobaan567/LLM-HALLUCINATION-DETECTION)**<br><sub>LangGraph · Qdrant · Ollama</sub> | Checks AI answers and code against real sources and marks each claim **supported**, **contradicted** or **unverified**. Combines hybrid retrieval (Qdrant and BM25), reranking and a DeBERTa-v3 NLI model for text with PyPI lookups and a **Docker sandbox** for code. Includes a Chrome extension and runs locally with no paid APIs. |
| **Qwen2.5 Fine-Tuning Pipeline**<br><sub>Unsloth · PyTorch · Colab</sub> | Fine-tuned **Qwen2.5-1.5B** with **QLoRA** (4-bit) on limited compute, covering dataset preparation, tokenization and the training loop. Compared LoRA, QLoRA, RLHF and DPO with full fine-tuning on cost and performance. |
| **[RAGIFY](https://github.com/Sobaan567/RAGIFY)**<br><sub>FastAPI · LangChain · Gemini</sub> | Answers plain-English questions about an **Oracle** database. Retrieves the schema, writes the SQL, checks that it is safe and returns the rows. Also generates database validation test cases. |
| **[PSX AI](https://github.com/Sobaan567/PSX-AI)**<br><sub>React · FastAPI · [Live demo](https://psx-ai-1jb1.vercel.app)</sub> | Pakistan Stock Exchange analysis platform. Blends historical pattern matching, regression and technical indicators into a short-term forecast, with **walk-forward validation** and backtesting. |
| **[RPL Simulator](https://github.com/Sobaan567/RPL_SIMULATOR)**<br><sub>React · FastAPI · [Live demo](https://rpl-simulator-ef1e.vercel.app)</sub> | Interactive simulator for **RPL (RFC 6550)**, the IPv6 routing protocol for low-power IoT networks. Models network formation, energy drain, hotspot detection and repair. |
| **[Traffic Management System](https://github.com/Sobaan567/TrafficManagementSystem)**<br><sub>React · Node.js · SQL Server</sub> | E-challan platform for citizens, officers and admins, built by a team of three. I led the **backend and database design**, including JWT role-based access and a Gemini-powered chatbot. |
| **[House Price Prediction](https://github.com/Sobaan567/House_Price_Prediction)**<br><sub>scikit-learn</sub> | Compares linear regression with a random forest. The random forest performed best, with an **R² of 0.78**. |

## Education and Recognition

- **B.S. in Computer Engineering**, Sir Syed University of Engineering and Technology (SSUET), Karachi *(2023 to present)*
- **CIPE'26 In-House Project Exhibition**, SSUET, AI and DBMS Track *(2026)*
- **Generative AI Fundamentals**, Google AI on Coursera *(2026)*
- **Build With AI 4.0**, GDG Kolachi, workshop participant *(2026)*
- **CIPE'25 In-House Project Exhibition**, SSUET *(2025)*

## Technical Stack

| Domain | Technologies |
|:--|:--|
| **Languages** | Python · C++ · C · Java · JavaScript · PHP · SQL |
| **AI and ML** | PyTorch · Unsloth · Hugging Face · LangChain · LangGraph · Ollama · scikit-learn |
| **Retrieval and Data** | Qdrant · FAISS · Oracle · SQL Server · PostgreSQL · MySQL · MongoDB |
| **Engineering** | FastAPI · Node.js · Express · React · Tailwind CSS · Docker · Git · Vercel |
