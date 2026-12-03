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

**[Explainable Multimodal Driver Distraction Detection](https://github.com/nishi-kasat/driver-distraction-detection)**
MobileViT visual embeddings + MediaPipe geometric features, fused through a ResidualMLP classifier, with SHAP-based explainability. MobileViT-XXS baseline: **84% accuracy**. Fused model: **95.22% validation accuracy, macro F1 0.9534**, evaluated on a driver-disjoint split (no driver appears in both train and validation). SHAP (DeepExplainer) used for global, local, and per-modality attribution.
*Note: training and evaluation are real and verified from saved notebook outputs. The Milestone 7 real-time demo script is a packaging stub — it does not yet call the live inference pipeline — documented plainly in the repo's README rather than hidden.*

**[Document QA Research Assistant](https://github.com/nishi-kasat/document-qa-research-assistant)**
Retrieval-augmented generation over PDFs/text: chunking via LangChain, swappable embedding backends (sentence-transformers, TF-IDF fallback, Gemini, OpenAI), FAISS/Chroma retrieval, and a relevance-threshold check that flags out-of-document questions. Runs fully offline via a deterministic extractive fallback when no API key is set.

**[HandGuardCV](https://github.com/nishi-kasat/handguard-cv)**
Real-time hand-proximity safety monitor built entirely with classical CV — HSV/YCrCb skin-color thresholding, contour-based fingertip estimation, and geometric distance-to-boundary logic driving SAFE/WARNING/DANGER states. No deep learning, no MediaPipe — just OpenCV and NumPy.

**[Automated ML Pipeline (Streamlit)](https://github.com/nishi-kasat/automated-ml-pipeline)**
Upload any CSV and get automatic preprocessing, a fixed model zoo trained per problem type, cross-validation capped to the smallest class size, and a downloadable best model — chosen by F1/R² and backed by confusion-matrix and actual-vs-predicted visualizations.

**[Traffic Sign Recognition Benchmark](https://github.com/nishi-kasat/traffic-sign-recognition)**
Head-to-head comparison on GTSRB: SVM on raw pixels (**78.44%**), SVM on HOG features (**80.54%**), and a CNN (**87.75%**). Includes an honest limitations note on a center-cropped evaluation variant that *hurt* CNN accuracy, likely because the crop wasn't applied during training either.

**[Placement Portal](https://github.com/nishi-kasat/placement-portal)**
Multi-role placement management system: Flask + session auth, a Vue 3 frontend, Celery/Redis background jobs for reminder emails and reports, and raw-SQL schema migrations at startup.

**[Student Distress Detection System](https://github.com/nishi-kasat/student-distress-detection)**
Rule-based behavioral anomaly detection that generates early distress alerts from daily student data, without relying on a trained classifier for the core logic.

---

### Project Directory

**Computer Vision & Deep Learning**
- [driver-distraction-detection](https://github.com/nishi-kasat/driver-distraction-detection) — multimodal explainable driver-distraction detection
- [handguard-cv](https://github.com/nishi-kasat/handguard-cv) — classical-CV hand-proximity safety monitor
- [pneumonia-detection](https://github.com/nishi-kasat/pneumonia-detection) — CNN pneumonia classification from chest X-rays
- [traffic-sign-recognition](https://github.com/nishi-kasat/traffic-sign-recognition) — SVM vs. CNN on GTSRB

**AI, NLP & Machine Learning**
- [document-qa-research-assistant](https://github.com/nishi-kasat/document-qa-research-assistant) — multi-backend RAG pipeline
- [idea-evaluator](https://github.com/nishi-kasat/idea-evaluator) — embedding + regression-based idea scoring
- [automated-ml-pipeline](https://github.com/nishi-kasat/automated-ml-pipeline) — automated model training platform
- [student-distress-detection](https://github.com/nishi-kasat/student-distress-detection) — rule-based behavioral anomaly detection for early distress alerts

**Full-Stack Development**
- [placement-portal](https://github.com/nishi-kasat/placement-portal) — multi-role placement management system
- [vehicle-parking-app](https://github.com/nishi-kasat/vehicle-parking-app) — Flask vehicle parking management app

**Web Development**
- [my-portfolio](https://github.com/nishi-kasat/my-portfolio) — personal portfolio (React + Vite + Tailwind)
- [finlit-workshop-website](https://github.com/nishi-kasat/finlit-workshop-website) — financial-literacy workshop landing page

---

### Research & Technical Interests

Explainable AI · Multimodal learning · Computer vision · Document question-answering · Human-centred AI · Applied machine learning

---

### Technical Stack

**Languages**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="HTML5" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg" alt="CSS3" width="40" height="40" style="margin:4px"/>
</p>

**AI / ML**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/keras/keras-original.svg" alt="Keras" width="40" height="40" style="margin:4px"/>
</p>
scikit-learn · also used

**CV / NLP**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/opencv/opencv-original.svg" alt="OpenCV" width="40" height="40" style="margin:4px"/>
</p>
MediaPipe · LangChain · sentence-transformers

**Frontend**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="React" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vuejs/vuejs-original.svg" alt="Vue" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain.svg" alt="Bootstrap" width="40" height="40" style="margin:4px"/>
</p>

**Backend**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" alt="Flask" width="40" height="40" style="margin:4px"/>
</p>
FastAPI · also used

**Data / DB**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" alt="Pandas" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" alt="NumPy" width="40" height="40" style="margin:4px"/>
<img src="https://www.vectorlogo.zone/logos/sqlite/sqlite-icon.svg" alt="SQLite" width="40" height="40" style="margin:4px"/>
</p>

**Tooling**
<p>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="Docker" width="40" height="40" style="margin:4px"/>
<img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40" style="margin:4px"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="40" height="40" style="margin:4px"/>
</p>
Vercel · also used for deployment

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

<img src="https://streak-stats.demolab.com/?user=nishi-kasat&hide_border=true&background=0D1117&stroke=161B22&ring=C4A7FF&fire=E8A0BF&currStreakLabel=E6EDF3&currStreakNum=E6EDF3&sideNums=E6EDF3&sideLabels=8B949E&dates=8B949E" alt="GitHub streak stats"/>

<img src="https://github-profile-trophy.vercel.app/?username=nishi-kasat&theme=dracula&no-frame=true&margin-w=8&row=2&column=4" alt="GitHub trophies"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=nishi-kasat&bg_color=0D1117&color=C4A7FF&line=E8A0BF&point=E6EDF3&area=true&area_color=161B22&title_color=C4A7FF&text_color=8B949E&hide_border=true" alt="Contribution activity graph" width="100%"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/nishi-kasat/nishi-kasat/output/snake.svg" />
</picture>

</div>
