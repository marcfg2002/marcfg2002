<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:112a46,100:36BCF7&text=Marc%20Fern%C3%A1ndez&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Junior%20Software%20Developer%20%C2%B7%20AI%20and%20Big%20Data&descSize=22&descAlignY=60&animation=fadeIn" alt="Marc Fernández · Junior Software Developer · AI and Big Data" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=700&size=22&duration=3000&pause=1000&color=36BCF7&center=true&vCenter=true&width=700&lines=Hi+%F0%9F%91%8B+I+build+things+end+to+end;Machine+Learning+%26+Data+with+Python;Android+apps+and+Spring+Boot+APIs;Master%27s+in+AI+%26+Big+Data+%40+Stucom" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://marcfg2002.github.io"><img src="https://img.shields.io/badge/Portfolio-marcfg2002.github.io-3D3DF5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/marcfdz/"><img src="https://img.shields.io/badge/LinkedIn-marcfdz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:marcfg2002@gmail.com"><img src="https://img.shields.io/badge/Email-marcfg2002%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Barcelona%2C%20Spain-36BCF7?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Open%20to-Opportunities-2EA44F?style=for-the-badge" alt="Open to opportunities" />
</p>

---

## 👨‍💻 About Me

I'm a **Junior Software Developer** from **Terrassa, Barcelona**. I graduated in **Multiplatform Application Development (DAM)** and I'm now studying the **Master's in Artificial Intelligence & Big Data** at **Stucom Pelai**.

I like building things end to end: from **Android apps and Spring Boot APIs** to **machine learning models and data pipelines**.

- ✅ **Recently finished:** a data-center site viability platform and a delivery-route optimiser, both in Python
- 🌱 **Learning:** machine learning and data engineering
- 🎮 **In my free time:** small narrative and puzzle games for the web
- 🌍 **Languages:** Spanish · Catalan · English

---

## 🤖 AI & Data Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/ArnauGausachsGancedo/CPD-Site-Optimizer"><img src="img/cpd.webp" alt="CPD Site Optimizer: map with the viability of each municipality" width="100%" /></a>

### 🏢 CPD Site Optimizer
**Master's project · team of 3**

Big Data platform that evaluates **where in Spain it makes sense to build a data center**, crossing energy, climate, water, demographic, economic and infrastructure data for every municipality.

- Ingestion from public sources (INE, SEPE, REE, AEMET, OpenStreetMap, PeeringDB…)
- **Bronze → Silver → Gold** data lake with Parquet and **DuckDB**
- Viability classifier comparing logistic regression, Random Forest and gradient boosting, plus a **municipality ranking**
- Exploratory dashboard and scenario simulator in **Streamlit**

👤 **My part:** data ingestion from public sources into the Bronze layer (INE, SEPE, REE, AEMET/Open-Meteo, OSM, PeeringDB, seismicity…), data cleaning for the model and the train/validation/test split, and the technical documentation.

`Python` · `pandas` · `DuckDB` · `scikit-learn` · `Streamlit` · `Plotly`

