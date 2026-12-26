**Data Science & Machine Learning Engineer | AI & Backend Development**

I am a Data Science and Artificial Intelligence student, specialized in building end-to-end Machine Learning solutions and data-driven systems. My work focuses on transforming raw data into impactful, production-ready models that solve real business problems.

I have developed complete ML pipelines—from data cleaning and feature engineering to model optimization and deployment—working with technologies such as Python, XGBoost, Docker, and modern backend frameworks like FastAPI and Flask.

I thrive at the intersection of Machine Learning, software engineering, and business strategy. I don’t just train models—I design scalable solutions, evaluate their real-world impact, and integrate them into functional applications.

**My Approach: “From Model to Impact”**

I believe that a good model is not enough. The real value lies in making it usable, interpretable, and economically meaningful.

My workflow is based on:
- Deep data understanding (EDA, null handling, outliers)
- Robust feature engineering
- Careful model selection and optimization (GridSearchCV, cross-validation)
- Business-oriented evaluation (F1-score, ROI, decision thresholds)
- Deployment-ready solutions (Docker, APIs, automated inference)

I focus on building solutions that are not only accurate, but also efficient, scalable, and aligned with business objectives.

<p align="center">
  <img src="assets/centro-operaciones.svg" alt="Amaia operations center: ML, backend, data, vision, crypto, DevOps, NLP and streaming nodes in orbit" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amaia-martin-grande-8aa3a82a2"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="42"></a>
  <a href="#live-demos"><img src="assets/btn-demos.svg" alt="Live demos" height="42"></a>
  <a href="https://github.com/amg00005?tab=repositories"><img src="assets/btn-repos.svg" alt="All repositories" height="42"></a>
</p>

<p align="center">
  <img src="assets/pipeline.svg" alt="Animated ML pipeline: EDA, features, model, threshold, Docker, API" width="100%">
</p>

## 🛰️ Operations map

Open a module to explore the projects behind it. Every project links to its repository, and six of them have a live demo you can open in the browser.

<details>
<summary><b>🤖 Machine Learning & NLP</b> — models, thresholds and business impact</summary>

