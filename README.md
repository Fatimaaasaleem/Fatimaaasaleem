
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:171817,50:672F35,100:171817&height=210&section=header&text=Fatima&fontSize=64&fontColor=E8D8C5&fontAlignY=38&desc=CS%20Student%20%7C%20AI%2FML%20Enthusiast%20%7C%20Developer&descSize=16&descAlignY=58&descColor=D17B60" width="100%"/>

### ✳ building things, figuring things out, and making the internet a little more interesting.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Fatimaaasaleem-672F35?style=for-the-badge&logo=github&logoColor=E8D8C5)](https://github.com/Fatimaaasaleem)
[![Python](https://img.shields.io/badge/Python-171817?style=for-the-badge&logo=python&logoColor=D8C5AA)](https://python.org)
[![Machine Learning](https://img.shields.io/badge/Machine_Learning-292A26?style=for-the-badge&logo=scikitlearn&logoColor=D17B60)](https://scikit-learn.org/)

</div>

---

<div align="center">

### 01 — THE PERSON BEHIND THE SCREEN

*Curious mind. Constant learner. Perpetual builder.*

</div>

I'm Fatima, a Computer Science undergraduate at the **International Islamic University Islamabad (IIUI)**.

I'm interested in the intersection of artificial intelligence, machine learning, data science, and software engineering. I enjoy taking ideas from experimentation to implementation — understanding the underlying concepts, solving technical problems, and turning them into applications people can actually use.

I don't particularly enjoy stopping at the bare minimum. I like understanding why something works, exploring how it could work better, and paying attention to the details that make a project feel complete.

```python
class Fatima:
    role = "Computer Science Undergraduate"
    university = "IIUI"

    interests = [
        "Artificial Intelligence",
        "Machine Learning",
        "Data Science",
        "Software Engineering",
        "Application Development"
    ]

    primary_language = "Python"

    philosophy = "Understand deeply. Build thoughtfully."
```

### A few things about me

| | |
|---|---|
| 🎓 | BS Computer Science undergraduate |
| 🧠 | Interested in AI, ML and intelligent systems |
| 💻 | Primarily work with Python |
| 🔬 | Interested in applied machine learning research |
| 🎨 | Appreciate thoughtful UI/UX and visual design |
| 🐈 | Proud human to Coco and Aimi |

---

<div align="center">

### 02 — THE ACADEMIC SIDE

*Learning the science behind the software.*

</div>

**Bachelor of Science in Computer Science**

International Islamic University Islamabad

My academic interests include:

- Artificial Intelligence and Intelligent Systems
- Machine Learning and Predictive Modelling
- Data Science and Statistical Analysis
- Algorithms and Computational Thinking
- Software Development and Architecture
- Database Systems and Application Design

One area I find particularly interesting is applied machine learning: not just training models, but understanding their limitations, evaluating their reliability, and investigating how well they perform on unfamiliar data.

I enjoy combining academic concepts with practical implementation.

---

<div align="center">

### 03 — THINGS I'VE BUILT

*Ideas, experiments, challenges and a lot of debugging.*

</div>

## ✳ 01. Machine Learning-Based Air Quality Classification

<sub>APPLIED MACHINE LEARNING · DATA SCIENCE · RESEARCH</sub>

An end-to-end machine learning project developed as part of my BSCS internship.

The project's central research question:

**How well do machine learning models generalize across different cities, time periods, and datasets when classifying air quality?**

Rather than treating accuracy as the only indicator of success, the project explores model development, evaluation methodology, data quality, and generalization.

### Project overview

- Worked with the City Hour Air Quality Dataset, originally containing approximately 707K observations.
- Developed a processed dataset containing 578,795 observations.
- Explored environmental pollutant measurements and their relationship with air quality categories.
- Performed data cleaning, preprocessing, missing-value handling, and feature preparation.
- Investigated and addressed target leakage during dataset preparation.
- Compared multiple machine learning algorithms.
- Performed hyperparameter tuning and model selection.
- Evaluated models using accuracy, precision, recall, and F1-score.
- Developed a tuned Random Forest classification model.
- Saved trained model artifacts for application-level inference.
- Built an interactive Streamlit application for manual predictions and batch CSV analysis.

### Final model configuration

| Parameter | Value |
|:--|:--|
| Algorithm | Random Forest |
| Estimators | 200 |
| Maximum depth | 10 |
| Minimum samples leaf | 5 |
| Minimum samples split | 10 |
| Feature selection | sqrt |
| Class weighting | Balanced |
| Random state | 42 |

### Validation performance

<div align="center">

| Metric | Result |
|:--|--:|
| **Accuracy** | **59.54%** |
| **Macro F1-score** | **55.44%** |

</div>

<sub>These figures represent validation performance, not held-out test performance.</sub>

### Technology stack

![Python](https://img.shields.io/badge/Python-171817?style=flat-square&logo=python&logoColor=D8C5AA)
![Pandas](https://img.shields.io/badge/Pandas-292A26?style=flat-square&logo=pandas&logoColor=D8C5AA)
![NumPy](https://img.shields.io/badge/NumPy-292A26?style=flat-square&logo=numpy&logoColor=D8C5AA)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-672F35?style=flat-square&logo=scikitlearn&logoColor=E8D8C5)
![Matplotlib](https://img.shields.io/badge/Matplotlib-292A26?style=flat-square&logo=python&logoColor=D8C5AA)
![Streamlit](https://img.shields.io/badge/Streamlit-292A26?style=flat-square&logo=streamlit&logoColor=D17B60)
![Joblib](https://img.shields.io/badge/Joblib-292A26?style=flat-square&logo=python&logoColor=D8C5AA)

**What this project has taught me:**

Machine learning is not simply about achieving a high score. Dataset quality, leakage prevention, class imbalance, evaluation methodology, and generalization are equally important.

I want to understand not only whether a model performs well, but where, why, and under what conditions it can be trusted.

[↗ Explore the Air Quality Classification Repository](https://github.com/Fatimaaasaleem/air-quality-classification)

---

## ✳ 02. Talking Tomatoes

<sub>CONVERSATIONAL AI · RECOMMENDATION SYSTEMS · APPLICATION DEVELOPMENT</sub>

A personal AI-powered movie and television companion built around a simple idea:

*Entertainment discovery should feel like having a conversation with someone who understands your taste.*

Talking Tomatoes goes beyond a basic movie recommendation interface. It combines conversational AI, personalized discovery, viewing history, user preferences, and structured entertainment data into one application.

### Core features and engineering

**Conversational AI**
- Integrated Gemini through an OpenAI-compatible API.
- Implemented tool calling so the AI can interact with application functionality.
- Developed conversational context management.
- Added friendly handling for timeouts, connection failures, authentication errors, and rate limits.
- Integrated a secondary AI provider.

**Movie and television discovery**
- Integrated TMDB for movie and television metadata.
- Implemented search, discovery, details, and similar-title functionality.
- Developed personalized recommendations.
- Incorporated user preferences and viewing history into discovery.

**Personal library and ratings**
- Implemented persistent viewing-history tracking.
- Developed watchlist and personal library functionality.
- Added rating updates and rating clearing.
- Implemented recommendation feedback.
- Ensured previously watched titles remain excluded from recommendations where appropriate.

**Spoiler-aware television companion**
- Developed season and episode information tools.
- Implemented viewing-progress-aware conversations.
- Added safeguards against discussing episodes beyond the user's recorded progress.
- Designed the system to respect the viewer's position in a series.

**Application engineering**
- Used SQLite for persistent storage.
- Structured the application around service and database layers.
- Implemented tool execution and iteration limits.
- Designed the interface around a personalized entertainment experience.

### Technology stack

![Python](https://img.shields.io/badge/Python-171817?style=flat-square&logo=python&logoColor=D8C5AA)
![Streamlit](https://img.shields.io/badge/Streamlit-292A26?style=flat-square&logo=streamlit&logoColor=D17B60)
![SQLite](https://img.shields.io/badge/SQLite-292A26?style=flat-square&logo=sqlite&logoColor=D8C5AA)
![Gemini](https://img.shields.io/badge/Gemini-672F35?style=flat-square&logo=googlegemini&logoColor=E8D8C5)
![TMDB](https://img.shields.io/badge/TMDB-292A26?style=flat-square&logo=themoviedatabase&logoColor=87947A)

**What makes this project interesting to me:**

It brings together several areas of software engineering: AI integration, database design, external APIs, recommendation logic, conversational context, error handling, and user experience.

It has also taught me that building a good AI application means engineering everything around the model — not just connecting an API and displaying its response.

[↗ Explore Talking Tomatoes](https://github.com/Fatimaaasaleem/Talking-Tomatoes)

---

<div align="center">

### 04 — MY TECHNICAL TOOLBOX

*The tools I use to turn ideas into working software.*

</div>

### Programming languages

![Python](https://img.shields.io/badge/Python-171817?style=flat-square&logo=python&logoColor=D8C5AA)
![SQL](https://img.shields.io/badge/SQL-171817?style=flat-square&logo=postgresql&logoColor=D8C5AA)

### Machine learning & data science

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-672F35?style=flat-square&logo=scikitlearn&logoColor=E8D8C5)
![Pandas](https://img.shields.io/badge/Pandas-292A26?style=flat-square&logo=pandas&logoColor=D8C5AA)
![NumPy](https://img.shields.io/badge/NumPy-292A26?style=flat-square&logo=numpy&logoColor=D8C5AA)
![Matplotlib](https://img.shields.io/badge/Matplotlib-292A26?style=flat-square&logo=python&logoColor=D8D8C5)

- Data cleaning and preprocessing
- Exploratory data analysis
- Supervised machine learning
- Classification algorithms
- Feature engineering
- Hyperparameter tuning
- Model evaluation and validation

### Application development

![Streamlit](https://img.shields.io/badge/Streamlit-292A26?style=flat-square&logo=streamlit&logoColor=D17B60)
![SQLite](https://img.shields.io/badge/SQLite-292A26?style=flat-square&logo=sqlite&logoColor=D8C5AA)
![Git](https://img.shields.io/badge/Git-292A26?style=flat-square&logo=git&logoColor=D17B60)
![GitHub](https://img.shields.io/badge/GitHub-292A26?style=flat-square&logo=github&logoColor=D8C5AA)

- Streamlit application development
- Relational database fundamentals
- REST API integration
- Application architecture
- Version control
- UI development and styling

### Artificial intelligence

- LLM integration and API-based development
- Conversational application design
- Tool calling and function execution
- Context management
- Recommendation systems
- Spoiler-aware conversational logic

---

<div align="center">

### 05 — CURRENTLY EXPLORING

*Things I want to understand beyond the surface.*

</div>

| Field | Areas of interest |
|:--|:--|
| Machine Learning | Generalization, model reliability, evaluation |
| Artificial Intelligence | LLMs, agents, intelligent applications |
| Data Science | Statistical analysis, data interpretation |
| Software Engineering | Architecture, testing, maintainability |
| UI/UX | Interface design, usability, visual consistency |
| Research | Experimental design, evidence-based evaluation |

I'm particularly interested in moving beyond simply using frameworks and libraries towards understanding the engineering decisions behind them.

---

<div align="center">

### 06 — BEYOND THE TERMINAL

*Because there's more to a person than their tech stack.*

</div>

A few things that make me, me:

- **Curiosity:** I enjoy going down rabbit holes and understanding how things actually work.
- **Independence:** I value figuring things out, developing my own solutions, and becoming self-reliant.
- **Creativity:** I care about aesthetics, design, and the little details that make something feel complete.
- **Storytelling:** Movies and television are some of my favourite ways to explore different perspectives.
- **Cats:** Coco and Aimi are important members of the household.
- **Continuous improvement:** I would rather build something substantial, learn from the experience, and make it better than settle for the bare minimum.

I like projects that combine technical problem-solving with creativity. There's too much to explore in computer science to limit myself to one direction.

---

<div align="center">

### 07 — WHERE I'M HEADED

*Still learning. Still building. Not done yet.*

</div>

My long-term goals include:

- Developing deeper expertise in machine learning and artificial intelligence.
- Building reliable, production-ready applications.
- Improving my software engineering and system design skills.
- Exploring applied machine learning research.
- Working on projects with practical value beyond academic demonstrations.
- Becoming increasingly independent in designing and developing complete systems.

I don't have everything figured out, and I don't think I need to.

I'd rather keep experimenting, take on increasingly challenging projects, and let the work shape the developer I'm becoming.

---

<div align="center">

### 08 — A LITTLE GITHUB ACTIVITY

*An overview of my work and contributions.*

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=Fatimaaasaleem&show_icons=true&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5&icon_color=87947A&ring_color=D17B60" width="48%"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Fatimaaasaleem&layout=compact&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5" width="48%"/>

<br/><br/>

<img src="https://streak-stats.demolab.com?user=Fatimaaasaleem&hide_border=true&background=171817&ring=D17B60&fire=D17B60&currStreakLabel=E8D8C5&sideLabels=E8D8C5&currStreakNum=E8D8C5&sideNums=87947A&dates=A89B8A" width="75%"/>

</div>

---

<div align="center">

### ✳ A FINAL NOTE

<br/>

*"little by little, better every build."*

<br/>

I'm still learning, still experimenting, and still figuring out what I'm capable of building.

But one thing is certain:

**I intend to keep building.**

<br/>

Thanks for stopping by.

<br/>

<sub>Made with curiosity, a little chaos, and an unreasonable number of browser tabs open.</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:171817,50:672F35,100:171817&height=120&section=footer" width="100%"/>

</div>
