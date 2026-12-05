<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Ishtiaq Ahmed: AI Systems Engineer and Full-Stack Developer. Machine learning, deep learning, neural networks and LLMs." src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://ishtiaqahmed-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-ishtiaqahmed--portfolio-2a78d6?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/ishtiaq-ahmed-90a70b35a"><img src="https://img.shields.io/badge/LinkedIn-Ishtiaq%20Ahmed-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:iashtiaqkhattak@gmail.com"><img src="https://img.shields.io/badge/Email-iashtiaqkhattak%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://wa.me/923354317471?text=Hi%20Ishtiaq%2C%20I%20saw%20your%20GitHub%20and%20would%20like%20to%20discuss%20a%20project."><img src="https://img.shields.io/badge/WhatsApp-Message-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <img src="https://img.shields.io/badge/Open%20to-remote%20roles%20%26%20contracts-1baf7a?style=flat-square" alt="Open to remote roles and contracts">
</p>

## About me

I build AI systems that hold up outside the notebook: models that are measured honestly, and software around them that runs in production.

- **Neural control:** trained a neural network that flies an entire Falcon 9-class launch and booster landing, every command from liftoff to touchdown, across 10,056 randomised test missions.
- **Biomedical AI:** first author of **CardioFusion-SSL**, a self-supervised model that fuses ECG and heart-sound signals for cardiac screening (AUROC 0.985 under subject-disjoint validation).
- **Production software:** client portals and automations for international clients: multi-tenant React and FastAPI portals, self-hosted n8n WhatsApp workflows, real-time voice AI backends on Azure.
- **Agents and voice:** local-first assistants on Ollama with ChromaDB retrieval and tool use; speaker verification and anti-spoofing face recognition.
- **Open source:** 13 pull requests merged into Hugging Face PEFT and Diffusers, PyTorch Lightning, TransformerLens, DeepEval and other AI libraries.
- Studying for a **BS in Artificial Intelligence** at IMSciences, Peshawar.

## Open-source contributions

Fixes merged upstream into the AI and ML libraries I build with:

| Project | Contribution | Merged |
| --- | --- | --- |
| [Hugging Face PEFT](https://github.com/huggingface/peft) | Docstring argument names synced with their signatures, closing the issue I reported | [#4210](https://github.com/huggingface/peft/pull/4210) |
| [Hugging Face Diffusers](https://github.com/huggingface/diffusers) | Docstring parameters the functions do not take, fixed | [#15466](https://github.com/huggingface/diffusers/pull/15466) |
| [DeepEval](https://github.com/confident-ai/deepeval) | Documentation examples that passed arguments the API does not accept, including PromptOptimizer | [#3790](https://github.com/confident-ai/deepeval/pull/3790) · [#3808](https://github.com/confident-ai/deepeval/pull/3808) |
| [PyTorch Lightning](https://github.com/Lightning-AI/pytorch-lightning) | Logger examples fixed to use LitLogger's `root_dir` argument | [#22237](https://github.com/Lightning-AI/pytorch-lightning/pull/22237) |
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | Docstring arguments matched to their function signatures | [#2061](https://github.com/TransformerLensOrg/TransformerLens/pull/2061) |
| [TorchMetrics](https://github.com/Lightning-AI/torchmetrics) | Removed parameters the functional docs listed but the functions did not take | [#3650](https://github.com/Lightning-AI/torchmetrics/pull/3650) |
| [DeepFace](https://github.com/serengil/deepface) | Removed docstring arguments the functions do not take | [#1779](https://github.com/serengil/deepface/pull/1779) |
| [docTR](https://github.com/mindee/doctr) | Hugging Face Hub config and model card written as UTF-8 | [#2247](https://github.com/mindee/doctr/pull/2247) |
| [Ludwig](https://github.com/ludwig-ai/ludwig) | Docstrings brought back in line with their signatures; model card written as UTF-8 | [#4210](https://github.com/ludwig-ai/ludwig/pull/4210) · [#4212](https://github.com/ludwig-ai/ludwig/pull/4212) |
| [Sage](https://github.com/ZHangZHengEric/Sage) | Windows PowerShell install steps; UTF-8 reads in the docs checkers | [#348](https://github.com/ZHangZHengEric/Sage/pull/348) · [#350](https://github.com/ZHangZHengEric/Sage/pull/350) |
| [Oracle Locus](https://github.com/oracle/locus) | Three proposals adopted by the maintainer and credited | [Changelog](https://github.com/oracle/locus/blob/main/CHANGELOG.md) |

14 more in review at Hugging Face Transformers, Datasets and Optimum, SGLang, DSPy, LitGPT, Instructor, Crawl4AI, Lightly and others. [All pull requests](https://github.com/search?q=author%3Aishtiaq-ahmed-dev+is%3Apr+-user%3Aishtiaq-ahmed-dev&type=pullrequests) · [Details on my portfolio](https://ishtiaqahmed-portfolio.vercel.app/open-source)

## Featured project

<table>
<tr>
<td width="56%">
<a href="https://github.com/ishtiaq-ahmed-dev/rocket-mission-lab"><img src="https://raw.githubusercontent.com/ishtiaq-ahmed-dev/rocket-mission-lab/master/docs/assets/demo.gif" alt="Rocket Mission Lab: liftoff, stage separation, boostback, entry burn and touchdown" width="100%"></a>
</td>
<td>

### [Rocket Mission Lab](https://github.com/ishtiaq-ahmed-dev/rocket-mission-lab)

A Falcon 9-class launch and return-to-launch-site landing, **flown end to end by a neural network** in the browser. Physics, network and renderer run in one page, with no scripted guidance.

- **1,300 / 1,300** held-out missions completed
- Recovers from forced engine faults in **399 / 400** flights
- Trained by imitation of a predictive teacher with DAgger

`Three.js` `PyTorch` `Node.js` `Imitation learning`

</td>
</tr>
</table>

## More projects

<table>
<tr>
<td width="50%" valign="top">

### [CardioFusion-SSL](https://github.com/ishtiaq-ahmed-dev/CardioFusion-SSL)
Cross-modal self-supervised pretraining and hierarchical fusion of 12-lead ECG and heart-sound (PCG) signals for cardiac screening. Accepts paired, ECG-only or PCG-only input; validated subject-disjoint and on ten external datasets.

**AUROC 0.985 · sensitivity 0.953** (10-fold, subject-disjoint)

`PyTorch` `Contrastive learning` `Biomedical signals`

</td>
<td width="50%" valign="top">

### [FaceGuard AI](https://github.com/ishtiaq-ahmed-dev/faceguard-ai)
Face verification that checks the person is present, not just that the face matches: three independent liveness signals (motion, texture, depth) over a face recogniser, refusing rather than degrading when a check cannot run.

**Anti-spoofing against photo and screen replay attacks**

`Python` `Computer vision` `Security`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Inkling AI Tutor](https://github.com/ishtiaq-ahmed-dev/inkling-ai-tutor)
A tutor for every subject that lives in your notebook: write or drop in a worksheet, ask out loud, and a vision model answers by voice and writes on the page: it finishes working in handwriting, circles mistakes and draws exact graphs.

**[Try it live](https://inkling-ai-tutor.vercel.app) · Gemini, Claude, OpenAI or a local Ollama model**

`Next.js` `TypeScript` `Multimodal AI` `Voice`

</td>
<td width="50%" valign="top">

### [ISHTI](https://github.com/ishtiaq-ahmed-dev/ishti-ai)
A private, local-first personal AI assistant for Windows: wake word and on-device speech, 123 skills, MCP client and server, Agent Skills, WhatsApp · Telegram · Discord · Slack, background tasks and webhooks. Anything that sends, deletes or pays waits for the owner's yes.

**0 model calls for rule-owned requests, at most 1 otherwise · local or any OpenAI-compatible API**

`Python` `FastAPI` `React` `Ollama` `MCP` `Agents`

</td>
</tr>
</table>

Also: speaker verification on voice embeddings in [Robust Voice Recognition](https://github.com/ishtiaq-ahmed-dev/robust-voice-recognition), and C++ data structures and object-oriented programming practice in [DATA_STRUCTURES](https://github.com/ishtiaq-ahmed-dev/DATA_STRUCTURES) and [Cpp-Library](https://github.com/ishtiaq-ahmed-dev/Cpp-Library).

## Professional work

| Project | What I built | Link |
| --- | --- | --- |
| **Startup Consultancy client portal** | Multi-tenant compliance portal for international entrepreneurs (React, FastAPI) | [portal.startupconsultancyofficial.com](https://portal.startupconsultancyofficial.com/) |
| **WhatsApp automation CRM** | Self-hosted n8n workflows for client messaging and follow-up | [startupconsultancyofficial.com](https://startupconsultancyofficial.com/) |
| **JQ AI Solutions** | Company platform and AI services website | [jqaisolutions.com](https://jqaisolutions.com/) |
| **Muslim 360** | Android app, published on Google Play | [Google Play](https://play.google.com/store/apps/details?id=com.foxentech.muslim) |

## Tech stack

| Area | Tools |
| --- | --- |
| **AI and ML** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=flat-square&logo=deepgram&logoColor=black) ![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logo=elevenlabs&logoColor=white) |
| **Backend and cloud** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![Telnyx](https://img.shields.io/badge/Telnyx-00E599?style=flat-square&logo=telnyx&logoColor=black) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) |
| **Automation and tools** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |

## GitHub at a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="GitHub activity over the last 12 months: contributions, commits, public repositories, stars and followers" src="assets/stats-light.svg" width="100%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg">
  <img alt="Contributions per week over the last 12 months" src="assets/activity-light.svg" width="100%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
  <img alt="Share of code by language across public repositories" src="assets/languages-light.svg" width="100%">
</picture>

<sub>Generated from the GitHub API by <a href="scripts/profile_stats.py">scripts/profile_stats.py</a> and refreshed daily.</sub>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ishtiaq-ahmed-dev&color=2a78d6&style=flat-square&label=Profile%20views" alt="Profile views"><br>
  <sub>© 2026 Ishtiaq Ahmed</sub>
</p>
