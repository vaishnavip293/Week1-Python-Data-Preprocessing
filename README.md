# Week 1: Python for Machine Learning & Data Preprocessing

## Project overview
This beginner-friendly project demonstrates how to prepare a sample student performance dataset for a future machine learning task using Python, NumPy, Pandas, Matplotlib, Seaborn, and scikit-learn.

The dataset is synthetic and contains intentionally inserted missing values and one duplicate row for practice.

## Tasks covered
1. Import Python libraries.
2. Load and inspect a CSV dataset.
3. Perform exploratory data analysis (EDA).
4. Remove duplicate rows.
5. Fill missing numerical values with the median and categorical values with the mode.
6. Select relevant features and keep `Exam_Score` as the target.
7. Encode categorical columns using one-hot encoding and binary mapping.
8. Normalize selected numerical input features using Min-Max scaling.
9. Check the processed data and save it as a CSV file.

## Project structure
```text
Week1_Python_Data_Preprocessing/
├── data/
│   └── student_performance_raw.csv
├── notebooks/
│   └── Week1_Data_Preprocessing.ipynb
├── outputs/
│   └── (cleaned CSV is generated when notebook is run)
├── requirements.txt
├── README.md
└── Week1_Project_Report.docx
```

## How to run
1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebooks/Week1_Data_Preprocessing.ipynb` and run all cells from top to bottom.

If using Google Colab, upload the notebook and the `data/student_performance_raw.csv` file, or upload the complete project folder and preserve its directory structure.

## Output
After running the notebook, the processed file is saved as:
`outputs/student_performance_cleaned.csv`

## Notes
- The dataset is created only for educational practice; it does not contain real student records.
- This project demonstrates preprocessing and EDA. It does not train a predictive model.
- The target column `Exam_Score` is kept in its original 0–100 scale.
