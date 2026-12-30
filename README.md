<div align="center">

<h1>Hi there 👋, I'm Kishorekumar S</h1>

<h3>Aspiring AI/ML Engineer | 2026 EEE Graduate | Machine Learning, Data Science &amp; Generative AI</h3>

<p>
  <a href="mailto:kishorekumar.eee08@gmail.com">
    <img src="assets/badge-email.svg" alt="Email">
  </a>
  <a href="https://linkedin.com/in/kishorekumar-eee">
    <img src="assets/badge-linkedin.svg" alt="LinkedIn">
  </a>
</p>

<p>
  <sub>2026 Electrical &amp; Electronics Engineering graduate transitioning into AI/ML through hands-on machine learning, data automation, and deployed web applications.</sub>
</p>

<p>
  <a href="#-about-me">About</a> •
  <a href="#-engineering--ai-journey">Journey</a> •
  <a href="#-featured-projects">Projects</a> •
  <a href="#-tech-stack--skills">Tech Stack</a> •
  <a href="#-credentials--workshops">Credentials</a>
</p>

</div>

---

## 👨‍💻 About Me

I'm a **2026 Electrical and Electronics Engineering graduate** from Chennai, India, transitioning into **AI/ML Engineering** and **Data Science**.

My core technical focus is on **Python**, **SQL**, **Machine Learning**, and **Data Science**, built through practical, industry-derived project implementations covering data preparation, imbalanced classification benchmarking, MySQL pipelines, and deployed FastAPI applications.

Alongside supervised machine learning, I am actively learning and building with **Deep Learning**, **Generative AI**, **Large Language Models (LLMs)**, **Retrieval-Augmented Generation (RAG)**, and **Agentic AI**.

I learn best by building end-to-end systems—turning raw datasets and problem statements into structured, reproducible, and testable software.

**Career Objective:** Entry-level **AI/ML Engineer**, **Machine Learning Engineer**, or **Data/AI Engineer** roles where I can contribute to applied machine learning and data-driven software systems.

---

## 🧭 Engineering &amp; AI Journey

```mermaid
flowchart LR
    classDef eee fill:#120924,stroke:#ffb703,stroke-width:2px,color:#ffffff
    classDef data fill:#1a1136,stroke:#00f0ff,stroke-width:2px,color:#ffffff
    classDef ml fill:#0b2545,stroke:#2dd4bf,stroke-width:2px,color:#ffffff
    classDef ai fill:#1b0b2e,stroke:#ff007f,stroke-width:2px,color:#ffffff

    EEE["⚡ EEE Foundation<br/>Embedded Systems &amp;<br/>2 Patented Innovations"]:::eee --> DATA["🐍 Python, SQL &amp; Data Automation<br/>MAP Compliance &amp; Matching Engine"]:::data
    DATA --> ML["🧠 ML, Data Science &amp; Deep Learning<br/>MeridianRisk, GridSense AI &amp; PowerCast AI"]:::ml
    ML --> GENAI["✨ GenAI, LLMs, RAG &amp; Agentic AI<br/>FIT4U AI Coach &amp; Ongoing Exploration"]:::ai
```

---

## 🚀 Featured Projects

