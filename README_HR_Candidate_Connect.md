# HR–Candidate Connect — Project README

This project demonstrates a **working prototype** that matches job requirements with candidate resumes using simple AI-based logic.

---

## Quick answers

**1) Which matching algorithm / ML technique?**  
- Baseline: TF–IDF + cosine similarity (implemented here).  
- Next: Sentence embeddings (`sentence-transformers`) + cosine similarity.  
- Advanced: Learning-to-rank models combining skills, experience, industry, etc.

**2) How to handle incomplete/unstructured data?**  
- Parse resumes (PDF/Word/OCR).  
- Extract skills via curated vocabulary + fuzzy matching.  
- Impute missing fields (regex years, industry medians).  
- Use confidence scores, partial matches, human-in-the-loop review.  
- Enrich with LinkedIn/structured forms.

---

## How to run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook hr_candidate_connect_prototype.ipynb
   ```

3. Run all cells top-to-bottom.

---

## Step-by-step project plan

1. Collect & parse resumes.  
2. Define schema (name, skills[], years_experience, industry, raw_text).  
3. Preprocess text + extract skills.  
4. Baseline matching (TF–IDF + cosine similarity).  
5. Upgrade with embeddings.  
6. Add features (skill overlap, experience gap, industry match).  
7. Train ranking model if you have labels.  
8. Expose as API (FastAPI/Flask).  
9. Add UI (Streamlit).  
10. Monitor + retrain.

---
