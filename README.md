
<!--
  FATIMA'S GITHUB PROFILE
  THEME: DARK ACADEMIA / VINTAGE DEVELOPER JOURNAL

  Palette:
  Obsidian     #171817
  Charcoal     #292A26
  Oxblood      #672F35
  Tomato       #D17B60
  Dusty Rose   #B88A70
  Antique      #E8D8C5
  Sage         #87947A
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=230&color=0:171817,35:292A26,70:672F35,100:D17B60&text=Fatima&fontColor=E8D8C5&fontSize=85&fontAlignY=45&desc=COMPUTER%20SCIENCE%20%20%E2%80%A2%20%20AI%2FML%20%20%E2%80%A2%20%20DEVELOPMENT&descSize=13&descAlignY=68&stroke=B88A70&strokeWidth=1" width="100%" />

<br>

<em>✦ a curious mind with a terminal open and too many ideas ✦</em>

<br><br>

[![GitHub](https://img.shields.io/badge/GitHub-171817?style=for-the-badge&logo=github&logoColor=E8D8C5)](https://github.com/Fatimaaasaleem)
[![Python](https://img.shields.io/badge/Python-292A26?style=for-the-badge&logo=python&logoColor=D17B60)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine_Learning-672F35?style=for-the-badge&logo=scikitlearn&logoColor=E8D8C5)](https://scikit-learn.org/)

<br>

<sub>INDEPENDENT THINKING &nbsp; · &nbsp; CREATIVE BUILDING &nbsp; · &nbsp; CONSTANT LEARNING</sub>

</div>

<br>

<table>
<tr>
<td bgcolor="#171817" width="100%">

<sub>✧ &nbsp; 001 / A LITTLE INTRODUCTION</sub>

# Hello, world.

I'm **Fatima** — a Computer Science undergraduate at the International Islamic University Islamabad.

I'm interested in the space where technology, creativity, and problem-solving meet. I enjoy exploring machine learning, building AI-powered applications, working with real-world datasets, and turning ideas into things that actually work.

I don't just want to write code that runs. I want to understand the decisions behind it, build things properly, and keep improving the way I think and develop.

<blockquote>
<i>"The best way to understand something is to build it."</i>
</blockquote>

<sub>Currently pursuing my BS Computer Science degree · Expected graduation 2027</sub>

</td>
</tr>
</table>

<br>

<div align="center">

<sub>✦ &nbsp; THE CURRENT CHAPTER &nbsp; ✦</sub>

</div>

<table>
<tr>
<td align="center" bgcolor="#672F35" width="33%">

<font color="#E8D8C5">

### 02

**THE STUDENT**

</font>

<sub>BS Computer Science</sub>

<sub>IIUI · 2027</sub>

</td>
<td align="center" bgcolor="#292A26" width="33%">

<font color="#D17B60">

### 03

**THE BUILDER**

</font>

<sub>AI-powered applications</sub>

<sub>ML experiments</sub>

</td>
<td align="center" bgcolor="#171817" width="33%">

<font color="#87947A">

### 04

**THE EXPLORER**

</font>

<sub>Data science</sub>

<sub>Creative development</sub>

</td>
</tr>
</table>

<br>

<div align="center">

# ━━━  THE PROJECT ARCHIVE  ━━━

<sub>Things I've imagined, engineered, debugged, and brought to life.</sub>

</div>

<br>

<table>
<tr>
<td bgcolor="#672F35">

<sub>FILE NO. 01 &nbsp; / &nbsp; RESEARCH & MACHINE LEARNING</sub>

# Air Quality Classification System

<sub>AN INVESTIGATION INTO DATA, MODELS & GENERALIZATION</sub>

</td>
</tr>
<tr>
<td bgcolor="#171817">

**The idea**

An end-to-end machine learning project investigating whether air-quality classification models can generalize across cities, time periods, and datasets — rather than simply performing well on familiar observations.

**Inside the project**

- Data cleaning and preprocessing of the City Hour Air Quality dataset.
- Analysis of 578,795 processed observations across 26 Indian cities.
- Pollutant-based classification using PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, and Benzene.
- Target leakage investigation and removal.
- Model comparison and hyperparameter tuning.
- Reusable prediction pipeline and saved model artifacts.
- Interactive Streamlit application with manual prediction and CSV upload.

<br>

<sub>✦ SELECTED MODEL — RANDOM FOREST</sub>

| Parameter | Final configuration |
|:--|:--|
| Estimators | 200 |
| Maximum depth | 10 |
| Minimum samples leaf | 5 |
| Minimum samples split | 10 |
| Maximum features | sqrt |
| Class weighting | balanced |
| Random state | 42 |

<br>

<sub>✦ VALIDATION NOTEBOOK</sub>

<table>
<tr>
<td align="center" bgcolor="#292A26" width="50%">

<sub>VALIDATION ACCURACY</sub>

# <font color="#D17B60">59.54%</font>

</td>
<td align="center" bgcolor="#292A26" width="50%">

<sub>MACRO F1-SCORE</sub>

# <font color="#87947A">55.44%</font>

</td>
</tr>
</table>

<sub>These are validation results, not final test-set results.</sub>

<br>

<sub>TECH STACK</sub>

`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Streamlit` `Joblib`

<br>

<a href="https://github.com/Fatimaaasaleem/air-quality-classification">
<img src="https://img.shields.io/badge/EXPLORE_REPOSITORY-672F35?style=for-the-badge&logo=github&logoColor=E8D8C5" />
</a>

</td>
</tr>
</table>

<br>

<table>
<tr>
<td bgcolor="#292A26">

<sub>FILE NO. 02 &nbsp; / &nbsp; ARTIFICIAL INTELLIGENCE & PERSONAL SOFTWARE</sub>

# Talking Tomatoes

<sub>A MOVIE COMPANION WITH A LITTLE PERSONALITY.</sub>

</td>
</tr>
<tr>
<td bgcolor="#171817">

**The idea**

What if discovering your next favourite movie felt less like scrolling through endless lists and more like talking to someone who understands your taste?

Talking Tomatoes is an AI-powered movie and television companion built around personalized discovery, conversational interaction, and viewing history.

**What makes it interesting**

- Conversational movie and TV recommendations.
- TMDB-powered media search and discovery.
- Personalized recommendations based on preferences.
- Persistent watchlists and viewing history.
- Personal ratings and recommendation feedback.
- Context-aware conversations.
- TV season and episode information.
- Spoiler-aware television progress tracking.
- Structured tool calling and database operations.
- User-friendly handling of API failures and rate limits.

<br>

<sub>✦ UNDER THE HOOD</sub>

| Component | Implementation |
|:--|:--|
| Language | Python |
| Interface | Streamlit |
| Database | SQLite |
| Primary AI | Gemini API |
| Additional AI | Secondary provider integration |
| Media data | TMDB API |
| Architecture | Service layer + tool executor |

**A few engineering details**

- Conversation context-window management.
- Structured tool execution for media and database operations.
- Viewing-history-aware recommendation logic.
- Rating updates and clearing operations.
- TV progress tracking based on the last watched episode.
- Spoiler-aware retrieval that respects viewing progress.

<br>

<sub>TECH STACK</sub>

`Python` `Streamlit` `SQLite` `Gemini` `TMDB` `APIs`

<br>

<a href="https://github.com/Fatimaaasaleem/Talking-Tomatoes">
<img src="https://img.shields.io/badge/EXPLORE_REPOSITORY-672F35?style=for-the-badge&logo=github&logoColor=E8D8C5" />
</a>

</td>
</tr>
</table>

<br>

<div align="center">

# ━━━  THE TOOLBOX  ━━━

<sub>My ever-growing collection of tools and technologies.</sub>

<br><br>

</div>

<table>
<tr>
<td bgcolor="#171817" width="50%">

<sub>01 / LANGUAGES</sub>

<br><br>

<img src="https://skillicons.dev/icons?i=python,cpp,sql&theme=dark" />

<br><br>

<sub>02 / DATA & MACHINE LEARNING</sub>

<br><br>

<img src="https://skillicons.dev/icons?i=numpy,pandas,sklearn&theme=dark" />

</td>
<td bgcolor="#292A26" width="50%">

<sub>03 / DEVELOPMENT</sub>

<br><br>

<img src="https://skillicons.dev/icons?i=streamlit,sqlite,git,github,vscode&theme=dark" />

<br><br>

<sub>04 / OTHER TOOLS</sub>

<br><br>

`Matplotlib` &nbsp; `Joblib` &nbsp; `REST APIs`

`Gemini API` &nbsp; `TMDB API`

</td>
</tr>
</table>

<br>

<div align="center">

# ━━━  THE GITHUB JOURNAL  ━━━

<sub>A little snapshot of the work in progress.</sub>

<br><br>

<img src="https://github-readme-stats.vercel.app/api?username=Fatimaaasaleem&show_icons=true&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5&icon_color=B88A70&ring_color=672F35" width="49%" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Fatimaaasaleem&layout=compact&hide_border=true&bg_color=171817&title_color=D17B60&text_color=E8D8C5" width="41%" />

<br><br>

<img src="https://streak-stats.demolab.com?user=Fatimaaasaleem&hide_border=true&background=171817&ring=672F35&fire=D17B60&currStreakLabel=D17B60&sideLabels=B88A70&currStreakNum=E8D8C5&sideNums=E8D8C5&dates=87947A" width="75%" />

<br><br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Fatimaaasaleem&bg_color=171817&color=E8D8C5&line=D17B60&point=B88A70&area=true&hide_border=true" width="100%" />

</div>

<br>

<table>
<tr>
<td bgcolor="#672F35">

<sub>✧ &nbsp; 05 / BEYOND THE TERMINAL</sub>

# A life outside the code.

I love good storytelling, thoughtful design, interesting ideas, and exploring things that have absolutely nothing to do with my coursework.

Movies and television are a big part of that — and, unsurprisingly, they inspired one of my favourite projects.

Also, I have two cats, **Coco and Aimi**, who are much better at taking breaks than I am.

</td>
</tr>
</table>

<br>

<div align="center">

# ━━━  WHAT'S NEXT?  ━━━

<br>

<table>
<tr>
<td bgcolor="#171817">

<font color="#D17B60">01</font> &nbsp; Strengthening my foundations in AI and machine learning.

<font color="#D17B60">02</font> &nbsp; Understanding model generalization and evaluation.

<font color="#D17B60">03</font> &nbsp; Building complete, thoughtfully engineered applications.

<font color="#D17B60">04</font> &nbsp; Improving software architecture and development practices.

<font color="#D17B60">05</font> &nbsp; Exploring new technologies and creative ideas.

</td>
</tr>
</table>

<br><br>

<sub>✦ END OF ENTRY · THE STORY IS STILL BEING WRITTEN ✦</sub>

# Still learning. Still building.

<em>One idea at a time. One problem at a time.</em>

<br>

<img src="https://komarev.com/ghpvc/?username=Fatimaaasaleem&style=for-the-badge&color=672F35&label=VISITORS" />

<br><br>

<sub>MADE WITH CURIOSITY, PERSISTENCE & A LITTLE CHAOS.</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:171817,50:672F35,100:D17B60&height=100&section=footer" width="100%" />
