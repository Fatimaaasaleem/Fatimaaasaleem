\<!--
&#x20; FATIMA'S GITHUB PROFILE
&#x20; Theme: Dark academia / vintage developer scrapbook
&#x20; Palette: Obsidian, charcoal, oxblood, muted tomato, antique cream, sage
\-->

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=rect&color=171817&height=170&section=header&text=hey,%20i](https://capsule-render.vercel.app/api?type=rect\&color=171817\&height=170\&section=header\&text=hey,%20i)'m%20fatima!&fontSize=48&fontColor=E8D8C5&fontAlignY=45&desc=computer%20science%20student%20%7C%20developer%20%7C%20curious%20mind&descAlignY=72&descSize=14&descColor=D17B60" width="100%"/>

\<br/>

**✳ building things, figuring things out, and making the internet a little more interesting. ✳**

\<br/>



\


\</div>

---

## 01 / a little introduction

```python
class Fatima:
    def __init__(self):
        self.role = "Computer Science Undergraduate"
        self.university = "International Islamic University Islamabad"
        self.interests = [
            "Artificial Intelligence",
            "Machine Learning",
            "Software Engineering",
            "Data Science",
            "Creative Development"
        ]
        self.primary_language = "Python"
        self.current_mission = "Build meaningful software"

    def philosophy(self):
        return "Understand deeply. Build thoughtfully. Keep improving."
```

I'm a Computer Science undergraduate with a growing interest in the intersection of artificial intelligence, machine learning, and software engineering.

I enjoy taking ideas from the initial research and experimentation stage all the way to functional applications. Whether it's training a classification model, exploring how AI systems can understand context, designing an application interface, or figuring out a particularly stubborn bug, I like understanding the entire process rather than just getting something to work.

I'm especially interested in building software that is not only technically sound but also genuinely useful and thoughtfully designed.

I believe the best way to learn technology is to work with it, question it, break things, understand why they broke, and build something better.

---

## 02 / the academic side

**Bachelor of Science in Computer Science**

International Islamic University Islamabad (IIUI)

Currently pursuing my undergraduate degree, with particular interests in:

- Artificial Intelligence and Intelligent Systems
- Machine Learning and Predictive Modelling
- Data Science and Statistical Analysis
- Software Development and Architecture
- Human-Centred Application Design

My academic interests have increasingly moved towards applied machine learning: understanding how models learn, how they behave on unseen data, and whether their performance holds up beyond the dataset on which they were developed.

I enjoy the combination of theoretical understanding and practical experimentation that goes into building reliable systems.

---

## 03 / things i've been building

### ✳ 01. Machine Learning-Based Air Quality Classification System

**Applied Machine Learning · Research · Data Science · Streamlit**

An end-to-end machine learning project developed as part of my BSCS internship.

The central research question is:

*How well do machine learning models generalize across different cities, time periods, and datasets when classifying air quality?*

Rather than treating model accuracy as the only measure of success, this project explores model development, evaluation, reliability, and generalization.

**What went into it:**

- Worked with the City Hour Air Quality Dataset containing approximately 578,795 processed observations.
- Explored environmental pollutant measurements and their relationship with air quality categories.
- Performed data cleaning, preprocessing, missing-value handling, and feature preparation.
- Investigated and addressed target leakage during dataset preparation.
- Compared multiple machine learning algorithms.
- Performed hyperparameter tuning and model selection.
- Evaluated models using accuracy, precision, recall, F1-score, and class-level performance.
- Developed a final tuned Random Forest classifier.
- Saved and integrated trained model artifacts for application-level inference.
- Built an interactive Streamlit application for manual predictions and batch CSV analysis.

**Final model configuration:**

| Parameter             | Configuration |
| --------------------- | ------------- |
| Algorithm             | Random Forest |
| Estimators            | 200           |
| Maximum depth         | 10            |
| Minimum samples leaf  | 5             |
| Minimum samples split | 10            |
| Feature selection     | sqrt          |
| Class weighting       | Balanced      |
| Random state          | 42            |

**Validation results:**

| Metric         | Result |
| -------------- | -----: |
| Accuracy       | 59.54% |
| Macro F1-score | 55.44% |

*These are validation results, not held-out test results.*

**Technology stack:**

`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Streamlit` `Joblib`

**What I'm learning from this project:**

Model development is only one part of machine learning. Dataset quality, leakage prevention, evaluation methodology, class imbalance, and generalization are just as important.

The goal is to understand not simply whether a model performs well, but where, why, and under what conditions it can be trusted.

Repository: [Air Quality Classification](https://github.com/Fatimaaasaleem/air-quality-classification)

---

### ✳ 02. Talking Tomatoes

**Conversational AI · Recommendation Systems · Full Application Development**

A personal AI-powered movie and television companion built around a simple idea:

*Entertainment discovery should feel like having a conversation with someone who understands your taste.*

Talking Tomatoes is designed to go beyond a basic movie recommendation interface. It combines conversational AI, personalized discovery, viewing history, user preferences, and structured entertainment data into one application.

**Core features and engineering work:**

- Integrated conversational AI using Gemini through an OpenAI-compatible API.
- Integrated TMDB for movie and television discovery and metadata.
- Developed a tool-calling architecture that allows the AI to interact with application functionality.
- Implemented personalized movie and TV recommendations.
- Built persistent user preferences and viewing-history management.
- Developed watchlist and personal library functionality.
- Implemented individual media ratings, including rating updates and clearing.
- Added recommendation feedback and viewing-history-aware recommendations.
- Developed conversational context management to maintain relevant conversation history.
- Implemented spoiler-aware television discussions using season and episode progress.
- Designed safeguards against discussing episodes beyond the user's viewing progress.
- Added friendly error handling for API timeouts, connection failures, authentication issues, and rate limits.
- Integrated a secondary AI provider as an additional provider option.
- Used SQLite for persistent application data.

**Technology stack:**

`Python` `Streamlit` `SQLite` `Gemini API` `TMDB API` `REST APIs`

**What makes this project interesting to me:**

It combines several areas of software development into one system: conversational AI, database design, external API integration, recommendation logic, application architecture, and user experience.

It's also a reminder that a good AI application is much more than a chat interface. The surrounding systems, data, context, and safeguards matter just as much.

Repository: [Talking Tomatoes](https://github.com/Fatimaaasaleem/Talking-Tomatoes)

---

## 04 / my technical toolbox

### Programming languages

\


### Machine Learning & Data Science



\


- Data preprocessing and cleaning
- Exploratory data analysis
- Supervised machine learning
- Classification algorithms
- Feature engineering
- Hyperparameter tuning
- Model evaluation and validation

### Application Development



\


- Streamlit application development
- Relational database fundamentals
- API integration
- Application architecture
- Version control and collaborative workflows
- UI development and styling

### Artificial Intelligence

- LLM integration and API-based development
- Conversational application design
- Tool calling and function execution
- Context management
- Recommendation systems
- Spoiler-aware conversational logic

---

## 05 / currently exploring

A few things I'm actively interested in learning and understanding more deeply:

| Area                    | What interests me                                 |
| ----------------------- | ------------------------------------------------- |
| Machine Learning        | Generalization, evaluation, and model reliability |
| Artificial Intelligence | LLMs, agents, and intelligent applications        |
| Data Science            | Understanding patterns through data               |
| Software Engineering    | Maintainability, architecture, and testing        |
| UI/UX                   | Making functional applications feel intuitive     |
| Research                | Asking better questions and evaluating evidence   |

I want to keep expanding beyond simply using libraries and frameworks, towards understanding the engineering decisions behind them.

---

## 06 / beyond the terminal

A few things that make me, me.

- **Curiosity:** I like going down rabbit holes and understanding how things actually work.
- **Independence:** I value learning to figure things out and building things on my own.
- **Creativity:** I care about aesthetics and design just as much as functionality.
- **Storytelling:** Movies and television are among my favourite ways to explore different perspectives and ideas.
- **Cats:** Proud human to Coco and Aimi.
- **Continuous improvement:** I'd rather build something substantial, learn from it, and improve it than settle for the bare minimum.

I enjoy projects that let me combine technical problem-solving with creativity. I don't want to limit myself to one area of computer science when there's so much left to explore.

---

## 07 / what i'm working towards

I'm interested in growing into a developer who can understand problems at multiple levels: from data and algorithms to system design and the experience of the person using the application.

Some long-term goals:

- Develop deeper expertise in machine learning and AI.
- Build more robust, production-ready applications.
- Improve my software engineering and system design skills.
- Explore research opportunities in applied machine learning.
- Work on projects that have practical value beyond academic demonstrations.
- Become more independent and confident in designing and developing complete systems.

I don't have everything figured out, and that's part of the process.

---

## 08 / a little github activity

\<div align="center">

\<img src="[https://github-readme-stats.vercel.app/api?username=Fatimaaasaleem&show_icons=true&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5&icon_color=87947A&ring_color=D17B60](https://github-readme-stats.vercel.app/api?username=Fatimaaasaleem\&show_icons=true\&hide_border=true\&bg_color=171817\&title_color=D17B60\&text_color=E8D8C5\&icon_color=87947A\&ring_color=D17B60)" width="49%"/> \<img src="[https://github-readme-stats.vercel.app/api/top-langs/?username=Fatimaaasaleem&layout=compact&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5](https://github-readme-stats.vercel.app/api/top-langs/?username=Fatimaaasaleem\&layout=compact\&hide_border=true\&bg_color=171817\&title_color=D17B60\&text_color=E8D8C5)" width="49%"/>

\<img src="[https://streak-stats.demolab.com?user=Fatimaaasaleem&hide_border=true&background=171817&ring=D17B60&fire=D17B60&currStreakLabel=E8D8C5&sideLabels=E8D8C5&currStreakNum=E8D8C5&sideNums=87947A&dates=A89B8A](https://streak-stats.demolab.com?user=Fatimaaasaleem\&hide_border=true\&background=171817\&ring=D17B60\&fire=D17B60\&currStreakLabel=E8D8C5\&sideLabels=E8D8C5\&currStreakNum=E8D8C5\&sideNums=87947A\&dates=A89B8A)" width="80%"/>

\</div>

---

\<div align="center">

### ✳ a final note

*"little by little, better every build."*

I am still learning, still experimenting, and still figuring out what I'm capable of building.

But one thing is certain: I intend to keep building.

\<br/>

**Thanks for stopping by.**

\<sub>Designed with curiosity, a little chaos, and an unreasonable number of browser tabs open.\</sub>

\<br/>

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=672F35&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=672F35\&height=100\&section=footer)" width="100%"/>

\</div>
