KidneyScope | CodeAvengers | MITS Gwalior
Chronic Kidney Disease Prediction and Analysis with Machine Learning
Python for Biomedical Engineering

1. RUN THE FULL APP
Extract the complete ZIP to a writable folder. Use Python 3.12 (64-bit).
On Windows double-click Start_Windows.bat. The first launch uses the internet
to install packages into a project-only .venv. Keep the terminal open. If
the browser does not open automatically, copy the printed local URL.
Stop with Ctrl+C. A successful launch displays Python + SQLite.
Alternative in a Python 3.12 virtual environment:
  python -m pip install -r requirements.txt
  python app.py

2. OFFLINE BACKUP
Open KidneyScope.html directly in Chrome or Edge. It runs the original
150-tree classifier without Python. CSV prediction, PDF and history work
locally. Train on CSV works locally in this file. The browser compares 10 randomized
tree configurations (5 depth limits with and without bootstrap sampling,
24 trees each). It fits imputation separately in each validation fold.
Refresh to restore the original model. For the complete 10 different
scikit-learn algorithms, use the Python launcher. Both modes support
CSV prediction, preview, target selection and training.

3. PRESENTATION
Choose Sample 001 > Run prediction (Non-CKD). Repeat with Sample 002 (CKD).
Predict > Predict from CSV > Demo_Samples.csv > select a row > Run prediction.
Use Download PDF and History. Manual entry supports dropdowns and numeric
input. Any blank field uses the training median or most frequent category.
Results with many missing inputs can be misleading. Use demo data only.

4. TRAIN ON A NEW CSV
Train on CSV > select Retrain_Demo.csv. The preview shows five rows and
missing counts. Select target as the target column, ckd as positive. Keep
age, bp, hemo, sc and dm selected. Train 10 models and compare. Open Predict
to use the winning model. Restore original or restart the app to reset.
Retrain_Demo.csv is a reduced version of your data, not an independent study.
To reproduce the original model upload data.csv, choose classification and
ckd, and leave id unchecked. Never select an identifier or label as a feature.
Uploaded models are session-only. The active model is shared across tabs.

Use UTF-8 comma-separated files under 3.5 MB, 20–5000 records, 2–65 columns,
a complete binary target, at least eight distinct examples per class, and
numeric or two-category predictors. Header names and values are normalized
to lowercase. Remove constant inputs. Blank, ?, NA, N/A, NaN and null mean
missing. For prediction, include all active headers with matching categories
and dataset ranges. Download template CSV in Predict from CSV for an example.
Some models such as SVM provide a class only. Reports label the model used.
Only use non-sensitive de-identified classroom records. The Python version
saves local unencrypted history in kidney_history.sqlite. Offline history
uses browser storage. Clear history separately in each mode. PDFs remain.

5. METHOD AND DATA
data.csv is the supplied kidney_disease (1).csv, unchanged. No external
records were merged. 400 records, 24 inputs, 250 CKD, 150 non-CKD. Whitespace
and missing markers were standardized. We excluded id and classification.
A stratified 80/20 split with seed 42 reserved 80 examples for testing.
Each training fold fits imputation and any scaling independently. Greatest
mean five-fold CKD F1 wins, then recall and accuracy. Extra Trees selected.
It got 50 CKD and 30 non-CKD cases correct in this one test set. Several
models tied on test accuracy. This is a small retrospective dataset without
external validation. Scores do not measure future risk or disease stage.
Never use this application for clinical decisions.

6. FILES
KidneyScope_CodeAvengers.ipynb runs independently with the embedded original
data. Open in Colab or Jupyter. Install matplotlib for notebook plots.
train.py rebuilds the original artifacts with python train.py. This exporter
expects the original CSV and Extra Trees. For new files use Train on CSV.
python verify.py checks model agreement without changing your history.
app.py provides local Python inference, training and SQLite persistence.
model.json and KidneyScope.joblib are generated from the original dataset.
Load only trusted joblib files. Papa Parse 5.5.3 is bundled with MIT license.

7. UPDATED DASHBOARD
Use the sidebar to switch light and dark modes. Guide explains each page.
Explore compares test samples and displays their feature distributions by
recorded class. Blank values are excluded from the distribution chart.
Change the metric in Top models to compare the three highest scores.
Analysis exports all ten classifiers as CSV. History exports the filtered
results only. These files contain unencrypted data. Use demonstration cases.