### 🤖 AI, Machine Learning &amp; Data Engineering Projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h4>🏦 <a href="https://github.com/itzzkishore/bad-debt-prediction-meridianrisk">MeridianRisk — Bad Debt Prediction &amp; Credit Risk Assessment</a> &nbsp;|&nbsp; <a href="https://meridianrisk-app-production.up.railway.app/">Live Application &rarr;</a></h4>
      <p>
        An industry-derived credit-risk implementation developed through ProITbridge training using modified project datasets <em>(individual learner adaptation, not an original client deliverable or ProITbridge-endorsed product)</em>.
      </p>
      <ul>
        <li>Prepared and merged multi-source application and bureau records across 91,822 customer profiles (90 features).</li>
        <li>Benchmarked <strong>5 ML algorithms</strong> (Logistic Regression, Random Forest, XGBoost, CatBoost, HistGradientBoosting) across <strong>15 experiments</strong> with <strong>MLflow</strong> tracking and global <strong>SHAP</strong> analysis.</li>
        <li>Built an equal-weight <strong>Soft Voting Ensemble</strong> (Combined XGBoost, CatBoost, HistGradientBoosting) served via a <strong>FastAPI + Jinja2</strong> web app, containerized with <strong>Docker</strong> and deployed on <strong>Railway</strong>.</li>
      </ul>
      <p><strong>Tech Stack:</strong> <code>Python</code> • <code>pandas</code> • <code>scikit-learn</code> • <code>XGBoost</code> • <code>CatBoost</code> • <code>MLflow</code> • <code>SHAP</code> • <code>FastAPI</code> • <code>Jinja2</code> • <code>Docker</code> • <code>Railway</code></p>
      <p>
        <a href="https://github.com/itzzkishore/bad-debt-prediction-meridianrisk">View Repository &rarr;</a> &nbsp;|&nbsp;
        <a href="https://meridianrisk-app-production.up.railway.app/">Live Application &rarr;</a>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>🌐 <a href="https://github.com/itzzkishore/GridSense-AI">GridSense AI — Tamil Nadu Short-Term Electricity Load Forecasting</a> &nbsp;|&nbsp; <a href="https://gridsenseai-three.vercel.app">Live Application &rarr;</a></h4>
      <p>
        Focused, production-minded load forecasting platform for <strong>Tamil Nadu (<code>SOUTH_TN_TNEB</code>)</strong> distilled from my final-year capstone — zero mock tabs, zero simulated telemetry, and a single regional XGBoost artifact (<code>78.93 MiB</code> via Git LFS).
      </p>
      <ul>
        <li>Forecasts <strong>24 hours ahead (96 × 15-min steps)</strong> from validated 7-day CSV windows (<code>672</code> rows) using <strong>96 direct XGBoost regressors</strong> across 21 engineered lag, rolling, and calendar features with conformal <strong>Q10–Q90</strong> uncertainty bands.</li>
        <li>Strict zero-fallback validation (ISO-8601 UTC millisecond &amp; gap/duplicate checks), optional weather feature suggestions, and honest purged Stage 3.1 benchmarking (<strong>−19.2% MAE</strong>, <strong>90.9% Q90 coverage</strong> in diagnostic V2 residual XGBoost).</li>
        <li>Built with <strong>Next.js 15</strong>, <strong>FastAPI</strong>, live <strong>OpenWeather</strong> (Chennai / Madurai / Coimbatore), and a <strong>Groq LLM</strong> (<code>openai/gpt-oss-120b</code>) assistant; deployed on <strong>Vercel + Railway</strong> with stateless public demo mode.</li>
      </ul>
      <p><strong>Tech Stack:</strong> <code>Python</code> • <code>XGBoost</code> • <code>FastAPI</code> • <code>Next.js 15</code> • <code>TypeScript</code> • <code>Recharts</code> • <code>Groq LLM</code> • <code>OpenWeather</code> • <code>Docker</code> • <code>Vercel</code> • <code>Railway</code></p>
      <p>
        <a href="https://github.com/itzzkishore/GridSense-AI">View Repository &rarr;</a> &nbsp;|&nbsp;
        <a href="https://gridsenseai-three.vercel.app">Live Application &rarr;</a>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>⚡ <a href="https://github.com/itzzkishore/PowerCast-AI">PowerCast AI — Short-Term Grid-Level Load Forecasting System Using a Multi-Horizon Ensemble with XGBoost</a> <em>(Published Final-Year EEE Capstone)</em></h4>
      <p>
        End-to-end 15-minute regional electricity demand forecasting platform combining direct multi-horizon XGBoost modeling, conformal uncertainty intervals, live weather/LLM integrations, and a full-stack web command center (originally paired with an <strong>ESP32 + ACS712 + ZMPT101B</strong> IoT sensing prototype in the capstone report).
      </p>
      <ul>
        <li>Forecasts <strong>24 hours ahead (96 × 15-min steps)</strong> from 7-day load windows (<code>672</code> observations) using <strong>96 XGBoost regressors</strong> across 21 engineered lag, rolling, and calendar features (<code>SOUTH_TN_TNEB</code> &amp; <code>SWISS_GRID</code>).</li>
        <li>Implemented strict purged time-series evaluation, diagnostic residual-learning V2 experiments (<strong>−19.2% MAE</strong> vs. original artifact, <strong>90.9% Q90 coverage</strong>), and zero-fallback CSV validation.</li>
        <li>Built with <strong>Next.js 15</strong>, <strong>FastAPI</strong>, live <strong>OpenWeather</strong> telemetry, and a <strong>Groq LLM</strong> (<code>openai/gpt-oss-120b</code>) grid assistant, with optional <strong>Supabase Auth/RLS</strong> and <strong>Docker</strong> recipes.</li>
      </ul>
      <p><strong>Tech Stack:</strong> <code>Python</code> • <code>XGBoost</code> • <code>FastAPI</code> • <code>Next.js 15</code> • <code>TypeScript</code> • <code>Groq LLM</code> • <code>Supabase</code> • <code>Docker</code> • <code>ESP32 (Capstone)</code></p>
      <p><a href="https://github.com/itzzkishore/PowerCast-AI">View Repository &rarr;</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 <a href="https://github.com/itzzkishore/MAP-Compliance-Monitoring-Project">MAP Compliance Monitoring System</a></h4>
      <p>
        An industry-derived Minimum Advertised Price (MAP) compliance monitoring implementation completed through ProITbridge training using modified project datasets.
      </p>
      <ul>
        <li>Consolidated multi-source seller snapshots in <strong>Python/pandas</strong> with multi-currency price standardization to INR.</li>
        <li>Implemented MAP/LPP pricing calculations and rule-based violation classification across a <strong>9-table MySQL</strong> architecture with SQL validation scripts.</li>
        <li>Automated generation of draft Word (<code>.docx</code>) warning notices for human-in-the-loop review (no automated emails or enforcement).</li>
      </ul>
      <p><strong>Tech Stack:</strong> <code>Python</code> • <code>pandas</code> • <code>MySQL</code> • <code>SQL</code> • <code>SQLAlchemy</code> • <code>PyMySQL</code> • <code>python-docx</code></p>
      <p><a href="https://github.com/itzzkishore/MAP-Compliance-Monitoring-Project">View Repository &rarr;</a></p>
    </td>
    <td width="50%" valign="top">
      <h4>🏋️ <a href="https://github.com/itzzkishore/FIT4U---AI-Personal-Fitness-Coach">FIT4U — AI Personal Fitness Coach</a> &nbsp;|&nbsp; <a href="https://fit4u-ai.vercel.app/">Live Demo &rarr;</a></h4>
      <p>
        Full-stack streaming AI fitness coaching platform built with an <strong>Editorial Athletic UI</strong> (Signal Lime accent), profile-aware coaching, structured workout plans, and progress analytics.
      </p>
      <ul>
        <li>Real-time streaming chat via <strong>Groq</strong> (<code>openai/gpt-oss-120b</code>, low-latency mode) with automatic chat titles (<code>openai/gpt-oss-20b</code>) and persistent conversation history.</li>
        <li>Schema-enforced weekly workout generation &amp; one-click plan extraction using <strong>Gemini 2.5 Flash</strong> + <strong>Zod</strong>, paired with day checklists, streaks, and a 7-day <strong>Recharts</strong> dashboard.</li>
        <li>Secured with <strong>Google OAuth (NextAuth v5)</strong> and parameterized SQL on <strong>Neon PostgreSQL</strong> (<code>@auth/pg-adapter</code>); deployed on <strong>Vercel</strong>.</li>
      </ul>
      <p><strong>Tech Stack:</strong> <code>Next.js 16</code> • <code>React 19</code> • <code>TypeScript</code> • <code>Tailwind CSS v4</code> • <code>Neon PostgreSQL</code> • <code>NextAuth v5</code> • <code>Groq LLM</code> • <code>Gemini 2.5 Flash</code> • <code>Recharts</code> • <code>Vercel</code></p>
      <p>
        <a href="https://github.com/itzzkishore/FIT4U---AI-Personal-Fitness-Coach">View Repository &rarr;</a> &nbsp;|&nbsp;
        <a href="https://fit4u-ai.vercel.app/">Live Demo &rarr;</a>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>🔍 <a href="https://github.com/itzzkishore/campus-lost-and-found">Campus Lost &amp; Found Matching Engine</a> &nbsp;|&nbsp; <a href="https://itzzkishore.github.io/campus-lost-and-found/">Live Demo &rarr;</a></h4>
      <p>
        Web application that matches lost and found campus items using <strong>weighted heuristic scoring</strong> and <strong>Jaccard keyword similarity</strong>, backed by <strong>Supabase</strong> and anti-fraud claim verification.
      </p>
      <p><strong>Tech Stack:</strong> <code>HTML</code> • <code>CSS</code> • <code>JavaScript</code> • <code>Supabase</code></p>
      <p>
        <a href="https://github.com/itzzkishore/campus-lost-and-found">View Repository &rarr;</a> &nbsp;|&nbsp;
        <a href="https://itzzkishore.github.io/campus-lost-and-found/">Live Demo &rarr;</a>
      </p>
    </td>
  </tr>
