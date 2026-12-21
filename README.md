## About Me
- Dual-degree student working across AI/ML engineering and applied research - B.Tech in Computer Science and Engineering (AI/ML specialisation) at Vijaybhoomi University, alongside a BS in Data Science at IIT Madras.
- Most recently built a multimodal driver-distraction detection system (vision transformer + geometric features + fused classifier), evaluated on a driver-disjoint split rather than a random one, to test whether it actually generalises to people the model has never seen.
- I build things end-to-end: data pipeline, model, evaluation, and - where it belongs - a usable interface, not just notebooks.

## Featured Projects

**[Explainable Multimodal Driver Distraction Detection](https://github.com/nishi-kasat/driver-distraction-detection)**
MobileViT visual embeddings + MediaPipe geometric features, fused through a ResidualMLP classifier, with SHAP-based explainability. MobileViT-XXS baseline: **84% accuracy**. Fused model: **95.22% validation accuracy, macro F1 0.9534**, evaluated on a driver-disjoint split. SHAP (DeepExplainer) used for global, local, and per-modality attribution.
*Note: training and evaluation are real and verified from saved notebook outputs. The Milestone 7 real-time demo script is a packaging stub - documented plainly in the repo's README rather than hidden.*

**[Agentic Petition Triage Workflow](https://github.com/nishi-kasat/petition-triage)**
Dual-framework implementation (**LangGraph** `StateGraph` + **CrewAI** `Flow`/`Crew`) running locally on Ollama (`qwen2.5:7b`) for academic petition triage. Features adaptive routing, hybrid deterministic Python guardrails + LLM substance critic bounded to 2 automated revisions, and suspend/resume Human-in-the-Loop `interrupt()` checkpoints—with **12/12** pytest unit/integration tests and **12/12** deterministic benchmark cases passing in CI.

**[Document QA Research Assistant](https://github.com/nishi-kasat/document-qa-research-assistant)**
RAG over PDFs/text: chunking via LangChain, swappable embedding backends (sentence-transformers, TF-IDF fallback, Gemini, OpenAI), FAISS/Chroma retrieval, and a relevance-threshold check for out-of-document questions. Runs fully offline via a deterministic extractive fallback when no API key is set.

**[HandGuardCV](https://github.com/nishi-kasat/handguard-cv)**
Real-time hand-proximity safety monitor built entirely with classical CV - HSV/YCrCb skin-color thresholding, contour-based fingertip estimation, geometric distance-to-boundary logic. No deep learning, no MediaPipe - just OpenCV and NumPy.

**[Automated ML Pipeline (Streamlit)](https://github.com/nishi-kasat/automated-ml-pipeline)**
Upload any CSV and get automatic preprocessing, a fixed model zoo trained per problem type, cross-validation capped to the smallest class size, and a downloadable best model - chosen by F1/R² with confusion-matrix and actual-vs-predicted visualizations.

**[Traffic Sign Recognition Benchmark](https://github.com/nishi-kasat/traffic-sign-recognition)**
Head-to-head on GTSRB: SVM on raw pixels (**78.44%**), SVM on HOG features (**80.54%**), CNN (**87.75%**). Includes an honest limitations note on a center-cropped evaluation variant that *hurt* CNN accuracy.

**[Placement Portal](https://github.com/nishi-kasat/placement-portal)**
Multi-role placement management system: Flask + session auth, Vue 3 frontend, Celery/Redis background jobs for reminders and reports, raw-SQL schema migrations at startup.

**[Student Distress Detection System](https://github.com/nishi-kasat/student-distress-detection)**
Rule-based behavioral anomaly detection that generates early distress alerts from daily student data, without relying on a trained classifier for the core logic.

## Project Directory

**Computer Vision & Deep Learning**
- [driver-distraction-detection](https://github.com/nishi-kasat/driver-distraction-detection) - multimodal explainable driver-distraction detection
- [handguard-cv](https://github.com/nishi-kasat/handguard-cv) - classical-CV hand-proximity safety monitor
- [pneumonia-detection](https://github.com/nishi-kasat/pneumonia-detection) - CNN pneumonia classification from chest X-rays
- [traffic-sign-recognition](https://github.com/nishi-kasat/traffic-sign-recognition) - SVM vs. CNN on GTSRB

**AI, NLP & Machine Learning**
- [petition-triage](https://github.com/nishi-kasat/petition-triage) - dual LangGraph & CrewAI agentic triage pipeline with hybrid guardrails & HITL
- [document-qa-research-assistant](https://github.com/nishi-kasat/document-qa-research-assistant) - multi-backend RAG pipeline
- [idea-evaluator](https://github.com/nishi-kasat/idea-evaluator) - embedding + regression-based idea scoring
- [automated-ml-pipeline](https://github.com/nishi-kasat/automated-ml-pipeline) - automated model training platform
- [student-distress-detection](https://github.com/nishi-kasat/student-distress-detection) - rule-based behavioral anomaly detection for early distress alerts

**Full-Stack Development**
- [placement-portal](https://github.com/nishi-kasat/placement-portal) - multi-role placement management system
- [vehicle-parking-app](https://github.com/nishi-kasat/vehicle-parking-app) - Flask vehicle parking management app

**Web Development**
- [my-portfolio](https://github.com/nishi-kasat/my-portfolio) - personal portfolio (React + Vite + Tailwind)
- [finlit-workshop-website](https://github.com/nishi-kasat/finlit-workshop-website) - financial-literacy workshop landing page

## GitHub Stats & Trophies
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=nishi-kasat&hide_border=true&background=0D1117&stroke=161B22&ring=E3D2AE&fire=C9A876&currStreakLabel=E6EDF3&currStreakNum=E6EDF3&sideNums=E6EDF3&sideLabels=8B949E&dates=8B949E" alt="nishi-kasat's GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nishi-kasat&show_icons=true&hide_border=true&bg_color=0D1117&title_color=E3D2AE&icon_color=C9A876&text_color=E6EDF3&border_color=161B22" alt="nishi-kasat's GitHub Stats" width="49%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nishi-kasat&layout=compact&hide_border=true&bg_color=0D1117&title_color=E3D2AE&text_color=E6EDF3&border_color=161B22" alt="Top Languages" width="49%" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=nishi-kasat&theme=gruvbox&no-frame=true&margin-w=8&row=2&column=4" alt="Nishi Kasat's GitHub Trophies" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nishi-kasat&hide_border=true&bg_color=0D1117&color=E3D2AE&line=C9A876&point=E6EDF3&area=true&area_color=161B22&title_color=E3D2AE&text_color=8B949E" alt="nishi-kasat's Activity Graph" />
</p>

## Languages & Tools

> ## Programming Languages
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="48" height="48" style="margin: 4px;" /></p>

> ## AI / ML
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/keras/keras-original.svg" alt="Keras" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/opencv/opencv-original.svg" alt="OpenCV" width="48" height="48" style="margin: 4px;" /></p>
scikit-learn · MediaPipe · LangChain · LangGraph · CrewAI · Ollama · sentence-transformers

> ## Frontend
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="React" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="HTML5" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg" alt="CSS3" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain.svg" alt="Bootstrap" width="48" height="48" style="margin: 4px;" /></p>

> ## Backend
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" alt="Flask" width="48" height="48" style="margin: 4px;" /></p>
FastAPI

> ## Database
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" alt="Redis" width="48" height="48" style="margin: 4px;" /> <img src="https://www.vectorlogo.zone/logos/sqlite/sqlite-icon.svg" alt="SQLite" width="48" height="48" style="margin: 4px;" /></p>

> ## Tools & Deployment
<p align="center"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="Docker" width="48" height="48" style="margin: 4px;" /> <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="48" height="48" style="margin: 4px;" /> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="48" height="48" style="margin: 4px;" /> <img src="https://www.vectorlogo.zone/logos/visualstudio_code/visualstudio_code-icon.svg" alt="VS Code" width="48" height="48" style="margin: 4px;" /></p>
Vercel (deployment)

## Education
- **IIT Madras** - BS in Data Science
- **Vijaybhoomi University** - B.Tech in Computer Science and Engineering, AI/ML specialisation

## Connect with Me
<p align="center">
<a href="https://www.linkedin.com/in/ernishikasat/" target="_blank"><img src="https://raw.githubusercontent.com/gauravghongde/social-icons/9d939e1c5b7ea4a24ac39c3e4631970c0aa1b920/SVG/Color/LinkedIN.svg" alt="LinkedIn" width="40" height="40" style="margin: 0 8px;"/></a>
<a href="https://nishi-kasat.vercel.app/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-nishi--kasat.vercel.app-E3D2AE?style=for-the-badge&logo=vercel&logoColor=1a1a1a" alt="Portfolio" height="28" style="margin: 0 8px;"/></a>
</p>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
</picture>
</div>

<p align="center"><sub>Nishi Kasat</sub></p>
