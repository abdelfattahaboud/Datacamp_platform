<h1 align="center">🎓 DataCamp Platform Projects</h1>

<p align="center">
  <b>Selected projects from my DataCamp learning</b><br>
  Notebooks, datasets, and course work — starting with the Data Engineering track.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-DataCamp-03EF62?logo=datacamp&logoColor=black" alt="DataCamp">
  <img src="https://img.shields.io/badge/SQL-PostgreSQL-336791?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Format-Jupyter%20Notebook-F37726?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
</p>

---

## 📁 Projects in This Repository

| Folder | Project | Highlights |
|---|---|---|
| `Data Engineering track/5. Analyzing Student's Mental Health/` | **Analyzing Student's Mental Health** | A PostgreSQL notebook exploring a 2018 survey of students (international vs. domestic) at a Japanese international university — testing whether length of stay, language proficiency, academic level, and social connectedness relate to mental-health indicators |

### 🔎 About the Featured Project

The original study found that international students carry a higher risk of mental-health difficulties than the general population, with **social connectedness** and **acculturative stress** predicting depression. The notebook explores the `students` dataset in PostgreSQL to check those conclusions and whether **length of stay** is a contributing factor.

Dataset fields include: `inter_dom` (international/domestic), `japanese_cate` and `english_cate` (language proficiency), `academic` level, `age`, and `stay` (length of stay).

## 🛠️ Tech Stack

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791) ![SQL](https://img.shields.io/badge/SQL-0ea5e9) ![Jupyter](https://img.shields.io/badge/Jupyter-F37726) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## 🗂️ Repository Structure

```text
Datacamp_platform/
├── Data Engineering track/
│   ├── course content.txt
│   └── 5. Analyzing Student's Mental Health/
│       ├── notebook.ipynb        # PostgreSQL analysis notebook
│       ├── students.csv          # Survey dataset used by the notebook
│       └── mentalhealth.jpg      # Illustration used in the notebook
└── README.md
```

## 🚀 How to Run the Notebook

1. Load `students.csv` into a PostgreSQL table named `students`.
2. Open `notebook.ipynb` in Jupyter (or JupyterLab) and point its connection settings at your local PostgreSQL instance.
3. Run the cells from top to bottom — the notebook walks through the data dictionary first, then the queries.

> [!NOTE]
> This repository currently contains the Data Engineering track project above and will grow as more DataCamp projects are added.

---

<p align="center"><sub>DataCamp coursework — SQL · PostgreSQL · Jupyter</sub></p>
