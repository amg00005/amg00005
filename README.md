<p align="center">
  <img src="assets/hero.svg" alt="Amaia Martin Grande operations center in orbital amber" width="100%">
</p>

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
  <a href="https://www.linkedin.com/in/amaia-martin-grande-8aa3a82a2"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="42"></a>
  <a href="#-live-demos"><img src="assets/btn-demos.svg" alt="Live demos" height="42"></a>
  <a href="https://github.com/amg00005?tab=repositories"><img src="assets/btn-repos.svg" alt="All repositories" height="42"></a>
</p>

<p align="center"><img src="assets/pipeline.svg" alt="Animated ML pipeline" width="100%"></p>

<p align="center"><img src="assets/sec-proyectos.svg" alt="Operations map: project modules" width="100%"></p>

Tap a module to open its repository. Modules marked **▶ DEMO** also have a live demo in the browser, linked below.

<table>
<tr><td width="50%"><a href="https://github.com/amg00005/hotel-cancellation-xgboost"><img src="assets/card-hotel.svg" alt="hotel-cancellation-xgboost" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/financial-sentiment-nlp"><img src="assets/card-sentiment.svg" alt="financial-sentiment-nlp" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/redes_neuronales"><img src="assets/card-redes.svg" alt="redes_neuronales" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/course-platform-flask-fastapi"><img src="assets/card-cursos.svg" alt="course-platform-flask-fastapi" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/watch-store-flask-mongodb"><img src="assets/card-relojes.svg" alt="watch-store-flask-mongodb" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/ecommerce-devops-monitoring"><img src="assets/card-devops.svg" alt="ecommerce-devops-monitoring" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/nyc-taxi-spark-kafka"><img src="assets/card-taxis.svg" alt="nyc-taxi-spark-kafka" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/oceanic-airlines-shiny"><img src="assets/card-shiny.svg" alt="oceanic-airlines-shiny" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/UAX-efecto-invernadero"><img src="assets/card-robot.svg" alt="UAX-efecto-invernadero" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/artificial_vision"><img src="assets/card-vision.svg" alt="artificial_vision" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/lsb-steganography"><img src="assets/card-lsb.svg" alt="lsb-steganography" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/bsgs-vs-pollard-rho"><img src="assets/card-bsgs.svg" alt="bsgs-vs-pollard-rho" width="100%"></a></td></tr>
<tr><td width="50%"><a href="https://github.com/amg00005/bloch-sphere-qiskit"><img src="assets/card-bloch.svg" alt="bloch-sphere-qiskit" width="100%"></a></td><td width="50%"><a href="https://github.com/amg00005/uax"><img src="assets/card-uax.svg" alt="uax" width="100%"></a></td></tr>
</table>

<p align="center"><img src="assets/areas.svg" alt="Projects by area chart" width="100%"></p>

<p align="center"><img src="assets/sec-bases.svg" alt="Databases: MySQL and MongoDB" width="100%"></p>

I have built with both worlds: **MySQL/SQL** for structured, relational data in the [course platform](https://github.com/amg00005/course-platform-flask-fastapi), and **MongoDB** for flexible documents in the [watch store](https://github.com/amg00005/watch-store-flask-mongodb).

<p align="center"><img src="assets/bases-de-datos.svg" alt="MySQL relational schema and MongoDB document side by side" width="100%"></p>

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

<p align="center"><img src="assets/sec-demos.svg" alt="Live demos" width="100%"></p>

## ▶ Live demos

- [EFIWII course platform](https://amg00005.github.io/course-platform-flask-fastapi/)
- [Lunaria watch store](https://amg00005.github.io/watch-store-flask-mongodb/)
- [E-commerce DevOps monitoring](https://amg00005.github.io/ecommerce-devops-monitoring/)
- [LSB steganography](https://amg00005.github.io/lsb-steganography/)
- [BSGS vs Pollard Rho](https://amg00005.github.io/bsgs-vs-pollard-rho/)
- [Bloch sphere with Qiskit](https://amg00005.github.io/bloch-sphere-qiskit/)

<p align="center"><img src="assets/sec-stack.svg" alt="Tech stack and currently" width="100%"></p>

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
