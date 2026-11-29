# Project 05 — Simple Titanic Survival Streamlit App

A simple, beginner-friendly Streamlit web app that loads a trained Titanic Decision Tree model (`model.joblib`) and predicts survival probability in real time.

## Files

```text
project-05-titanic-streamlit-app/
├── app.py              # Simple Streamlit app with cached model loading & validation
├── train_model.py      # Trains DecisionTreeClassifier(max_depth=4) and saves model.joblib
├── model.joblib        # Saved scikit-learn model
├── requirements.txt    # Packages for Streamlit Community Cloud
├── test_app.py         # Simple unit tests for the app and model loading
└── README.md           # Run and deployment guide
```

## Run Locally

```bash
pip install -r requirements.txt
python train_model.py
streamlit run app.py
```

## Deploy for Free (Streamlit Community Cloud)

1. Create a public GitHub repository and upload `app.py`, `model.joblib`, and `requirements.txt` (or push this whole folder).
2. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
3. Click **New app**, choose your repository and branch, set **Main file path** to `app.py`, and click **Deploy**.
4. Open the public `.streamlit.app` link on your phone/browser, run a prediction, and take a screenshot for your InternCircle submission.

## Submission Checklist

- Link to your deployed Streamlit app
- Link to your GitHub repository
- Screenshot of a prediction in the app
