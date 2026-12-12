# CA1 & CA2 – Capstone Project (Strategic Thinking)

**Who Will Buy Again? Predicting Customer Churn and Lifetime Value to Prioritise Retention Spend at a UK Online Retailer**

Maciel Lourdes Cáceres Orozco (2026540) · Higher Diploma in Data Analytics for Business · CCT College Dublin · Lecturer: Taufique Ahmed

## Repository structure

| Path | Content |
|---|---|
| `CA-1 Capstone project proposal- Strategic Thinking.docx` | CA1 – Capstone project proposal |
| `ethics form.pdf` | CA1 – Ethics form |
| `Project_2/CA2_Strategic_Thinking_Report_2026540.docx` | CA2 – Report (EDA, data preparation and findings) |
| `Project_2/CA2_EDA_Data_Preparation_Online_Retail_II_CSV.ipynb` | CA2 – Jupyter notebook (data understanding, cleaning, EDA, inferential tests, feature engineering) |
| `Project_2/CA2_AI_Declaration_2026540.docx` | CA2 – Cover page and AI declaration |

## Dataset

The raw data are **not stored in this repository** (excluded through `.gitignore`).

- **Online Retail II** – Chen, D. (2012), UCI Machine Learning Repository, https://doi.org/10.24432/C5CG6D
- Licence: Creative Commons Attribution 4.0 (CC BY 4.0)
- 1,067,371 transaction lines, 01/12/2009 – 09/12/2011, 8 variables

## How to run the notebook

1. Download `online_retail_II.xlsx` from the UCI link above.
2. Place it in the `Project_2/` folder, next to the notebook.
3. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scipy openpyxl
   ```
4. Open the notebook and run all cells. The first run converts both Excel sheets into `online_retail_II.csv`; later runs load the CSV directly.

Running the notebook creates `data/clean_customer_features.csv` (5,852 customers × 19 features) and the figures in `figures/`. Both folders are generated locally and are not tracked.

## Next steps (Semester 2)

RFM / K-Means segmentation, time-based churn modelling, BG/NBD + Gamma-Gamma CLV estimation and a Streamlit prototype.
