<div align="center">

<a href="https://www.valeport.space">
  <img src="./assets/banner.svg" alt="Valentine Agam — Software Engineer" width="100%" />
</a>

<br /><br />

<a href="https://www.valeport.space"><img src="https://img.shields.io/badge/Portfolio-valeport.space-161b22?style=flat-square&labelColor=0d1117&color=2ea043" alt="Portfolio" /></a>
&nbsp;
<a href="https://www.linkedin.com/in/valentine-a-a278a7254"><img src="https://img.shields.io/badge/LinkedIn-valentine--a-161b22?style=flat-square&labelColor=0d1117&color=30363d" alt="LinkedIn" /></a>
&nbsp;
<a href="mailto:valentineagam6@gmail.com"><img src="https://img.shields.io/badge/Email-valentineagam6%40gmail.com-161b22?style=flat-square&labelColor=0d1117&color=30363d" alt="Email" /></a>
&nbsp;
<a href="https://www.valeport.space/Valentine_Resume_2026_Data.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF_2026-161b22?style=flat-square&labelColor=0d1117&color=30363d" alt="Résumé" /></a>

</div>

<br />

I build production software across hospital operations, native systems, and applied ML—focusing on work where latency, accuracy, and uptime can be measured after launch. Currently open to **Software Engineering** and **AI/ML** roles.

<br />

<table>
<tr>
<td width="33.3%" valign="top">

**Hospital Miri**  
<sup>OPERATIONS PLATFORMS</sup>

Replacing paper workflows with production web systems for staff onboarding, patient wayfinding, and internal tracking.

</td>
<td width="33.3%" valign="top">

**Scribear**  
<sup>CO-FOUNDER · PRODUCT ENGINEERING</sup>

Shipping client platforms end-to-end from schema design to deployment, including Pelita Clinic, Miri City Medical Centre, and Amazing Penan Store.

</td>
<td width="33.3%" valign="top">

**Systems & Applied AI**  
<sup>PERFORMANCE · EXPLAINABILITY</sup>

Writing low-latency native pipelines, explainable ML diagnostics, and lean developer tooling built for real-world constraints.

</td>
</tr>
</table>

<br />

## Selected Work

<table>
<tr>
<td width="50%" valign="top">

### [CoNET](https://github.com/nishika25-ta/CoNET)
<sup>SYSTEMS &nbsp;·&nbsp; WINDOWS &amp; ANDROID</sup>

Turns an Android tablet into a low-latency second Windows monitor over USB or Wi-Fi, with bidirectional pen and touch input.

**`141 fps`** at 2880×1800 &nbsp;·&nbsp; **`6.4 ms`** capture-to-wire &nbsp;·&nbsp; 2 h soak-tested

<code>Rust</code> &nbsp; <code>Kotlin</code> &nbsp; <code>Media Foundation</code>

</td>
<td width="50%" valign="top">

### [XAI-PE Analyzer](https://github.com/nishika25-ta/XAI)
<sup>SECURITY &nbsp;·&nbsp; EXPLAINABLE ML</sup>

Detects malware in Windows PE executables and surfaces per-prediction feature attributions so analysts can audit every verdict.

**`412`** features explained with SHAP &nbsp;·&nbsp; EMBER-ready pipeline