| Project | What it does |
|---|---|
| [Hotel cancellation prediction](https://github.com/amg00005/hotel-cancellation-xgboost) | XGBoost + Docker pipeline that predicts cancellations 30 days before arrival and proposes a retention gift per client |
| [Financial sentiment NLP](https://github.com/amg00005/financial-sentiment-nlp) | Sentiment and emotion in financial text, Spanish and English, against market fear |
| [Neural networks](https://github.com/amg00005/redes_neuronales) | From perceptron to MLP: EDA, baselines, LSTM/GRU and ensembles |

</details>

<details>
<summary><b>⚙️ Backend & databases</b> — APIs, MySQL and MongoDB</summary>

| Project | What it does |
|---|---|
| [EFIWII course platform](https://github.com/amg00005/course-platform-flask-fastapi) | Flask + FastAPI + **MySQL**: students, teachers and admins · [▶ demo](https://amg00005.github.io/course-platform-flask-fastapi/) |
| [Lunaria watch store](https://github.com/amg00005/watch-store-flask-mongodb) | Flask + **MongoDB**: catalogue, filters, cart, users, admin panel and stats · [▶ demo](https://amg00005.github.io/watch-store-flask-mongodb/) |
| [E-commerce DevOps monitoring](https://github.com/amg00005/ecommerce-devops-monitoring) | Monitoring with Elasticsearch/InfluxDB and a simulated AWS deployment · [▶ demo](https://amg00005.github.io/ecommerce-devops-monitoring/) |

</details>

<details>
<summary><b>📡 Data engineering & visualization</b> — streaming, lakehouse and Shiny</summary>

| Project | What it does |
|---|---|
| [NYC Taxi with Spark & Kafka](https://github.com/amg00005/nyc-taxi-spark-kafka) | Batch + real-time streaming of New York yellow taxi trips on a lakehouse architecture |
| [Oceanic Airlines Shiny](https://github.com/amg00005/oceanic-airlines-shiny) | R Shiny app exploring route occupancy and profitability for a fictional airline |

</details>

<details>
<summary><b>👁️ Computer vision & robotics</b></summary>

| Project | What it does |
|---|---|
| [PiCar-X environmental robot](https://github.com/amg00005/UAX-efecto-invernadero) | Robot software for environmental waste inspection |
| [Artificial vision](https://github.com/amg00005/artificial_vision) | Fruit image classification with computer vision |

</details>

<details>
<summary><b>🔐 Cryptography & quantum computing</b></summary>

| Project | What it does |
|---|---|
| [LSB steganography](https://github.com/amg00005/lsb-steganography) | Hide text inside an image changing only the last bit of each colour · [▶ demo](https://amg00005.github.io/lsb-steganography/) |
| [BSGS vs Pollard Rho](https://github.com/amg00005/bsgs-vs-pollard-rho) | Two ways to solve the discrete logarithm: one spends memory, the other doesn't · [▶ demo](https://amg00005.github.io/bsgs-vs-pollard-rho/) |
| [Bloch sphere with Qiskit](https://github.com/amg00005/bloch-sphere-qiskit) | Build any qubit state, apply H/X/Y/Z gates and watch it move · [▶ demo](https://amg00005.github.io/bloch-sphere-qiskit/) |

</details>

<details>
<summary><b>🗄️ Course archive</b></summary>

| Project | What it does |
|---|---|
| [UAX coursework](https://github.com/amg00005/uax) | Horse vs Human CNN, fraud clustering, clustered images and the AURIGA AI ethics project |

</details>

<p align="center">
  <img src="assets/areas.svg" alt="Projects by area chart" width="100%">
</p>

## 🗃️ Databases: relational and non-relational

I have built with both worlds: **MySQL/SQL** for structured, relational data in the course platform, and **MongoDB** for flexible documents in the watch store.

<p align="center">
  <img src="assets/bases-de-datos.svg" alt="MySQL relational schema and MongoDB document side by side" width="100%">
</p>

<details>
<summary><b>See the two query styles</b></summary>

Relational — MySQL, from the course platform:

```sql
SELECT c.title, COUNT(e.student_id) AS enrolled
FROM courses c
LEFT JOIN enrollments e ON e.course_id = c.id
GROUP BY c.title
ORDER BY enrolled DESC;
```

Non-relational — MongoDB, from the watch store:

```javascript
db.watches.aggregate([
  { $match: { stock: { $gt: 0 } } },
  { $group: { _id: "$brand", watches: { $sum: 1 } } },
  { $sort: { watches: -1 } }
])
```

</details>

## ▶ Live demos

Open them straight in your browser, no installation:

- [EFIWII course platform](https://amg00005.github.io/course-platform-flask-fastapi/)
- [Lunaria watch store](https://amg00005.github.io/watch-store-flask-mongodb/)
- [E-commerce DevOps monitoring](https://amg00005.github.io/ecommerce-devops-monitoring/)
- [LSB steganography](https://amg00005.github.io/lsb-steganography/)
- [BSGS vs Pollard Rho](https://amg00005.github.io/bsgs-vs-pollard-rho/)
- [Bloch sphere with Qiskit](https://amg00005.github.io/bloch-sphere-qiskit/)

**Tech Stack & Skills**

**Data & AI**: Machine Learning (XGBoost, Random Forest, SVM, Naive Bayes), data preprocessing & feature engineering, model optimization (GridSearchCV, SMOTE, threshold tuning), evaluation metrics (F1-score, ROC, Precision-Recall, ROI analysis)

**Backend & Engineering**: Python, FastAPI & Flask, REST API development, modular architecture design

**Data & Tools**: Pandas, NumPy, Scikit-learn, MySQL, MongoDB, Docker (training & inference pipelines), Spark, Kafka

**Visualization**: Data visualization & BI concepts, Shiny (R)

**Currently**
- 🎓 Completing my degree in Data Science & AI
- 🤖 Improving ML models and exploring advanced optimization techniques
- 🌐 Building APIs and scalable backend systems
- 📊 Learning Data Visualization & Business Intelligence with Shiny

✨ I am passionate about turning data into intelligent systems that create real value.
