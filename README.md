<div align="center">

<img src="./assets/terminal-banner.svg" alt="Nishi Kasat — terminal banner" width="100%" />

[![Portfolio](https://img.shields.io/badge/Portfolio-nishi--kasat.vercel.app-C4A7FF?style=flat-square)](https://nishi-kasat.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ernishikasat-E8A0BF?style=flat-square)](https://www.linkedin.com/in/ernishikasat/)

</div>

### About

Dual-degree student working across AI/ML engineering and applied research: a B.Tech in Computer Science and Engineering (AI/ML specialisation) at Vijaybhoomi University, alongside a BS in Data Science at IIT Madras. My work spans computer vision, explainable AI, NLP, and full-stack engineering — most recently a multimodal driver-distraction detection system combining vision transformers, geometric features, and a fused classifier, evaluated on a driver-disjoint split rather than a random one, to test whether it generalises to people the model has never seen.

I build things end-to-end: data pipeline, model, evaluation, and (where it belongs) a usable interface — not just notebooks.

---

### Featured Projects

**[Explainable Multimodal Driver Distraction Detection](https://github.com/nishi-kasat/Driver-Distraction-Detection-System)**
MobileViT visual embeddings + MediaPipe geometric features, fused through a ResidualMLP classifier, with SHAP-based explainability. MobileViT-XXS baseline: **84% accuracy**. Fused model: **95.22% validation accuracy, macro F1 0.9534**, evaluated on a driver-disjoint split (no driver appears in both train and validation). SHAP (DeepExplainer) used for global, local, and per-modality attribution.
*Note: training and evaluation are real and verified from saved notebook outputs. The Milestone 7 real-time demo script is a packaging stub — it does not yet call the live inference pipeline — documented plainly in the repo's README rather than hidden.*

**[Document QA Research Assistant](https://github.com/nishi-kasat/Document-Q-A-Research-Assistant)**
Retrieval-augmented generation over PDFs/text: chunking via LangChain, swappable embedding backends (sentence-transformers, TF-IDF fallback, Gemini, OpenAI), FAISS/Chroma retrieval, and a relevance-threshold check that flags out-of-document questions. Runs fully offline via a deterministic extractive fallback when no API key is set.

**[HandGuardCV](https://github.com/nishi-kasat/HandGuardCV)**
Real-time hand-proximity safety monitor built entirely with classical CV — HSV/YCrCb skin-color thresholding, contour-based fingertip estimation, and geometric distance-to-boundary logic driving SAFE/WARNING/DANGER states. No deep learning, no MediaPipe — just OpenCV and NumPy.

**[Automated ML Pipeline (Streamlit)](https://github.com/nishi-kasat/Automated-ML-Pipeline-with-Streamlit)**
Upload any CSV and get automatic preprocessing, a fixed model zoo trained per problem type, cross-validation capped to the smallest class size, and a downloadable best model — chosen by F1/R² and backed by confusion-matrix and actual-vs-predicted visualizations.

**[Traffic Sign Recognition Benchmark](https://github.com/nishi-kasat/traffic-sign-recognition-benchmark)**
Head-to-head comparison on GTSRB: SVM on raw pixels (**78.44%**), SVM on HOG features (**80.54%**), and a CNN (**87.75%**). Includes an honest limitations note on a center-cropped evaluation variant that *hurt* CNN accuracy, likely because the crop wasn't applied during training either.

**[Placement Portal](https://github.com/nishi-kasat/placement-portal)**
Multi-role placement management system: Flask + session auth, a Vue 3 frontend, Celery/Redis background jobs for reminder emails and reports, and raw-SQL schema migrations at startup.

**[Student Distress Detection System](https://github.com/nishi-kasat/student-distress-detection-system)**
Rule-based behavioral anomaly detection that generates early distress alerts from daily student data, without relying on a trained classifier for the core logic.

---

### Project Directory

**Computer Vision & Deep Learning**
- [Driver-Distraction-Detection-System](https://github.com/nishi-kasat/Driver-Distraction-Detection-System) — multimodal explainable driver-distraction detection
- [HandGuardCV](https://github.com/nishi-kasat/HandGuardCV) — classical-CV hand-proximity safety monitor
- [pneumonia-detection-cnn](https://github.com/nishi-kasat/pneumonia-detection-cnn) — CNN pneumonia classification from chest X-rays
- [traffic-sign-recognition-benchmark](https://github.com/nishi-kasat/traffic-sign-recognition-benchmark) — SVM vs. CNN on GTSRB

**AI, NLP & Machine Learning**
- [Document-Q-A-Research-Assistant](https://github.com/nishi-kasat/Document-Q-A-Research-Assistant) — multi-backend RAG pipeline
- [idea-evaluator](https://github.com/nishi-kasat/idea-evaluator) — embedding + regression-based idea scoring
- [Automated-ML-Pipeline-with-Streamlit](https://github.com/nishi-kasat/Automated-ML-Pipeline-with-Streamlit) — automated model training platform
- [student-distress-detection-system](https://github.com/nishi-kasat/student-distress-detection-system) — rule-based behavioral anomaly detection for early distress alerts

**Full-Stack Development**
- [placement-portal](https://github.com/nishi-kasat/placement-portal) — multi-role placement management system
- [Vehicle-Parking-App](https://github.com/nishi-kasat/Vehicle-Parking-App) — Flask vehicle parking management app

**Web Development**
- [portfolio](https://github.com/nishi-kasat/portfolio) — personal portfolio (React + Vite + Tailwind)
- [finlit-website](https://github.com/nishi-kasat/finlit-website) — financial-literacy workshop landing page

---

### Research & Technical Interests

Explainable AI · Multimodal learning · Computer vision · Document question-answering · Human-centred AI · Applied machine learning

---

### Technical Stack

**Languages** — Python · JavaScript · TypeScript · SQL · HTML/CSS
**AI / ML** — PyTorch · TensorFlow · Keras · scikit-learn
**CV / NLP** — OpenCV · MediaPipe · LangChain · sentence-transformers
**Frontend** — React · Vue · Tailwind CSS · Bootstrap
**Backend** — Flask · FastAPI
**Data / DB** — Pandas · NumPy · SQLite
**Tooling** — Docker · Git · Vercel · Linux

---

### Education

- **IIT Madras** — BS in Data Science
- **Vijaybhoomi University** — B.Tech in Computer Science and Engineering, AI/ML specialisation

### Leadership

- Founder and Secretary, **Karwan-E-Adab** Literary Club — event leadership and cultural coordination

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=nishi-kasat&show_icons=true&theme=dracula&bg_color=0D1117&title_color=C4A7FF&icon_color=E8A0BF&text_color=E6EDF3&border_color=161B22&hide_border=false" alt="GitHub stats" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nishi-kasat&layout=compact&theme=dracula&bg_color=0D1117&title_color=C4A7FF&text_color=E6EDF3&border_color=161B22&hide_border=false" alt="Top languages" height="165"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
</picture>

</div>
