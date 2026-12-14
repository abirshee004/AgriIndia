# AgriIndia

**Smart agriculture tools for Indian farmers — rebuilt as a full-stack web app.**

The current AgriIndia website uses a responsive frontend and a Python FastAPI backend. The backend runs the crop, leaf-disease, and market-price models and powers the weather and agriculture news tools.

## Download the latest version

[**Download AgriIndia-Portable.zip (about 158 MB)**](https://drive.google.com/file/d/1mZRrfaC9aNB11c9rEOo6Qj-zferOztg1/view?usp=sharing) · [Open the AgriIndia Drive folder](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing)

The portable ZIP includes the FastAPI website, models, dataset, assets, and Windows launcher. It excludes the developer's virtual environment, so each person creates their own on their PC. The older Streamlit files currently visible in this GitHub repository are the previous version; use the portable ZIP for the new site.

## Run it on your Windows PC

1. Install **64-bit Python 3.10**.
2. Download and extract **AgriIndia-Portable.zip**.
3. Double-click **`start.bat`** in the extracted AgriIndia folder. On first run, it creates a virtual environment and installs the required packages. This is a large download because TensorFlow is included.
4. Open the exact local URL printed in the terminal. It is usually http://127.0.0.1:8765. Keep the terminal open while you use the site.

Every downloader runs the app on their own computer. The 127.0.0.1 address is local to that computer and does not connect back to the author's computer. Weather and live news need an internet connection; crop, disease, and price model use also requires the packages to finish installing.

### If the port is already in use

The portable launch script first reuses an AgriIndia server already running on port 8765. If a different application owns that port, it selects a free port between 8766 and 8814 and prints the URL to open. If an older server window is still open, stop it with **Ctrl+C** before restarting.

## Website pages

- **Overview:** project introduction, agriculture information, and video.
- **Crop advisor:** crop suggestions based on soil and climate readings.
- **Plant health:** leaf-photo screening with the CNN image model.
- **Weather:** current conditions and a seven-day forecast for Indian locations.
- **Market outlook:** model-based price estimates using project market data.
- **Farm store:** farming products and shopping links.
- **Agriculture journal:** stories and recent India agriculture headlines.
- **Farming by state:** crop and farming information for Indian states.
- **Farmer Market Connect:** selling guidance, market links, and a profit calculator.
- **About and team:** project background and Abir's profile.

## Screenshots of the new website

| Overview | Crop advisor |
|:--|:--|
| ![AgriIndia overview](https://github.com/user-attachments/assets/bc304a11-cc31-4c17-b1ed-1db9e708eb21) | ![AgriIndia crop advisor](https://github.com/user-attachments/assets/4a337990-652e-4a97-af9b-d797693cc1cc) |
| Weather | Market outlook |
| ![AgriIndia weather page](https://github.com/user-attachments/assets/ed2f0432-e378-440c-97dd-cdf0b5403b10) | ![AgriIndia market outlook](https://github.com/user-attachments/assets/2f32157e-ba92-440c-82f2-2e48f9f348af) |
| Farm store | Agriculture journal |
| ![AgriIndia farm store](https://github.com/user-attachments/assets/5af56d34-8697-4ee8-9139-8328b71c562c) | ![AgriIndia agriculture journal](https://github.com/user-attachments/assets/7eacb1ab-8205-436d-9554-0dd413a8d6f0) |
| Farming by state | Farmer Market Connect |
| ![AgriIndia farming by state](https://github.com/user-attachments/assets/f72a98f5-f744-4e0f-bce6-092dc866ad90) | ![AgriIndia Farmer Market Connect](https://github.com/user-attachments/assets/33f89cba-8cd2-491e-a163-a7bbb7708e73) |
| About and team | |
| ![AgriIndia about and team](https://github.com/user-attachments/assets/a662281a-ae50-4c6e-8069-3537c1046ee2) | |

## API and technology

FastAPI serves the site and API. Open `/docs` on the local site for its interactive API reference. Main routes include `/api/health`, `/api/crop/recommend`, `/api/disease/detect`, `/api/weather`, `/api/news`, and `/api/market/predict`.

Python 3.10 · FastAPI · Uvicorn · HTML · CSS · JavaScript · scikit-learn · LightGBM · XGBoost · TensorFlow/Keras · pandas · NumPy

## Deployment

The project includes a Dockerfile and a Google Cloud Run deployment script. TensorFlow and the disease model need more memory than many free web hosts provide. Cloud Run can scale to zero and may fit within its free allowance, but it requires a Google Cloud billing account; check current pricing before deploying.

## Notes

- Model files must be compatible with the installed Python and ML-library versions. A successful site launch does not by itself confirm that every model can load.
- Weather uses Open-Meteo and live headlines use Google News RSS.
- AgriIndia provides decision-support information. Confirm crop-health/treatment choices with a qualified local expert and check prices and government programme details with their official sources.
