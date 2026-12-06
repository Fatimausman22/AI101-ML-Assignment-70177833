# AI-101 Machine Learning Assignment — Training Machine Learning Models on Three Data Modalities

| Field | Details |
|---|---|
| **Student Name** | Fatima Usman |
| **Roll No. / SAP ID** | 70177833 |
| **Section** | B |
| **Course** | Introduction to Artificial Intelligence (AI-101) — Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect, Department of Intelligent Systems, The University of Lahore |
| **Repository** | https://github.com/fatimausman22/AI101-ML-Assignment-70177833 |
| **Graded Tasks (1 per pool)** | **A3** (Pool A), **B2** (Pool B), **C3** (Pool C) |
| **Bonus Tasks (All 9 completed)** | **A1, A2, B1, B3, C1, C2** (+5 bonus eligible) |

---

## Completed Tasks, Notebooks & 2-Page IEEE Reports

| Pool | Task ID | Task Title | Role | Executed Notebook | 2-Page IEEE Report | Key Test Result |
|---|---|---|---|---|---|---|
| **Pool A** | **A1** | Breast Cancer Diagnosis | Bonus | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177833_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177833_A1_Report.pdf) | Reduced RBF SVM: F1 `0.9756`, Recall `0.9524`, AUC `0.9950` |
| **Pool A** | **A2** | Concrete Compressive Strength | Bonus | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177833_A2_Report.pdf](A2_Concrete_Strength/report/70177833_A2_Report.pdf) | Eng. Gradient Boosting: RMSE `4.5731` MPa, MAE `3.3477`, R² `0.9299` |
| **Pool A** | **A3** | Dry Bean Variety Recognition | **Graded** | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177833_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70177833_A3_Report.pdf) | RBF SVM: Macro-F1 `0.9360`, Acc `0.9218` (5 PCA keeps 99.65%) |
| **Pool B** | **B1** | Fraudulent Job Posting Detection | Bonus | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177833_B1_Report.pdf](B1_Fake_Job_Postings/report/70177833_B1_Report.pdf) | Balanced Linear SVM: Fraud F1 `0.8710`, PR-AUC `0.9368` |
| **Pool B** | **B2** | Wine Critic-Score Prediction | **Graded** | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177833_B2_Report.pdf](B2_Wine_Review_Scores/report/70177833_B2_Report.pdf) | Ridge (α=1.0): MAE `1.1691`, RMSE `1.4906`, R² `0.7682` |
| **Pool B** | **B3** | Clothing Review Star Ratings | Bonus | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177833_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177833_B3_Report.pdf) | Balanced LogReg: Macro-F1 `0.4877`, Ord. MAE `0.4413` (3-class Acc `81.98%`) |
| **Pool C** | **C1** | English → Urdu Machine Translation | Bonus | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70177833_C1_Report.pdf](C1_English_Urdu_NMT/report/70177833_C1_Report.pdf) | BiGRU+Attn Beam4: BLEU `5.70`, chrF `21.67` vs MarianMT `25.59` / `45.64` |
| **Pool C** | **C2** | Abstractive News Summarisation (XSum) | Bonus | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177833_C2_Report.pdf](C2_News_Summarisation/report/70177833_C2_Report.pdf) | T5-small FT: ROUGE-1 `29.84`, ROUGE-2 `8.72`, ROUGE-L `23.24` |
| **Pool C** | **C3** | Image Captioning (Flickr8k) | **Graded** | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177833_C3_Report.pdf](C3_Image_Captioning/report/70177833_C3_Report.pdf) | EffNet-B0 + LSTM (Beam 5): BLEU-1 `61.37`, BLEU-4 `20.70` |

---

## How to Run the Code

1. **Install dependencies (Python 3.11):**
   ```bash
   pip install -r requirements.txt
   ```
2. **Pool A & Pool B notebooks (`A1`–`A3`, `B1`–`B3`):** Run locally or on Google Colab CPU. Datasets either load directly via `scikit-learn`/`ucimlrepo` or auto-download per each task's `data/README.md`.
3. **Pool C notebooks (`C1`, `C2`, `C3`):** Run on Google Colab with a free **T4 GPU** (`Runtime → Change runtime type → T4 GPU → Run all`). All datasets (OPUS-100, XSum, Flickr8k) download automatically inside the notebooks, and all random seeds are fixed at `42`.

---

## Academic Integrity & AI Use Disclosure

See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for the complete task-by-task AI use disclosure statement. Every metric, table, and figure in all nine reports comes directly from the executed notebooks in this repository.
