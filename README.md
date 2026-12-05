### Hi, I'm Ameen 👋

I build **education software end to end** — Android apps, Flutter desktop clients, web SPAs,
Node backends, and the AI layers that sit between them. Arabic is a first-class language in
everything I ship, not a translation added at the end.

---

## 🚀 Selected work

The first two are public and installable today. The other two live in **private repositories** under active development — I am glad to walk through the architecture or grant access on request.

<table>
<tr>
<td width="50%" valign="top">

### [iLearn](https://github.com/ameen68-ali/i_learn_app)

Arabic-first self-learning app for Android. Import a course from a ZIP/RAR archive or a
YouTube playlist, then watch with dual subtitles, take timestamped notes, ask a lesson-aware
AI tutor, and review with spaced-repetition cards — all on the device, offline.

`Kotlin` `Jetpack Compose` `Media3` `SQLite` `yt-dlp` `LLM APIs`

[![iLearn APK](https://img.shields.io/github/v/release/ameen68-ali/i_learn_app?label=Download%20APK&color=2ea043)](https://github.com/ameen68-ali/i_learn_app/releases/latest)

</td>
<td width="50%" valign="top">

### [EduPy](https://github.com/ameen68-ali/edupy)

Jupyter-style notebooks that run Python entirely on the phone. CPython 3.10 embedded with
Chaquopy, NumPy/Pandas/Matplotlib ready out of the box, real plots written to `outputs/` —
no server, no remote kernel, no connection needed.

`Flutter` `Dart` `CPython 3.10` `Chaquopy` `Kotlin`

[![EduPy APK](https://img.shields.io/github/v/release/ameen68-ali/edupy?label=Download%20APK&color=2ea043)](https://github.com/ameen68-ali/edupy/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### APLA AI — Academic Planning & Lecturing Assistant

Enterprise platform for university lecturers and academic administrators: syllabus
extraction, CLO/PLO mapping with bilingual Bloom taxonomy, assessment blueprints and
question banks, ABET/NCAAA compliance reporting, an interactive classroom board, and
simulation studio with four rendering engines (Plotly, Three.js, custom canvas, physics DSL
with RK4 integration).

Also: ChromaDB vector RAG with local Ollama embeddings, an MCP server fleet (charts, OCR,
math visualisation, neural-net diagrams), a durable background worker with leases, backoff
and dead-letter queues, and QTI/GIFT/Moodle exports.

`TypeScript` `React 19` `Express` `ChromaDB` `MCP` `SQLite` `Docker`

</td>
<td width="50%" valign="top">

### iMeet — self-hosted teaching & meeting platform

Institution-owned live classroom platform: SFU audio/video/screen share, breakouts, polls,
Q&A, shared boards, quizzes, gradebook and certificates — deployed on your own Linux server
with no cloud account or vendor SDK.

Full integration surface: LTI 1.3 (Deep Linking, NRPS, AGS), OIDC SSO, SCIM, OneRoster/SIS
import, signed webhooks and OpenAPI. Web SPA plus native Flutter Android and Windows clients
sharing one Dart codebase with native LiveKit media.

`Fastify` `Node.js` `LiveKit SFU` `WebRTC` `Redis` `SQLite` / `PostgreSQL` `Caddy` `Docker`

</td>
</tr>
</table>

---

## 🧰 What I work with

| Layer | Tools |
|---|---|
| **Mobile** | Kotlin · Jetpack Compose · Material 3 · Media3 / ExoPlayer · Android SDK · Flutter · Dart |
| **Frontend** | TypeScript · React 19 · Vite · Plotly · Three.js · p5.js / D3 · Web Audio |
| **Backend** | Node.js · Express · Fastify · REST · SSE · background workers · Redis |
| **Data** | SQLite (WAL) · PostgreSQL · PGlite · ChromaDB · embeddings & RAG |
| **AI** | OpenAI / Anthropic / Gemini API formats · MCP servers · local Ollama · prompt pipelines · evals |
| **Real-time** | LiveKit SFU · WebRTC · STUN/TURN · TLS termination (Caddy) |
| **Enterprise** | LTI 1.3 · OIDC · SCIM · OneRoster · QTI / GIFT / Moodle XML · ABET & NCAAA |
| **Platform** | Docker Compose · Linux deployment · Playwright · Vitest · gitleaks / Trivy · Git |
| **Also** | Python · CPython embedding (Chaquopy) · PowerShell |

## 🎯 How I think about software

- **Offline first.** A learning tool that dies on a plane is not a learning tool.
- **Arabic is a product requirement**, not a translation layer — RTL, typography, and terminology shape the design.
- **Ship something installable.** A repository without a runnable build is a draft.
- **Write the limitations down** before the feature list. Users forgive a known gap; they do not forgive a surprise.

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/eng-ameen-ali/) · [Email](mailto:ameen68.ali@gmail.com) · Based in Yemen

<sub>Open to feedback, issues, and collaborations on education software, offline-first architecture, and Arabic-language tooling.</sub>