<code>Python</code> &nbsp; <code>XGBoost</code> &nbsp; <code>SHAP</code> &nbsp; <code>Flask</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [One-in-All](https://github.com/nishika25-ta/all_in_one)
<sup>DEVELOPER TOOLS &nbsp;·&nbsp; MULTI-AGENT</sup>

Desktop workspace running Claude Code, Codex, and Hermes side by side—each isolated with its own chat, folder, terminal, and image input.

**`3`** coding agents in one window &nbsp;·&nbsp; bring-your-own accounts

<code>Electron</code> &nbsp; <code>Node.js</code> &nbsp; <code>xterm.js</code>

</td>
<td width="50%" valign="top">

### [The Dunderlala](https://github.com/nishika25-ta/DunderLala)
<sup>DEVELOPER TOOLS &nbsp;·&nbsp; 3D &amp; AI</sup>

Interactive 3D office environment where a coordinated team of Claude Code agents collaborates on a codebase in real time.

**`69k → 27k`** tokens per short message in lean mode

<code>Node.js</code> &nbsp; <code>Three.js</code> &nbsp; <code>Claude Code</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Darklace](https://github.com/nishika25-ta/Darklace-AI)
<sup>APPLIED AI &nbsp;·&nbsp; REAL-TIME AUDIO</sup>

Always-on-top meeting assistant that transcribes incoming questions and streams concise two-sentence answers over any window.

**Streamed** inference via Llama 3.3 70B on Groq

<code>Python</code> &nbsp; <code>Electron</code> &nbsp; <code>WebSockets</code>

</td>
<td width="50%" valign="top">

### [Oil Palm Detection](https://www.valeport.space)
<sup>COMPUTER VISION &nbsp;·&nbsp; GIS</sup>

Automated aerial imagery pipeline for oil-palm estates that detects tree anomalies and compiles field-ready spatial reports.

**`92%`** detection accuracy &nbsp;·&nbsp; Sarawak Oil Palms

<code>YOLO</code> &nbsp; <code>TensorFlow</code> &nbsp; <code>OpenCV</code> &nbsp; <code>QGIS</code>

</td>
</tr>
</table>

<br />

## Experience

| Period | Role & Organization | Scope |
| :--- | :--- | :--- |
| `2026` | **Digital Systems** · Hospital Miri | Replaced paper staff onboarding with Next.js + PostgreSQL on Kubernetes; built wayfinding and tracking tools. |
| `2025 – Now` | **Co-Founder** · Scribear | Architected and shipped client platforms end-to-end from database schema to production deployment. |
| `2026` | **Backend Engineer** · Zenara Jaya | Built AI applicant tracking with automated resume parsing and OCR pipelines. |
| `2024` | **GIS & CV Intern** · Sarawak Oil Palms | Delivered aerial anomaly detection reaching `92%` accuracy with YOLO, OpenCV, and QGIS. |

<details>
<summary>Career graph (<code>git log --graph</code>)</summary>
<br />

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'valentine'}}}%%
gitGraph
  commit id: "UNIMAS"
  branch sarawak-oil-palms
  commit id: "aerial detection, 92%"
  checkout valentine
  merge sarawak-oil-palms id: "GIS intern" tag: "2024"
  commit id: "B.Sc. graduate" tag: "2025"
  branch zenara-jaya
  commit id: "AI applicant tracking"
  commit id: "resume parser + OCR"
  checkout valentine
  merge zenara-jaya id: "backend engineer" tag: "2026"
  branch scribear
  commit id: "co-founded Scribear"
  checkout valentine
  branch hospital-miri
  commit id: "staff onboarding"
  commit id: "wayfinding + tracking"
  checkout scribear
  commit id: "client platforms"
  checkout valentine
  commit id: "open to SWE & AI/ML" type: HIGHLIGHT
```

</details>

<br />

## Stack & Shipped

| Layer | Tools |
| :--- | :--- |
| **Languages** | `Python` · `TypeScript` · `JavaScript` · `Rust` · `Kotlin` · `SQL` |
| **Backend & Data** | `FastAPI` · `Flask` · `Node.js` · `PostgreSQL` · `Supabase` · `WebSockets` |
| **Frontend & Desktop** | `Next.js` · `React` · `Tailwind CSS` · `Three.js` · `Electron` · `Flutter` |
| **AI / ML & Vision** | `TensorFlow` · `YOLO` · `OpenCV` · `XGBoost` · `LightGBM` · `SHAP` |
| **Infrastructure** | `Docker` · `Kubernetes` · `DigitalOcean` · `Vercel` · `Linux` · `CI/CD` |

```diff
@@ shipped in 2026 @@
+ CoNET 1.0.1          tablet as a second monitor · 141 fps at 2880×1800 · 2 h soak test
+ XAI-PE redesign      malware verdicts explained across 412 SHAP features
+ The Dunderlala       3D agent office · 69k → 27k tokens per short message in lean mode
+ Darklace 1.1         real-time meeting assistant with a redesigned chat interface
@@ retired @@
- paper onboarding     replaced at Hospital Miri with Next.js, PostgreSQL, and Kubernetes
```

<details>
<summary>Certifications & Education</summary>
<br />

| Credential | Issuer |
| :--- | :--- |
| **CompTIA Security+** | CompTIA · 2026 |
| **Machine Learning Specialization** | Stanford Online & DeepLearning.AI |
| **AWS Cloud Technical Essentials** | Amazon Web Services |
| **Ethical Hacking with Open Source Tools** | IBM |
| **B.Sc. Cognitive Science** (Minor in Computer Science) | UNIMAS · 2025 · Mobile Application Development Award |

</details>

<br />

<div align="center">

<sub>Miri, Borneo &nbsp;·&nbsp; <a href="mailto:valentineagam6@gmail.com">valentineagam6@gmail.com</a></sub>

</div>
