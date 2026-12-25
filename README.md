# Vehicle Fuel Efficiency Predictor

An interactive Streamlit web application that predicts vehicle fuel efficiency in MPG (Miles Per Gallon) using a pre-trained Linear Regression model (`fuel_efficiency_model.pkl`).

## Repository Structure
- `App.py` — Streamlit web app with interactive sliders that loads the trained model with `joblib` and displays the estimated MPG.
- `fuel_efficiency_model.pkl` — Serialized Linear Regression model (689 Bytes).
- `requirements.txt` — Python dependencies.

## Input Features
The app accepts 7 numeric inputs via sliders:
- **Cylinders** — `3–8` (default `4`)
- **Displacement** — `50.0–500.0` (default `150.0`)
- **Horsepower** — `40.0–250.0` (default `100.0`)
- **Weight** — `1500.0–5000.0` (default `2500.0`)
- **Acceleration** — `8.0–25.0` (default `15.0`)
- **Model Year** — `70–82` (default `76`)
- **Origin** — `1` (USA), `2` (Europe), `3` (Japan)

## How to Run

1. Clone the repository:

        git clone https://github.com/Cs-Shivamj9619/fuel-efficiency-model-.git
        cd fuel-efficiency-model-

2. Install dependencies:

        pip install -r requirements.txt

3. Launch the Streamlit app:

        streamlit run App.py

## Tech Stack
Python • Streamlit • scikit-learn • pandas • NumPy • joblib
