# Parental Satisfaction, Absenteeism, and Student Performance

This project explores how classroom participation and recorded grade bands vary across parental satisfaction, attendance, and subjects in the 480-record xAPI student dataset.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Evaluating-the-Impact-of-Parental-Satisfaction-Absenteeism-and-Subject-Choice-on-Student-Performance/blob/main/Student_Performance_Analysis.ipynb)

**[Open the interactive student outcomes explorer](https://abdurrahman04.github.io/Evaluating-the-Impact-of-Parental-Satisfaction-Absenteeism-and-Subject-Choice-on-Student-Performance/)**

[![Animated preview of the subject replay](docs/student-outcomes-preview.gif)](https://abdurrahman04.github.io/Evaluating-the-Impact-of-Parental-Satisfaction-Absenteeism-and-Subject-Choice-on-Student-Performance/)

| Resource | What you can do |
| :--- | :--- |
| [Original project report](Project%20experiment%20report.pdf) | Read the design, figures, and reported ANOVA. |
| [Colab notebook](Student_Performance_Analysis.ipynb) | Download the original data, reproduce the ANOVA, and recreate the participation and grade summaries. |
| [Dataset and analysis notes](data/README.md) | See the source, variable definitions, and the model used to match the project’s results. |

## Reproduce the analysis

Open the notebook in Colab and choose **Runtime → Run all**. For local use, open it with Jupyter and install pandas, NumPy, SciPy, and Matplotlib. A downloaded copy of the interactive page opens directly from `docs/index.html`.

The report’s F statistics reproduce with recorded **raised hands** as the ANOVA response. The model adds parental satisfaction, absence category, topic, and recorded gender in that order. The explorer also shows the dataset’s separate **Low**, **Middle**, and **High** grade bands as descriptive counts and percentages. The data are observational, so the results describe associations.

## Data citation

Elaf Abu Amrieh, Thair Hamtini, and Ibrahim Aljarah collected the [Students’ Academic Performance Dataset](https://www.kaggle.com/datasets/aljarah/xAPI-Edu-Data) using Kalboard 360. See their [source study](https://doi.org/10.14257/ijdta.2016.9.8.13). The original dataset and the explorer’s derived group totals are attributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
