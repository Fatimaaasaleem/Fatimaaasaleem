
<div align="center">

<br>

<sub>✦ THE PERSONAL DEVELOPER ARCHIVE ✦</sub>

# FATIMA

### COMPUTER SCIENCE · ARTIFICIAL INTELLIGENCE · DEVELOPMENT

*Building with curiosity. Learning with intention. Creating with purpose.*

<br>

![CS](https://img.shields.io/badge/COMPUTER_SCIENCE-171817?style=for-the-badge&labelColor=672F35)
![AI](https://img.shields.io/badge/AI_%26_MACHINE_LEARNING-292A26?style=for-the-badge&labelColor=87947A)
![Developer](https://img.shields.io/badge/DEVELOPER-D17B60?style=for-the-badge&labelColor=171817)

<br>

<sub>INDEPENDENT THINKING · CONTINUOUS LEARNING · THOUGHTFUL BUILDING</sub>

</div>

---

<table>
<tr>
<td bgcolor="#171817">

<sub><font color="#D17B60">01 — THE INTRODUCTION</font></sub>

# A little about me.

<font color="#E8D8C5">

I'm Fatima, a Computer Science undergraduate at the **International Islamic University Islamabad**, interested in the intersection of artificial intelligence, machine learning, data science, and software development.

I enjoy turning ideas into working applications, exploring how systems behave, and understanding the reasoning behind the code — not simply making things work, but making them work well.

My interests range from experimenting with machine learning models to building AI-powered applications and designing interfaces that feel intentional.

I learn best by building things, making mistakes, investigating them, and improving what I've created.

</font>

<font color="#B88A70">Currently pursuing my BS Computer Science degree · Expected graduation: 2027</font>

</td>
</tr>
</table>

## <font color="#D17B60">02 / THE CURRENT CHAPTER</font>

<table>
<tr>
<td bgcolor="#292A26" width="50%">

<font color="#D17B60">ACADEMICS</font>

### Computer Science

<font color="#E8D8C5">International Islamic University Islamabad</font>

<font color="#B88A70">Undergraduate · Expected 2027</font>

</td>
<td bgcolor="#171817" width="50%">

<font color="#87947A">AREAS OF INTEREST</font>

### What keeps me curious

<font color="#E8D8C5">

- Artificial Intelligence
- Machine Learning
- Data Science
- Software Engineering
- UI / UX Design

</font>

</td>
</tr>
<tr>
<td bgcolor="#171817">

<font color="#87947A">CURRENTLY BUILDING</font>

- Air Quality Classification System
- Talking Tomatoes

</td>
<td bgcolor="#292A26">

<font color="#B88A70">CURRENTLY IMPROVING</font>

- Model evaluation
- Application architecture
- Python development
- Problem-solving

</td>
</tr>
</table>

---

## <font color="#D17B60">03 / SELECTED WORK</font>

*Projects, experiments, and ideas brought to life.*

<table>
<tr>
<td bgcolor="#672F35">

<font color="#E8D8C5">PROJECT 01 · MACHINE LEARNING · DATA SCIENCE</font>

# Air Quality Classification System

<font color="#E8D8C5">

An end-to-end machine learning project focused on classifying air quality using pollutant measurements.

The central research question is whether machine learning models can generalize across different cities, time periods, and datasets — rather than simply performing well on familiar observations.

This project involves the complete workflow, from data preparation and leakage prevention to model comparison, evaluation, and deployment.

</font>

</td>
</tr>
<tr>
<td bgcolor="#171817">

<font color="#D17B60">THE RESEARCH & ENGINEERING</font>

<font color="#E8D8C5">

- Worked with the City Hour Air Quality dataset covering 26 Indian cities.
- Processed 578,795 observations across 14 columns.
- Investigated pollutant measurements including PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, and Benzene.
- Removed AQI leakage from the predictive feature set.
- Compared machine learning models using multiple evaluation metrics.
- Performed hyperparameter tuning for the selected Random Forest model.
- Built a reusable prediction pipeline with saved model and imputation artifacts.
- Developed an interactive Streamlit application for manual predictions and CSV uploads.

</font>

<font color="#87947A">SELECTED MODEL · RANDOM FOREST</font>

| Parameter | Configuration |
|:--|:--|
| Estimators | 200 |
| Maximum depth | 10 |
| Minimum samples per leaf | 5 |
| Minimum samples to split | 10 |
| Maximum features | sqrt |
| Class weight | balanced |
| Random state | 42 |

<font color="#D17B60">VALIDATION RESULTS</font>

| Evaluation metric | Result |
|:--|--:|
| Accuracy | **59.54%** |
| Macro F1-score | **55.44%** |

<font color="#B88A70">These are validation metrics, not final test-set results.</font>

<font color="#87947A">TECHNOLOGY</font>

`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Streamlit` `Joblib`

<br>

[VIEW REPOSITORY →](https://github.com/Fatimaaasaleem/air-quality-classification)

</td>
</tr>
</table>

<br>

<table>
<tr>
<td bgcolor="#292A26">

<font color="#D17B60">PROJECT 02 · ARTIFICIAL INTELLIGENCE · PERSONAL SOFTWARE</font>

# Talking Tomatoes

*Good stories start with good recommendations.*

An AI-powered movie and television companion designed to make discovering what to watch a more personal and conversational experience.

Instead of relying on endless browsing, Talking Tomatoes combines conversational AI, media metadata, user preferences, and viewing history to create a personalized discovery experience.

</td>
</tr>
<tr>
<td bgcolor="#171817">

<font color="#D17B60">FEATURES & CAPABILITIES</font>

<font color="#E8D8C5">

- Conversational movie and TV recommendations.
- Media search and discovery through TMDB.
- Personalized recommendations based on user preferences.
- Persistent watchlists and viewing history.
- Personal ratings and recommendation feedback.
- Context-aware conversations.
- TV season and episode information.
- Spoiler-aware television progress tracking.
- Structured tool calling for application operations.
- Friendly error handling for API failures, timeouts, and rate limits.

</font>

<font color="#87947A">ENGINEERING UNDER THE HOOD</font>

<font color="#E8D8C5">

- Gemini integration through an OpenAI-compatible API endpoint.
- Secondary AI provider integration.
- SQLite persistence.
- Modular service and tool-execution architecture.
- TMDB API integration.
- Conversation context-window management.
- Rating updates and clearing operations.
- Viewing-history-aware recommendation logic.
- TV progress tracking based on the last watched episode.

</font>

<font color="#B88A70">Spoiler protection is an important part of the experience: the application uses viewing progress to avoid revealing later episodes.</font>

<font color="#87947A">TECHNOLOGY</font>

`Python` `Streamlit` `SQLite` `Gemini API` `TMDB API` `OpenAI-compatible APIs`

<br>

[VIEW REPOSITORY →](https://github.com/Fatimaaasaleem/Talking-Tomatoes)

</td>
</tr>
</table>

---

## <font color="#D17B60">04 / THE TOOLBOX</font>

*Technologies I've used across my projects and learning.*

<table>
<tr>
<td bgcolor="#171817" width="50%">

<font color="#D17B60">01 — LANGUAGES</font>

![Python](https://img.shields.io/badge/Python-171817?style=flat-square&logo=python&logoColor=D17B60)
![SQL](https://img.shields.io/badge/SQL-171817?style=flat-square&logo=postgresql&logoColor=E8D8C5)

<br>

<font color="#87947A">02 — DATA & MACHINE LEARNING</font>

![Pandas](https://img.shields.io/badge/Pandas-292A26?style=flat-square&logo=pandas&logoColor=B88A70)
![NumPy](https://img.shields.io/badge/NumPy-292A26?style=flat-square&logo=numpy&logoColor=E8D8C5)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-292A26?style=flat-square&logo=scikitlearn&logoColor=D17B60)
![Matplotlib](https://img.shields.io/badge/Matplotlib-292A26?style=flat-square&logo=plotly&logoColor=87947A)

</td>
<td bgcolor="#292A26" width="50%">

<font color="#B88A70">03 — DEVELOPMENT</font>

![Streamlit](https://img.shields.io/badge/Streamlit-171817?style=flat-square&logo=streamlit&logoColor=D17B60)
![SQLite](https://img.shields.io/badge/SQLite-171817?style=flat-square&logo=sqlite&logoColor=E8D8C5)

<br>

<font color="#D17B60">04 — TOOLS & PLATFORMS</font>

![Git](https://img.shields.io/badge/Git-171817?style=flat-square&logo=git&logoColor=D17B60)
![GitHub](https://img.shields.io/badge/GitHub-171817?style=flat-square&logo=github&logoColor=E8D8C5)
![VS Code](https://img.shields.io/badge/VS_Code-171817?style=flat-square&logo=visualstudiocode&logoColor=87947A)
![Joblib](https://img.shields.io/badge/Joblib-171817?style=flat-square&logo=python&logoColor=B88A70)

</td>
</tr>
</table>

---

## <font color="#D17B60">05 / THE INTERESTS</font>

<table>
<tr>
<td bgcolor="#292A26">

<font color="#D17B60">ARTIFICIAL INTELLIGENCE</font>

Exploring intelligent applications, language models, and practical AI integrations.

</td>
<td bgcolor="#171817">

<font color="#87947A">MACHINE LEARNING</font>

Understanding model behavior, experimentation, evaluation, and generalization.

</td>
</tr>
<tr>
<td bgcolor="#171817">

<font color="#B88A70">DATA SCIENCE</font>

Finding patterns, investigating real-world datasets, and turning information into insight.

</td>
<td bgcolor="#292A26">

<font color="#D17B60">SOFTWARE ENGINEERING</font>

Building applications with maintainability, structure, and usability in mind.

</td>
</tr>
</table>

---

## <font color="#D17B60">06 / OUTSIDE THE TERMINAL</font>

<table>
<tr>
<td bgcolor="#171817">

<font color="#E8D8C5">

I appreciate good storytelling, thoughtful design, creative ideas, and the occasional rabbit hole of learning something completely unrelated to my degree.

Movies and television are a big part of what I enjoy — which explains why I ended up building a movie companion.

I also share my space with two cats, Coco and Aimi, who have absolutely no interest in my project deadlines.

</font>

<font color="#B88A70">A life outside the terminal is still part of the process.</font>

</td>
</tr>
</table>

---

## <font color="#D17B60">07 / WHAT'S NEXT</font>

<font color="#E8D8C5">

- Deepen my understanding of machine learning and artificial intelligence.
- Explore model generalization and robust evaluation.
- Build more complete, production-minded applications.
- Improve software architecture and development practices.
- Experiment with new technologies and creative ideas.
- Turn academic knowledge into practical engineering experience.

</font>

---

<div align="center">

<br>

<sub><font color="#B88A70">✦ END OF ENTRY · THE WORK CONTINUES ✦</font></sub>

# Still learning. Still building.

<font color="#D17B60">One project, one problem, one improvement at a time.</font>

<br>

![Profile Views](https://komarev.com/ghpvc/?username=Fatimaaasaleem&color=672F35&style=flat-square&label=VISITORS)

<br>

<sub><font color="#87947A">MADE WITH CURIOSITY, PERSISTENCE & A LITTLE CHAOS.</font></sub>

</div>
