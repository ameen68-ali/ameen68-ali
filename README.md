### Hi, I'm Ameen 👋

**AI researcher and university lecturer** — MSc in Computer Technology, working on deep learning for
medical image segmentation. I teach AI, computer vision, and mobile development, and I build the
software I wish my students and I had: Android apps, Flutter clients, and the backends behind them.

My rule is simple — if I teach it, I ship it.

---

## 🔬 Research

**MSc thesis — early detection of dental caries from X-ray images.**
A Swin U-Net with multi-scale skip connections for accurate segmentation of carious lesions,
compared against U-Net and Transformer-based baselines. The up-scale multi-skip connection
improves feature fusion across lesion scales, which matters because early caries appear as small,
low-contrast regions that single-scale decoders miss.

**Interests:** deep learning & computer vision · medical image analysis and segmentation ·
vision transformers and attention mechanisms · explainable AI and model interpretability.

`PyTorch` `TensorFlow` `OpenCV` `scikit-learn` `NumPy` `MATLAB`

## 🎓 Teaching

**University Lecturer — AI and IT departments** · Jul 2025 – present
Artificial Intelligence · Image Processing and Computer Vision · Mobile Application Development ·
Expert Systems · Programming Logic and Design. Supervising student projects and mentoring in
Python, machine learning, and deep learning.

## 🚀 Selected work

The first two are public and installable today. The others are **private** — commercial or in active
development — and I am glad to walk through the architecture or grant access on request.

<table>
<tr>
<td width="50%" valign="top">

### [iLearn](https://github.com/ameen68-ali/i_learn_app)

Arabic-first self-learning app for Android. Import a course from a ZIP/RAR archive or a YouTube
playlist, then watch with dual subtitles, take timestamped notes, ask a lesson-aware AI tutor, and
review with spaced-repetition cards — all on the device, offline.

`Kotlin` `Jetpack Compose` `Media3` `SQLite` `yt-dlp` `LLM APIs`

[![iLearn APK](https://img.shields.io/github/v/release/ameen68-ali/i_learn_app?label=Download%20APK&color=2ea043)](https://github.com/ameen68-ali/i_learn_app/releases/latest)

</td>
<td width="50%" valign="top">

### [EduPy](https://github.com/ameen68-ali/edupy)

Jupyter-style notebooks that run Python entirely on the phone. CPython 3.10 embedded with Chaquopy,
NumPy/Pandas/Matplotlib ready out of the box, real plots written to `outputs/` — no server, no remote
kernel, no connection needed. Built so students can run a lab exercise on the device they already own.

`Flutter` `Dart` `CPython 3.10` `Chaquopy` `Kotlin`

[![EduPy APK](https://img.shields.io/github/v/release/ameen68-ali/edupy?label=Download%20APK&color=2ea043)](https://github.com/ameen68-ali/edupy/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### APLA AI — Academic Planning & Lecturing Assistant

Platform for university lecturers and academic administrators: syllabus extraction, CLO/PLO mapping
with bilingual Bloom taxonomy, assessment blueprints and question banks, ABET/NCAAA compliance
reporting, an interactive classroom board, and a simulation studio with four rendering engines.

Also: ChromaDB vector RAG with local Ollama embeddings, an MCP server fleet (charts, OCR, math
visualisation, neural-net diagrams), a durable background worker with leases, backoff and
dead-letter queues, and QTI/GIFT/Moodle exports.

`TypeScript` `React 19` `Express` `ChromaDB` `MCP` `SQLite` `Docker`

</td>
<td width="50%" valign="top">

### iMeet — self-hosted teaching & meeting platform

Institution-owned live classroom platform: SFU audio/video/screen share, breakouts, polls, Q&A,
shared boards, quizzes, gradebook and certificates — deployed on your own Linux server with no cloud
account or vendor SDK.

Full integration surface: LTI 1.3 (Deep Linking, NRPS, AGS), OIDC SSO, SCIM, OneRoster/SIS import,
signed webhooks and OpenAPI. Web SPA plus native Flutter Android and Windows clients sharing one Dart
codebase with native LiveKit media.

`Fastify` `Node.js` `LiveKit SFU` `WebRTC` `Redis` `SQLite` / `PostgreSQL` `Caddy` `Docker`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [Accora](https://github.com/ameen68-ali/accora_acc_app) — Arabic-first ERP & accounting suite

Commercial product, source private. Double-entry bookkeeping, multi-warehouse inventory, barcode and
scale-barcode scanning, full purchasing and sales cycles, and a custom report designer with a
built-in formula engine — shipped in Arabic with RTL layouts throughout.

Flutter across Android, iOS, Windows, Linux, macOS and web, with three interchangeable data
backends — SQLite (offline first), Supabase/PostgreSQL, and Microsoft SQL Server — switchable at
runtime without data loss, plus a self-hosted Fastify licensing service with activation
administration.

`Flutter` `Dart` `SQLite` `Supabase` `SQL Server` `Fastify` `PostgreSQL` `RTL`

</td>
</tr>
</table>

---

## 🧰 What I work with

| Layer | Tools |
|---|---|
| **Deep learning** | PyTorch · TensorFlow · Keras · scikit-learn · OpenCV · CNNs, U-Net, Transformers, GANs, autoencoders |
| **Mobile** | Kotlin · Jetpack Compose · Material 3 · Media3 / ExoPlayer · Android SDK · Flutter · Dart |
| **Frontend** | TypeScript · React 19 · Vite · Plotly · Three.js · p5.js / D3 |
| **Backend** | Node.js · Express · Fastify · REST · SSE · background workers · Redis |
| **Data** | SQLite (WAL) · PostgreSQL · PGlite · ChromaDB · embeddings & RAG |
| **AI engineering** | OpenAI / Anthropic / Gemini API formats · MCP servers · local Ollama · evals |
| **Real-time** | LiveKit SFU · WebRTC · STUN/TURN · TLS termination (Caddy) |
| **Enterprise** | LTI 1.3 · OIDC · SCIM · OneRoster · QTI / GIFT / Moodle XML · ABET & NCAAA |
| **Platform** | Docker Compose · Linux deployment · Playwright · Vitest · gitleaks / Trivy · Git |
| **Also** | Python · C++ · C# · SQL · MATLAB · Jupyter · CPython embedding (Chaquopy) |

## 🎯 How I work

- **If I teach it, I ship it.** Every course I run ends with software students can actually install.
- **Offline first.** A learning tool that dies on a plane is not a learning tool.
- **Arabic is a product requirement**, not a translation layer — RTL, typography, and terminology shape the design.
- **Write the limitations down** before the feature list.

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/eng-ameen-ali/) · [Email](mailto:ameen68.ali@gmail.com) · Based in Yemen

<sub>Open to feedback, issues, and research collaborations in medical image analysis, offline-first architecture, and Arabic-language tooling.</sub>
