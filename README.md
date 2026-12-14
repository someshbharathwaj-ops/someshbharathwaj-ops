<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Somesh Bharathwaj. Building intelligent systems. Understanding what makes them work. B.Tech Computer Science and Engineering at Amrita Vishwa Vidyapeetham, Coimbatore; BS Data Science and Applications at IIT Madras. Diagram: in Recall, a bounded language-model path cannot write to the deterministic grading path." width="100%">
</picture>

I'm a computer science student working across machine learning, model architecture, intelligent systems and software engineering. I try to understand systems below their interfaces: what a model attends to, where it fails, and which part of a system has authority over a result. Everything below links to code that can be read and run. Current CGPA: 8.03/10.

## Selected work

Three projects, chosen for what can be inspected in the repositories. Each status line says what is and is not finished.

### Recall

*A tutoring platform in which the language model explains and deterministic code grades.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/recall-dark.svg">
  <img src="assets/recall-light.svg" alt="Recall architecture: a Next.js frontend and a FastAPI gateway in front of three engines. The Adaptive Learning Engine has no language model; the Knowledge Engine handles ingestion and course-isolated search; the AI Execution Engine runs a tutor, evidence reviewer, adversarial challenger and a non-voting controller." width="100%">
</picture>

**Status.** Working prototype from a four-person hackathon team, October 2026. Its effect on learning has not been evaluated.

**Problem.** A language model used as a grader can give the same answer different marks, praise a wrong explanation, or solve the exam question when asked. Recall removes scoring authority from the model.

**How it works.** Grading is algebraic: attribute closure, minimal covers, normal-form checks and a chase test for lossless joins, applied to relational-database questions. Mastery uses Bayesian Knowledge Tracing that keeps performance separate from evidence confidence, and spaced review has a working-memory cooldown. Tutoring draws only on the course's uploaded material, filtered by course, through a three-role local-model pipeline. The server refuses tutor requests during a scored attempt.

**Evidence.** 144 tests pass in a clean environment. CI runs Ruff, mypy and the test suite, and design decisions are recorded as ADRs. Grading covers relational-database problems only. The model is a 3.8B local model, so unsupported claims are reduced rather than eliminated.

**My part.** Four contributors; I made 44 of the 68 commits.