[**View repository →**](https://github.com/ArnauGausachsGancedo/CPD-Site-Optimizer)

</td>
<td width="50%" valign="top">

<a href="https://ia-delivery-routes.onrender.com"><img src="img/delivery.webp" alt="IA Delivery Routes: truck routes on a map of Spain and Portugal" width="100%" /></a>

### 🚚 IA Delivery Routes
**Master's project · team of 3**

Delivery-planning platform for perishable goods. It calculates **optimal routes** from Mataró to customers in Spain, Portugal and Andorra and the **minimum truck fleet** needed so no order expires.

- Capacitated VRP with time windows (CVRPTW)
- Real road distances with **OSRM**
- Bronze → Gold data layers from a MySQL database
- Interactive simulator in **Streamlit** + tests

👤 **My part:** loading the MySQL database, the road-distance matrix with OSRM, and the Streamlit simulator connected to the route optimiser.

`Python` · `pandas` · `Streamlit` · `OSRM` · `MySQL` · `pytest`

[**▶️ Try it**](https://ia-delivery-routes.onrender.com) · [**View repository →**](https://github.com/marcfg2002/IA-Delivery-Routes)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/marcfg2002/Amazon-Sentiment-Analysis"><img src="img/sentiment.webp" alt="Amazon Sentiment Analysis: dashboard with the sentiment of six reviews" width="100%" /></a>

### 🛒 Amazon Sentiment Analysis
**Master's NLP project · team**

Classifies Spanish Amazon reviews as **negative, neutral or positive** with **transfer learning**, and justifies the model choice with a fair comparison.

- Pretrained Spanish Transformers (**BETO**, **DistilBERT-es**, multilingual **MiniLM**) with a hand-built **PyTorch** classification head
- Compared against a **TF-IDF + logistic regression** baseline on 13,500 balanced reviews
- Winner chosen by validation **macro F1**, confirmed on test, then **partially fine-tuned**
- **Streamlit** dashboard: read reviews from a URL or paste them, and get the sentiment split, average polarity and a card per review

👤 **My part:** adapting the teacher's base (YouTube comments) to Amazon reviews, and the model comparison: I tested the TF-IDF baseline and the three Transformers under the same conditions and chose the best one by validation macro F1.

`Python` · `PyTorch` · `Hugging Face Transformers` · `scikit-learn` · `pandas` · `Streamlit`

[**View repository →**](https://github.com/marcfg2002/Amazon-Sentiment-Analysis)

</td>
<td width="50%" valign="top">

<a href="https://mflix-movie-rating-estimator.onrender.com"><img src="img/imdb.webp" alt="IMDb Score Predictor: estimated rating and model comparison" width="100%" /></a>

### 🎬 IMDb Score Predictor
**Machine learning**

Predicts a movie's **IMDb rating** from its metadata (year, runtime, votes, awards, genre) and compares several approaches side by side.

- Decision Tree, **Random Forest** and **MLP** neural network
- Rule-based **expert system** for comparison
- Evaluation with MAE, R² and OOB score
- **Streamlit** app, online on Render

👤 **My part:** starting from the teacher's base, a handwritten-digit detector, I turned it into a film-rating predictor with a new dataset, training and app. I added the neural network, the expert system, the test on films with few votes and the automated tests.

`Python` · `scikit-learn` · `pandas` · `Streamlit`

[**▶️ Try it**](https://mflix-movie-rating-estimator.onrender.com) · [**View repository →**](https://github.com/marcfg2002/IMDB-SCORE-PREDICTOR)

</td>
</tr>
</table>

---

## 📱 Software Development Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/marcfg2002/hospital-nurse-app"><img src="img/hospital.webp" alt="Hospital Nurse App: schedule, patient record and visit history" width="100%" /></a>

### 🏥 HOSPITAL NURSE APP
**Full-stack · team**

Android app and REST API for a hospital's nurses: a schedule without overlapping appointments, patient records with allergies, and a visit history with vital signs. Encrypted passwords, sessions, and tests on every push.

👤 **My part:** the nurse REST API (create, read, update, delete and login), the GitHub Actions CI, and the login, registration, search and nurse-list screens in the app. In 2026 I redesigned the app and added the schedule, patients, visit history and secure sessions.

`Kotlin` · `Jetpack Compose` · `Retrofit` · `Spring Boot` · `Hibernate` · `MySQL` · `GitHub Actions CI`

[Frontend](https://github.com/marcfg2002/hospital-nurse-app) · [Backend](https://github.com/marcfg2002/hospital-nurse-api)

</td>
<td width="50%" valign="top">

<a href="https://drive.google.com/file/d/1gZ5GRoKJUIE9CKTvATkmYlKITGP0Quy_/view"><img src="img/room404.webp" alt="Room 404: menu, fake operating system and system update" width="100%" /></a>

### 🕹️ ROOM 404
**Final DAM project · team**

Full-stack mobile experience that turns your phone into a fictional operating system, mixing storytelling, puzzles and hardware mechanics (accelerometer, charging state).

👤 **My part:** the fake OS and system-update screens (accelerometer and charger mechanics), login and registration, and moving the app's logic into ViewModels. In the API: Google login, JWT sessions, BCrypt password hashing and the ranking.

`Kotlin` · `Jetpack Compose` · `Spring Boot` · `JWT`

[Frontend](https://github.com/EricRodriguezRojo/Cocky_Camel_Room404_FE) · [Backend](https://github.com/EricRodriguezRojo/Cocky_Camel_Room404_BE) · [🎥 Video: demo and walkthrough (EN)](https://drive.google.com/file/d/1gZ5GRoKJUIE9CKTvATkmYlKITGP0Quy_/view)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/marcfg2002/roapOK"><img src="img/roap.webp" alt="ROAP ERP: inventory" width="100%" /></a>

### 👕 ROAP ERP
**Web ERP · team**

ERP for a clothing company: users and modules, customer orders with shipments and returns, supplier orders and inventory, with role-based access per department.

👤 **My part:** the supplier-orders module (orders, garments and categories). In 2026 I upgraded it to Spring Boot 3.5, fixed its security, redesigned every page and added the inventory, password recovery and automated tests.

`Java` · `Spring Boot` · `Spring Security` · `Thymeleaf` · `MySQL`

[View repository](https://github.com/marcfg2002/roapOK)

</td>
<td width="50%" valign="top">

<a href="https://github.com/marcfg2002/AppBergans"><img src="img/bergants.webp" alt="Bergants: performances, attendance and car-sharing" width="100%" /></a>

### 📱 BERGANTS
**Android app · team**

App to run a **colla castellera**: rehearsals and performances with attendance, members, coach seats and car-sharing, news and notifications, with admin and member roles. Modernized in 2026 to SDK 36, with every screen redesigned.

`Kotlin` · `Android` · `Firebase Auth` · `Firestore` · `Navigation`

[View repository](https://github.com/marcfg2002/AppBergans)

</td>
</tr>
</table>

---

## 🎮 Games

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/marcfg2002/DragonGoldRun"><img src="img/dragon.webp" alt="Dragon Gold Run" width="100%" /></a>

### 🐉 DRAGON GOLD RUN
**2D online game**

Unity platformer with accounts, cloud saves, global ranking, level progression and a 1v1 LAN multiplayer race.

`Unity` · `C#` · `Unity Transport` · `PHP` · `MySQL`

[View repository](https://github.com/marcfg2002/DragonGoldRun) · [🎥 Code walkthrough, part 1](https://youtu.be/zuDxb9kq8nA) · [part 2](https://youtu.be/knrEjpr2XFY)

</td>
<td width="50%" valign="top">

<a href="https://marcfg2002.github.io/alba-no-contesta/"><img src="img/alba.webp" alt="Alba no contesta: main menu" width="100%" /></a>

### 🔎 ALBA NO CONTESTA
**Web game · solo**

Investigation game: dig through a missing student's laptop, question eight suspects and connect the clues to solve the case.

`JavaScript` · `HTML` · `CSS`

[**▶️ Play**](https://marcfg2002.github.io/alba-no-contesta/) · [Code](https://github.com/marcfg2002/alba-no-contesta)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://marcfg2002.github.io/mansion-medianoche/"><img src="img/mansion.webp" alt="Mansión Medianoche: case and puzzles" width="100%" /></a>

### 🕯️ MANSIÓN MEDIANOCHE
**Web game · solo**

Logic-deduction detective puzzles with chapters, a daily case and achievements. Installs on the phone like an app.

`JavaScript` · `PWA`

[**▶️ Play**](https://marcfg2002.github.io/mansion-medianoche/) · [Code](https://github.com/marcfg2002/mansion-medianoche)

</td>
<td width="50%" valign="top">

<a href="https://marcfg2002.github.io/guerra-de-fogones/"><img src="img/fogones.webp" alt="Guerra de Fogones: restaurant" width="100%" /></a>

### 🍳 GUERRA DE FOGONES
**Web game · solo**

3D restaurant idle game where you grow your kitchen and beat rival restaurants on price.

`JavaScript` · `Three.js` · `PWA`

[**▶️ Play**](https://marcfg2002.github.io/guerra-de-fogones/) · [Code](https://github.com/marcfg2002/guerra-de-fogones)

</td>
</tr>
</table>

---

## 💻 Tech Stack

**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=python,java,kotlin,cs,js,php,html,css" alt="Languages" />
</p>

**AI, Data & Databases**
<p>
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn,mysql,postgres,mongodb,firebase" alt="Data" />
  <br/>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly" />
</p>

**Apps, Backend & Games**
<p>
  <img src="https://skillicons.dev/icons?i=androidstudio,flutter,spring,unity,threejs" alt="Frameworks" />
</p>

**DevOps & Tools**
<p>
  <img src="https://skillicons.dev/icons?i=git,github,docker,postman,figma" alt="Tools" />
</p>

---

## 🎓 Education & Experience

| Program | Where & when |
|---|---|
| 🤖 **Master's in Artificial Intelligence & Big Data** (official VET specialisation course, 600 h) | Stucom Pelai, Barcelona · Sept 2026 – 2027 · *in progress* |
| 🎓 **Higher Technician in Multiplatform App Development (DAM)** | Stucom Pelai, Barcelona · Graduated 2026 |
| 🇩🇪 **Programming Internship — HTH Sinus Electronic** | Filsum, Germany · 2023 |

<details open>
<summary><b>🤖 What I'm studying in the AI & Big Data Master's</b></summary>
<br/>

| Module | Applied in |
|---|---|
| AI Models · Machine Learning Systems · AI Programming | [IMDb Score Predictor](https://github.com/marcfg2002/IMDB-SCORE-PREDICTOR), [CPD Site Optimizer](https://github.com/ArnauGausachsGancedo/CPD-Site-Optimizer), [Amazon Sentiment Analysis](https://github.com/marcfg2002/Amazon-Sentiment-Analysis) |
| Big Data Systems · Applied Big Data | [CPD Site Optimizer](https://github.com/ArnauGausachsGancedo/CPD-Site-Optimizer), [IA Delivery Routes](https://github.com/marcfg2002/IA-Delivery-Routes) |
| AI & Big Data Project | Four real-world cases: data-center energy viability, AI medical diagnosis, financial prediction & classification, and AI delivery-route optimisation |

</details>

<details>
<summary><b>📚 What I learned in DAM (click to expand)</b></summary>
<br/>

- **Software development:** OOP, modular programming, software architecture, file handling and persistence (Java, Kotlin, C#, Python, PHP)
- **Databases:** SQL, MySQL, PostgreSQL, MongoDB, object-relational databases, Hibernate, database design
- **Mobile & UI:** Android, Flutter & Dart, multimedia apps, usability & accessibility, UI/UX with Figma, design thinking
- **Systems & backend:** Spring Boot, REST APIs, web services, multithreading, sockets, ERP/CRM with Odoo
- **Game development:** Unity, 2D games, multiplayer networking, game architecture
- **Professional:** Git, teamwork, testing with Postman, entrepreneurship

</details>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/marcfg2002/marcfg2002/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/marcfg2002/marcfg2002/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/marcfg2002/marcfg2002/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=marcfg2002&label=Profile%20Views&color=36BCF7&style=flat-square" alt="Profile views" />
</p>

<p align="center"><i>Thanks for visiting my profile 👋</i></p>