</table>

### ⚡ Patented Hardware &amp; Engineering Innovations

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⛽ <a href="https://github.com/itzzkishore/ADC-Fuel-Indicator">ADC Fuel Indicator</a> <em>(Patented Innovation)</em></h4>
      <p>Digital fuel level indicator built using a microcontroller (MCU) and ultrasonic sensor <em>(Patent Application No: 202341014141)</em>.</p>
      <p><strong>Tech Stack:</strong> <code>Embedded Systems</code> • <code>MCU</code> • <code>Ultrasonic Sensors</code></p>
      <p><a href="https://github.com/itzzkishore/ADC-Fuel-Indicator">View Repository &rarr;</a></p>
    </td>
    <td width="50%" valign="top">
      <h4>🔋 <a href="https://github.com/itzzkishore/Portable-Power-Mixer">Portable Power Mixer</a> <em>(Patented Innovation)</em></h4>
      <p>Solar-powered portable mixer designed for sustainable off-grid usage <em>(Patent Application No: 202441017998)</em>.</p>
      <p><strong>Tech Stack:</strong> <code>Electrical &amp; Electronics Engineering</code> • <code>Solar Power Systems</code></p>
      <p><a href="https://github.com/itzzkishore/Portable-Power-Mixer">View Repository &rarr;</a></p>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack &amp; Skills