[Repository](https://github.com/someshbharathwaj-ops/Genesis_Hackathon)

### Swin-UMamba on abdominal MRI

*Training a published Mamba-based segmentation network from scratch, then examining where it succeeds, fails and looks.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/swin-umamba-dark.svg">
  <img src="assets/swin-umamba-light.svg" alt="Bar chart of mean Dice per organ on 50 test cases, from 0.948 for the liver down to 0.485 for the right adrenal gland, with a macro mean of 0.734." width="100%">
</picture>

**Status.** Completed experiment: one fold, 2D configuration, 1000 epochs, on the 13-organ AMOS22 MR task. The code builds on the released implementation by Liu et al. ([paper](https://arxiv.org/abs/2402.03302)) and nnU-Net. The numbers are not a replication of the paper's setup.

**What I added.** Per-class Dice and surface-distance evaluation, Grad-CAM and Grad-CAM++ organ focus maps, spatial error maps, an export to 3D Slicer, and a fallback selective-scan interface for machines without the compiled Mamba kernels.

**Result.** Macro mean Dice of 0.734 across 13 organs; foreground Dice of 0.924 with all organs merged. Large organs do well. The adrenal glands and duodenum score between 0.49 and 0.55, and the chart shows them as they are.

[Repository](https://github.com/someshbharathwaj-ops/cv)

### Evo Lab RAG

*A modular, locally run question-answering pipeline over PDFs.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rag-dark.svg">
  <img src="assets/rag-light.svg" alt="Pipeline from PDF loader, token chunks, embeddings and pgvector to top-k retrieval, bounded context, grounded prompt and a local model." width="100%">
</picture>

**Status.** Working prototype with two contributors; I made 23 of the 38 commits. Retrieval quality has not been measured, and there is no reranker.

**How it works.** PyMuPDF extraction, token chunking with deterministic IDs, `bge-base-en-v1.5` embeddings, and cosine search over Supabase PostgreSQL with pgvector (HNSW index). Writes are idempotent through a content hash. A score threshold and a context budget bound the prompt, and a local Ollama model answers from that context only.

[Repository](https://github.com/someshbharathwaj-ops/Evo_lab_Rag)

## Additional projects

**Systems and applications**

- [Log Analytics Pipeline](https://github.com/someshbharathwaj-ops/Log_Analytics_Pipeline): a FastAPI backend with a functional, stream-based log pipeline and a Next.js dashboard. 48 tests pass.
- [Invoice Extractor](https://github.com/someshbharathwaj-ops/invoice-extractor): a prototype for PDF invoice field extraction with a staged retrieval pipeline, FastAPI backend and Next.js frontend. The dashboard tables still use demo records.

**Machine learning from first principles**

- [IPL Predictor](https://github.com/someshbharathwaj-ops/Ipl_Predictor): a match-winner model trained with a hand-written, micrograd-style autograd engine, served through FastAPI and React. No held-out evaluation is published yet.

**Computer vision**

- [Road damage detection](https://github.com/someshbharathwaj-ops/crackathon): YOLOv8 with transfer learning at 1024 px for five damage classes, built for a detection challenge. The repository records no competition score.

## Current workbench

- Extending the Swin-UMamba study with spatial error analysis and 3D Slicer export (latest commits, November 2026).
- Validating Recall's AI mentor end to end (latest commits, October 2026).
- Designing EvoAcademy, an evolutionary-algorithms mentor. Its repository has no code yet, so there is nothing to review; I will link it when there is.

## Engineering toolkit

Listed only where a repository above uses it.

| Area | Used | Where |
| :-- | :-- | :-- |
| Languages | Python, TypeScript, JavaScript, Java | Recall, Log Analytics, IPL Predictor, coursework solutions |
| Models | PyTorch with nnU-Net, Ultralytics YOLOv8, SentenceTransformers, a hand-written autograd engine | Swin-UMamba study, road damage, Evo Lab RAG, IPL Predictor |
| Backend | FastAPI, Pydantic, SQLAlchemy, Alembic | Recall, Log Analytics, Invoice Extractor |
| Frontend | Next.js, React | Recall, Log Analytics, IPL Predictor |
| Data and retrieval | PostgreSQL with pgvector, Supabase, SQLite | Recall, Evo Lab RAG |
| Engineering practice | pytest, Ruff, mypy, GitHub Actions, Docker | Recall, Log Analytics |

## Engineering approach

**Put authority where it can be tested.** In Recall, marks come from code that can be unit-tested; the model's role is limited to explanation.

**Report the weak numbers.** The Swin-UMamba chart includes the organs the model segments badly, and states the setup that limits comparison with the paper.

**Say what is missing.** Project notes above state when there is no evaluation, no reranker or no code yet.

**Build the mechanism once.** The IPL Predictor trains on an autograd engine I wrote, because backpropagation is easier to trust after writing it.

## Evidence

Test suites last run on 2 December 2026.

| Repository | Check | Result |
| :-- | :-- | :-- |
| Recall | pytest, full backend suite | 144 passed |
| Log Analytics Pipeline | pytest | 48 passed |
| Invoice Extractor | unittest | 6 passed |
| Swin-UMamba study | committed evaluation tables | `outputs/test_per_class_summary.csv` |

## Beyond code

Contributed to event design and logistics for ACM COMPUTE 2026 at Amrita (scheduled 3–5 December 2026).

## Contact

The best route is an issue or discussion on the relevant repository. I welcome corrections to anything above.

<!--
Add verified contact links here before publishing, for example:
[Email](mailto:ADDRESS) | [LinkedIn](https://www.linkedin.com/in/HANDLE)
-->
