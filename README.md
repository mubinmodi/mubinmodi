<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0B7285,100:5A2D82&text=Mubin%20Modi&fontColor=ffffff&fontSize=56&fontAlignY=36&desc=AI%20and%20Machine%20Learning%20Engineer&descSize=18&descAlignY=58" width="100%" alt="Mubin Modi, AI & Machine Learning Engineer" />

<p align="center">
  <a href="https://github.com/mubinmodi">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=900&color=0B7285&center=true&vCenter=true&width=620&lines=Building+multi-agent+systems+that+negotiate;Shipping+real-time+computer+vision;Turning+public+data+into+live+products;Interpretable+ML+for+healthcare" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mubinmodi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:modi.mu@northeastern.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/mubinmodi/mubinmodi/blob/main/Mubin_Modi_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0B7285?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume (PDF)"></a>
  <img src="https://img.shields.io/badge/MS-Northeastern_University-C8102E?style=for-the-badge" alt="MS, Northeastern University">
</p>

I build AI systems end to end: agents that coordinate and explain their decisions, vision pipelines that run on live camera feeds, and data products that ship with a real front end and a real deployment. I'm an AI Engineer at Apriqot, with an MS from Northeastern, working on applied ML problems in healthcare, safety and public data.

```python
mubin = {
    "focus":    ["agentic AI", "computer vision", "LLM systems", "interpretable ML"],
    "shipping": "FastAPI + React apps, containerized, deployed on AWS",
    "lately":   "multi-agent negotiation, synthetic populations, clinical-trial data",
    "open_to":  "ML / AI engineering roles",
}
```

## 💼 Experience

| Role | What I did |
|:--|:--|
| **AI Engineer** · Apriqot<br/><sub>Oct 2026 – present</sub> | Interactive 3D analytics platform (FastAPI, DuckDB, deck.gl) for synthetic-population demographics and health-risk estimates; household placement that cut allocation error 38% on held-out blocks |
| **AI Engineer** · Humanitarians AI<br/><sub>Jul 2026 – Oct 2026</sub> | LLM agent that decides whether AI-drawn organ contours in radiation therapy are clinically usable; controller/tool split so MedGemma picks steps and deterministic tools compute every metric |
| **ML Engineer** · Decompute<br/><sub>Jan 2025 – Jun 2025</sub> | RAG pipelines, custom tools and an agent orchestrator for enterprise workflows; gold datasets and automated evals; fine-tuned SLMs served with vLLM and Triton |
| **Software Engineer** · CitiusTech<br/><sub>Nov 2021 – Mar 2023</sub> | Ingestion backbone moving 2M+ patient records a month into PostgreSQL and MongoDB with Airflow; MLOps pipelines; clinical imaging model services on Amazon EKS |

🎓 **M.S. Computer Science Engineering (Data Science)**, Northeastern University · 2023 – 2025 · GPA 3.75

<p align="center">
  <a href="https://github.com/mubinmodi/mubinmodi/blob/main/Mubin_Modi_Resume.pdf"><img src="https://img.shields.io/badge/📄_Download_full_resume-0B7285?style=for-the-badge" alt="Download full resume"></a>
</p>

## 🚀 Latest Work

<table>
<tr>
<td width="50%" valign="top">

### 🥕 [HarvestNet](https://github.com/mubinmodi/UCSC_HACK_HARVESTNET)
<sub>Hackathon · Cisco "When AI Agents Disagree" track</sub>

Every food bank and donor gets its own AI agent. The agents bid and counter over surplus produce item by item, so fresh food reaches low-income families instead of the trash, with no central allocator. Staff approve each exact version, and a cooler failure triggers an automatic re-plan.

`Claude` `Cisco AGNTCY` `A2A` `n8n` `AWS SES` `TypeScript`

</td>
<td width="50%" valign="top">

### 🦺 [Zonewatch](https://github.com/mubinmodi/Zonewatch)
<sub>Real-time computer vision</sub>

People counting and construction-site danger zones on live camera feeds. Draw a zone on any camera (RTSP, HLS, webcam, or a phone through a link) and get occupancy, distinct visitors, and intrusion incidents with the frame that triggered them.

