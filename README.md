# Haven · House Price Studio

A responsive Streamlit dashboard for estimating house prices using the supplied scikit-learn linear regression model. Change the floor area and bedroom count to see the estimate update.

## Project files

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit dashboard |
| `requirements.txt` | Python dependencies |
| `model.joblib` | Your saved model, used for predictions |
| `01_house_prices_clean.csv` | Original training dataset, included for reference |

The app loads the model from the same folder as `app.py`. Keep `model.joblib` in the repository when deploying. The CSV is optional at runtime.

## Run locally

Use Python 3.13 in a virtual environment, then run these commands from this folder.

```bash
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux. Then run

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local URL printed by Streamlit.

## Deploy on Streamlit Community Cloud

1. Create a GitHub repository and upload the files listed above to its root. Make sure the dependency file is named **requirements.txt** (plural).
2. Open [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with GitHub.
3. Select **Create app**, choose the repository and branch, and set the entrypoint to `app.py`.
4. In advanced settings, select Python 3.13 if available, then deploy.
5. Open the provided app URL. Future changes pushed to the selected branch will be picked up by Community Cloud.

See the [Streamlit deployment guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy) for the latest interface.

## Model inputs and limitations

- `Area_sqft` is floor area in square feet.
- `Bedrooms` is the number of bedrooms.
- `Price_Lakhs` is the prediction target. The dashboard displays it in rupees, assuming the dataset's lakhs refer to INR. One lakh equals 100,000.
- The controls use the observed training ranges of 650–1,800 sq ft and 1–4 bedrooms. Some combinations may be uncommon in the training data.
- The estimate excludes location, condition and other market factors. It is an educational model output, not a professional valuation.

The saved model records scikit-learn **1.10.0**, which is pinned in the dependencies. If you replace the model, update the dependency version to match the environment that saved it and confirm the input column names.
