import streamlit as st
import pandas as pd
import numpy as np
import pickle
import time

# ---------------- PAGE CONFIG ----------------
st.set_page_config(
    page_title="Air Traffic Prediction",
    page_icon="✈️",
    layout="wide"
)

# ---------------- CUSTOM CSS ----------------
st.markdown("""
<style>

.stApp {
    background-color: #0B1E2D;
    color: white;
}

h1, h2, h3 {
    color: #4FC3F7;
}

div.stButton > button {
    background-color: #0288D1;
    color: white;
    border-radius: 10px;
    height: 50px;
    width: 100%;
    font-size: 18px;
}

.sidebar .sidebar-content {
    background-color: #102A43;
}

</style>
""", unsafe_allow_html=True)

# ---------------- LOAD MODEL ----------------
# model = pickle.load(open("model.pkl", "rb"))

# ---------------- SIDEBAR ----------------
st.sidebar.title("✈️ Air Navigation")

page = st.sidebar.radio(
    "Go To",
    ["Prediction", "Analytics", "About"]
)

# ---------------- HOME PAGE ----------------
if page == "Prediction":

    st.title("✈️ Air Traffic Prediction System")

    st.write("Predict flight delays using Machine Learning")

    col1, col2 = st.columns(2)

    # -------- LEFT COLUMN --------
    with col1:

        st.subheader("Flight Information")

        airline = st.selectbox(
            "Select Airline",
            ["Air India", "IndiGo", "SpiceJet", "Vistara"]
        )

        source = st.selectbox(
            "Departure Airport",
            ["Delhi", "Mumbai", "Bangalore", "Chennai"]
        )

        destination = st.selectbox(
            "Arrival Airport",
            ["Kolkata", "Hyderabad", "Pune", "Jaipur"]
        )

        aircraft = st.selectbox(
            "Aircraft Type",
            ["Boeing 737", "Airbus A320", "Boeing 777"]
        )

        distance = st.slider(
            "Flight Distance (km)",
            100,
            5000,
            1200
        )

    # -------- RIGHT COLUMN --------
    with col2:

        st.subheader("Environmental Factors")

        weather = st.selectbox(
            "Weather Condition",
            ["Clear", "Rain", "Fog", "Storm"]
        )

        traffic = st.slider(
            "Air Traffic Density",
            0,
            100,
            60
        )

        visibility = st.slider(
            "Visibility",
            0,
            10,
            7
        )

        wind_speed = st.slider(
            "Wind Speed",
            0,
            150,
            40
        )

        departure_hour = st.slider(
            "Departure Hour",
            0,
            23,
            10
        )

    st.markdown("---")

    # ---------------- PREDICTION BUTTON ----------------
    if st.button("Predict Flight Delay"):

        progress = st.progress(0)

        for i in range(100):
            time.sleep(0.01)
            progress.progress(i + 1)

        # Dummy Prediction Logic
        delay = (
            traffic * 0.3 +
            wind_speed * 0.2 +
            (10 - visibility) * 5
        )

        # ---------------- RESULT ----------------
        st.success(f"Predicted Delay: {delay:.2f} Minutes")

        # ---------------- STATUS ----------------
        if delay < 20:
            st.info("🟢 Flight Status: ON TIME")
        elif delay < 40:
            st.warning("🟡 Flight Status: MODERATE DELAY")
        else:
            st.error("🔴 Flight Status: HIGH DELAY")

        # ---------------- METRICS ----------------
        col1, col2, col3 = st.columns(3)

        col1.metric("Traffic Density", f"{traffic}%")
        col2.metric("Wind Speed", f"{wind_speed} km/h")
        col3.metric("Visibility", visibility)

        # ---------------- CHART ----------------
        chart_data = pd.DataFrame({
            "Factors": [
                "Traffic",
                "Wind",
                "Visibility"
            ],
            "Impact": [
                traffic,
                wind_speed,
                100 - visibility * 10
            ]
        })

        st.subheader("Delay Factors Analysis")

        st.bar_chart(
            chart_data.set_index("Factors")
        )

        # ---------------- MAP ----------------
        st.subheader("Flight Route Map")

        map_data = pd.DataFrame({
            'lat': [28.6139, 22.5726],
            'lon': [77.2090, 88.3639]
        })

        st.map(map_data)

# ---------------- ANALYTICS PAGE ----------------
elif page == "Analytics":

    st.title("📊 Air Traffic Analytics")

    data = pd.DataFrame({
        "Day": ["Mon", "Tue", "Wed", "Thu", "Fri"],
        "Flights": [120, 150, 170, 140, 200]
    })

    st.line_chart(data.set_index("Day"))

    st.write("Weekly Air Traffic Overview")

# ---------------- ABOUT PAGE ----------------
elif page == "About":

    st.title("ℹ️ About Project")

    st.write("""
    This project predicts air traffic delays using Machine Learning.

    Features:
    - Flight delay prediction
    - Traffic analysis
    - Weather impact detection
    - Airport congestion analysis
    """)

    st.image(
        "https://images.unsplash.com/photo-1436491865332-7a61a109cc05",
        use_container_width=True
    )
