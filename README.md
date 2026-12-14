# AgriIndia

**An agriculture support project for Indian farmers**, bringing crop tools, market information and practical farming resources into one place.

[![Open AgriIndia on Streamlit](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://agriindia.streamlit.app/) [![Project files](https://img.shields.io/badge/Project%20files-Google%20Drive-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing)

## About

AgriIndia is a student-built smart agriculture project. It brings together an educational home page, crop model tools, a farming product store, agriculture articles, state crop information, and a Farmer Market Connect resource hub.

The public demo is hosted on Streamlit Community Cloud. Free apps may sleep after inactivity, so the first visit can take a little time to wake up.

## Project folder and guide

The shared Google Drive folder contains the project ZIP and the startup/local-running guide:

**[Open the AgriIndia project files and guide](https://drive.google.com/drive/folders/1gNl2VGN-7098Ux2hZZct9VsMpq9Qv97N?usp=sharing)**

The ZIP is large, so the Drive folder is also the easiest place to access the complete project bundle and its model files.

## Features

- **Home:** project overview, agriculture video, and learning information.
- **Crop models:** crop recommendation uses soil and climate inputs such as N, P, K, pH, rainfall, and temperature. Model pages depend on compatible model files and Python package versions.
- **Farm Store:** farming tools with product details and shopping links.
- **Agriculture Journal:** articles and information about farming, climate, and farmer resources.
- **Farming by States:** visual state cards and representative crops.
- **Farmer Market Connect:** selling guidance, official agriculture platforms, FPO and export resources, a profit calculator, videos, and helpline information.

> **Version note:** The screenshots below show the public Streamlit demo. The expanded project archive and startup guide are linked above. Model loading can depend on the Python and ML-library versions used by the hosting environment.

## Website screenshots

### Home and project overview

<p align="center"><img src="https://github.com/user-attachments/assets/7117f45a-79f7-47fc-b1b4-1efa47e0a7ad" alt="AgriIndia home page with agriculture introduction and video" width="900"></p>

### Farm Store

<p align="center"><img src="https://github.com/user-attachments/assets/b96f2483-de49-478c-a624-ca196db42c93" alt="AgriIndia Farm Store product listing" width="900"></p>

### Agriculture Journal

<p align="center"><img src="https://github.com/user-attachments/assets/34324c38-2ff3-4b16-8768-20a9bc8a6e84" alt="AgriIndia agriculture journal articles" width="900"></p>

### Farming by States

<p align="center"><img src="https://github.com/user-attachments/assets/fe9efe23-4d90-447d-8c27-1da728e9a45b" alt="AgriIndia state farming cards" width="900"></p>

### Farmer Market Connect

<p align="center"><img src="https://github.com/user-attachments/assets/04ee717e-9d3e-4741-8bf4-c34ed6f0fde3" alt="AgriIndia Farmer Market Connect page" width="900"></p>

## Run the Streamlit version locally

1. Clone this repository and open its folder:

   ```bash
   git clone https://github.com/abirshee004/AgriIndia.git
   cd AgriIndia
   ```

2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start the app:

   ```bash
   streamlit run app.py
   ```

4. Open the local address printed in the terminal, usually http://localhost:8501.

Python 3.10 is recommended for the model files. If a model fails to load, check that the model artifacts and the scikit-learn/LightGBM versions match the versions used to train them.

## Project details

- **Name:** AgriIndia
- **Domain:** Artificial intelligence and agriculture
- **Project type:** Final-year academic project
- **Institute:** B.P. Poddar Institute of Management and Technology, Kolkata, India
- **Core stack:** Python, Streamlit, scikit-learn/LightGBM, pandas, NumPy, and Joblib

## Notes

AgriIndia provides decision-support information. Farmers should consider local conditions and consult qualified agricultural experts for crop-health or treatment decisions. Market prices and product listings can change; confirm details with the linked source before acting.