`YOLO` `RF-DETR` `ByteTrack` `FastAPI` `React` `WebSockets`

</td>
</tr>
<tr>
<td colspan="2" align="center">
  <a href="https://github.com/mubinmodi/Zonewatch"><img src="https://raw.githubusercontent.com/mubinmodi/Zonewatch/main/docs/media/demo-preview.gif" width="88%" alt="Zonewatch demo: danger-zone intrusions, crowd occupancy and incidents" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗺️ [Maine Synthetic Population](https://github.com/mubinmodi/maine_pop)
<sub>Public data · geospatial</sub>

A parcel-level synthetic population for Portland, Maine, built only from public Census and State of Maine data, with an interactive 3D map. Users define health risk models (prevalence + odds ratios) and see estimates with standard errors, area by area.

`Python` `deck.gl` `MapLibre` `FastAPI` `Docker` `AWS ECS`

[**▶ Live demo**](https://ma-5ce4446f22454607ad16ee51e42c72f0.ecs.us-east-2.on.aws)

</td>
<td width="50%" valign="top">

### 📈 [Clinical Trials: Question → Chart](https://github.com/mubinmodi/QuerytoChartService)
<sub>LLM planning · data APIs</sub>

Ask a question in plain English ("How have Keytruda trials changed since 2015?") and get a ready-to-draw chart from the live ClinicalTrials.gov API. The model only plans; plain code does the counting, and every bar and point cites the trials behind it.

`OpenAI` `Claude` `FastAPI` `Redis` `Postgres` `AWS ECS`

[**▶ Live demo**](https://cl-f44fdf3287b047ef971affaa8d767246.ecs.us-east-2.on.aws)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛍️ [Rekomme](https://github.com/mubinmodi/Rekomme-AI-shopping-assistant)
<sub>RAG · agents</sub>

A shopping assistant that grounds product picks in Reddit discussions, live web search, expert reviews and real-time pricing, with hallucination checks, side-by-side comparisons and context-aware follow-ups.

`LangGraph` `Pinecone` `Airflow` `FastAPI` `React` `Postgres`

</td>
<td width="50%" valign="top">

### 🏦 [SEC Filing Analysis](https://github.com/mubinmodi/Sec-Filing-Analysis)
<sub>Document AI · multi-agent</sub>

A reproducible pipeline for 10-K/10-Q filings: layout detection, OCR, table and XBRL extraction, then RAG-ready chunks with provenance feeding four agents (summary, SWOT, metrics, decision).

`LangChain` `ChromaDB` `Arelle` `Camelot` `DVC`

</td>
</tr>
</table>

## 🏆 Highlight

> [!TIP]
> **2nd Place, BioIT Hackathon** · [**NeST-VNN: Visible Neural Networks for Drug Response in Cancer**](https://github.com/BioITHackathons/Visible-Neural-Networks-for-Drug-Response-in-Cancer-CellMap-VNN-)
>
> An *interpretable* neural network that predicts cancer patient outcomes (survival, recurrence and drug response) from tumor genotype. The architecture mirrors a hierarchical map of biological systems, so each prediction is explained at the level of protein assemblies rather than single genes. I built the end-to-end PyTorch pipeline: cBioPortal ingestion, hierarchy-aware training, annotated predictions, and an interactive dashboard.
>
> 📺 [Demo walkthrough](https://youtu.be/bjEPVhkSdC0) · 🎤 [Presentation](https://view.genially.com/6a0ba1856731f1a27bb6d625)

## 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,cs,php,pytorch,tensorflow,sklearn&perline=8" alt="Languages and ML frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,react,vite,docker,aws,postgres,redis,git,linux&perline=10" alt="Backend, frontend and infrastructure" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" alt="Pinecone">
  <img src="https://img.shields.io/badge/YOLO-111F68?style=flat-square" alt="YOLO">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark">
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
</p>

## 📚 More Projects

<details>
<summary><b>🤖 Generative AI & LLMs</b></summary>
<br/>

| Project | What it does |
|---------|--------------|
| [**LLM Quantization Playbook**](https://github.com/mubinmodi/LLM_quantization_playbook) | Llama 3.2 1B experiments: AWQ 4-bit, QAT with LoRA, and accuracy benchmarking |
| [**Agentic Research Assistant**](https://github.com/mubinmodi/Agentic_AI_FINAL_Project) | Hybrid multi-agent assistant that synthesizes academic literature with exactly one LLM call per query |
| [**Research Paper Assistant**](https://github.com/mubinmodi/ResearchPaperAssistant) | Power Platform research system: RAG Q&A, contradiction detection, and weekly insights across 100+ papers |
| [**Multimodal PDF QA**](https://github.com/mubinmodi/Multimodal-PDF-Question-Answering-RAG-application) | Retrieval-augmented Q&A over multimodal PDFs |
| [**GAIA Model Evaluation Tool**](https://github.com/mubinmodi/Model-Evaluation-Tool-for-GAIA-Dataset) | Streamlit tool benchmarking OpenAI models against GAIA test cases |
| [**Strategic Delegation (Botspeak)**](https://github.com/mubinmodi/strategic-delegation-botspeak) | Streamlit app on human-AI task delegation through comparative advantage |

</details>

<details>
<summary><b>🧠 Deep Learning & Computer Vision</b></summary>
<br/>

| Project | What it does |
|---------|--------------|
| [**Tennis Analysis**](https://github.com/mubinmodi/Tennis-Analysis-with-Yolo-and-CNNs) | YOLOv8 player and ball detection plus CNN court keypoints to measure shot and player speed |
| [**Lake Michigan Rainfall Prediction**](https://github.com/mubinmodi/Deep-Learning-for-Multi-Day-Lake-Michigan-Rainfall-Prediction) | Hybrid ConvLSTM + LSTM forecasting multi-day rainfall from satellite data (0.85 recall) |
| [**Crowd Counting**](https://github.com/mubinmodi/Crowdcounting) | Real-time crowd counting with live analytics |
| [**Neural Networks From Scratch**](https://github.com/mubinmodi/Neural-Networks-From-Scratch-in-Python) | Layers, backprop, optimizers, dropout and conv layers in pure NumPy |

</details>

<details>
<summary><b>📊 Data Science & Analytics</b></summary>
<br/>

| Project | What it does |
|---------|--------------|
| [**Treatment Time Prediction**](https://github.com/mubinmodi/treatment-time-prediction) | Predicting patient treatment duration to support hospital capacity planning |
| [**Time Series Forecasting Crash Course**](https://github.com/mubinmodi/timeseries-forecasting-crash-course) | ARIMA, SARIMA and SARIMAX worked end to end on airline and energy data |
| [**Earthquake Analysis & Prediction**](https://github.com/mubinmodi/Earthquake-Analysis-and-Prediction) | Seismic analysis and predictive modeling for early-warning use cases |
| [**Diabetes Readmission Prediction**](https://github.com/mubinmodi/Diabetes-Readmission-Prediction) | Predicting readmission for diabetic patients and the strongest clinical risk factors |
| [**Concrete Strength Analysis**](https://github.com/mubinmodi/Concrete-Strength-Analysis) | 8 models compared; XGBoost best at 0.0988 RMSE |
| [**Airline Data Analysis**](https://github.com/mubinmodi/Airline-Data-Analysis-using-SQL) | SQL analysis to raise seat occupancy and profit per seat |

</details>

<details>
<summary><b>🧰 Tools & Apps</b></summary>
<br/>

| Project | What it does |
|---------|--------------|
| [**Local LaTeX Editor**](https://github.com/mubinmodi/local-latex-editor) | Split-pane Monaco editor with live PDF preview and pdflatex export |
| [**Storage as a Service**](https://github.com/mubinmodi/storage-as-a-service) | Team-built storage web application |
| [**Inventory Management System**](https://github.com/mubinmodi/Inventory-Management-System) | ASP.NET + SQL Server inventory system on a three-layer architecture |

</details>

## 📫 Let's Connect

I'm always happy to talk about agentic systems, applied computer vision, interpretable ML, or new opportunities.

<p align="center">
  <a href="https://www.linkedin.com/in/mubinmodi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:modi.mu@northeastern.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:5A2D82,100:0B7285&section=footer" width="100%" alt="" />