#### Programming &amp; Data
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0F766E?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

#### Machine Learning &amp; Forecasting
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-153052?style=for-the-badge)
![CatBoost](https://img.shields.io/badge/CatBoost-0D9488?style=for-the-badge)
![Optuna](https://img.shields.io/badge/Optuna-1E406B?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)
![Time-Series Forecasting](https://img.shields.io/badge/Time--Series_Forecasting-0C203A?style=for-the-badge)
![Deep Learning](assets/badge-deep-learning.svg)
![SHAP](https://img.shields.io/badge/SHAP-334155?style=for-the-badge)

#### AI &amp; Generative AI
![Generative AI & LLMs](assets/badge-genai-llms.svg)
![RAG & Agentic AI](assets/badge-rag-agentic.svg)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge)
![Google Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

#### Frameworks, Testing &amp; Deployment
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-00E599?style=for-the-badge&logo=postgresql&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Git](https://img.shields.io/badge/Git_%26_Git_LFS-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

#### Hardware &amp; IoT
![ESP32](https://img.shields.io/badge/ESP32-0C203A?style=for-the-badge&logo=espressif&logoColor=white)
![Embedded Systems](https://img.shields.io/badge/Embedded_Systems-334155?style=for-the-badge)

---

## 📜 Credentials &amp; Workshops

<details>
<summary><strong>Click to expand certifications &amp; technical workshops</strong></summary>

### Certifications
- **Embedded Systems &amp; IoT** — IIT Madras Pravartak Technologies Foundation
- **Gen AI – Prompt Engineering** — Nunnari Labs Pvt. Ltd.
- **Innovation Ambassador** — Ministry of Education, AICTE &amp; IIC

### Workshops
- **Rocket Design &amp; Fabrication** — Vaayusasthra Aerospace
- **3D Printing** — Vaayusasthra Aerospace
- **Reverse Engineering** — Vaayusasthra Aerospace
- **Robotics** — Techentive Academy

</details>
