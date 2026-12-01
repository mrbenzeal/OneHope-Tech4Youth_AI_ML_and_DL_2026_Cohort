# Tech4Youth AI/ML — four capstone projects

**Obinna Ani** · GitHub: https://github.com/mrbenzeal

Four self-contained capstones following the Tech4Youth reference: churn (classification), California housing (regression), mall segmentation (clustering/PCA), and SMS spam detection (NLP). Each folder has a standalone notebook, `train.py`, `streamlit_app.py`, requirements, and a project README.

## Status and responsible submission
These are implementation-ready source packages. The source datasets are **not embedded** here; they are downloaded by training scripts on a machine with network access. Because dataset downloads were not available in this execution environment, no measured metrics or trained models are claimed and no model binaries or live links are fabricated. Training, a real model artifact, local testing, GitHub publication, deployment and checking all four public URLs remain necessary before submission.

## Local execution
For EACH project folder, run `pip install -r requirements.txt`, `python train.py`, then `streamlit run streamlit_app.py`. Ensure `artifacts/model.joblib` is created and commit it before cloud deployment. Consult each README for the prescribed dataset, measures, and caveats.

## Provenance and learning alignment
Aligned with supplied sessions on cleaning, regression, classification/evaluation, K-Means, PCA and NLP, including the instructor-provided Streamlit pattern of caching model resources. Original submission reference: `AI & ML-Capstone Project References AI and Machine Learning Track.pdf`.

## Final submission checklist
- [ ] All four project notebooks run top-to-bottom on actual public data.
- [ ] All four `artifacts/model.joblib` files and measured metrics committed.
- [ ] Four public GitHub repositories (or ask tutor if a monorepo is acceptable).
- [ ] Four deployed `.streamlit.app` links open and pass a form-submission test.
- [ ] Record the GitHub and Streamlit URLs in each README and submit by deadline.
