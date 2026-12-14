# AgriIndia

**Smart agriculture tools for Indian farmers — rebuilt as a full-stack web app.**

AgriIndia's latest version replaces the old Streamlit interface with a responsive website served by **FastAPI**. Its crop, plant-disease, and market-price features call the Python models through the API, while the browser provides a simpler interface for farmers.

[![Project files and latest website bundle](https://img.shields.io/badge/Latest%20website%20%2B%20models-Google%20Drive-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing)

> **Get the latest version:** Download and extract the AgriIndia project ZIP from the [Google Drive project folder](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing). The ZIP includes the FastAPI app, website files, models, data, and Windows launcher. The older Streamlit source currently visible in this repository is the previous version; use the Drive bundle for the latest site.

## What the new website includes

- **Overview:** agriculture information, project introduction, and video.
- **Crop advisor:** crop suggestions from soil and climate values using the saved ML model.
- **Plant health:** leaf image classification using the CNN model.
- **Weather:** current conditions and a seven-day forecast for Indian towns and cities.
- **Market outlook:** price estimates from the saved model and project market dataset.
- **Farm store:** farming products and shopping links.
- **Agriculture journal:** agriculture stories and recent India headlines.
- **Farming by state:** state crop and farming information.
- **Farmer Market Connect:** selling guidance, market and government links, and a profit calculator.
- **About and team:** project background and Abir's profile.

## Start on Windows

1. Install **64-bit Python 3.10**.
2. Extract the latest ZIP from the [Google Drive folder](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing).
3. Open the extracted project folder and double-click **`start.bat`**. On first run it creates a virtual environment and installs the Python packages.
4. Open the URL printed in the terminal, usually `http://127.0.0.1:8765`.

**Port error workaround:** If port 8765 is occupied, open http://127.0.0.1:8765 and use the AgriIndia site already running there. To restart it, go to that server’s original terminal, press **Ctrl+C**, then run start.bat again. If another app owns 8765, activate the project environment and launch on 8766:

```powershell
.\.venv\Scripts\Activate.ps1
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8766
```

Then open http://127.0.0.1:8766. Keep the server terminal open while using the site.

The first installation is large because TensorFlow and other ML packages are required. The models load when their feature is first used. The `/api/health` page reports whether expected model and dataset files are present; a prediction confirms whether a model is compatible with the installed libraries.

## API

FastAPI serves both the website and API. Open `/docs` on the local site for the interactive API reference. Main endpoints include:

- `GET /api/health`
- `POST /api/crop/recommend`
- `POST /api/disease/detect`
- `GET /api/weather?city=Kolkata`
- `GET /api/news`
- `GET /api/market/options`
- `POST /api/market/predict`

## Screenshots

Screenshots in the previous README showed the old Streamlit interface, so they are not presented as previews of this version. The current FastAPI site runs locally; a screenshot gallery can be added when a shareable preview is available.

## Technology

Python 3.10 · FastAPI · Uvicorn · HTML · CSS · JavaScript · scikit-learn · LightGBM · XGBoost · TensorFlow/Keras · pandas · NumPy

## Deployment

The project includes a Dockerfile and a Google Cloud Run deployment script. The disease model and TensorFlow need more memory than many free hosts provide. Cloud Run can scale to zero and may fit within its free usage allowance, but requires a Google Cloud billing account; check current pricing before deployment.

## Notes

- The full current project archive and local-running guide are in the [Google Drive folder](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing). The model files are large, so the archive is used instead of GitHub for the complete bundle.
- Model artifact compatibility depends on the Python and ML-library versions used when they were trained. If a prediction fails, check the model and package versions.
- Weather uses Open-Meteo; live headlines use Google News RSS. These services require an internet connection.
- AgriIndia provides decision-support information. Confirm treatments and crop-health decisions with a qualified local agricultural expert, and confirm current prices and programme details at their official sources.
