Task 2: AI-Driven IoT Concept – Smart Agriculture Simulation System
1. Sensors I Selected for the System

To design my smart agriculture simulation system, I chose several IoT sensors that provide the essential data needed to monitor the farm environment and crop conditions. These include:

Soil Moisture Sensor – I use this to measure the amount of water in the soil for irrigation decisions.

Soil Temperature Sensor – This helps me track soil warmth, which affects seed germination and root growth.

Air Temperature Sensor – I use this to monitor the surrounding temperature that influences plant development.

Humidity Sensor – This gives me data on moisture in the air, which is important for understanding plant transpiration.

Light/PAR Sensor – I use this to measure the intensity of light required for photosynthesis.

Rain Gauge – This records rainfall levels and helps me calculate the water budget.

Wind Speed Sensor – I include this to measure wind conditions, which can affect crop health and moisture loss.

Soil pH Sensor – I use this to track soil acidity, which affects nutrient availability.

Soil Electrical Conductivity (EC) Sensor – This helps me monitor soil salinity and nutrient levels.

NDVI or Multispectral Camera – I use this to capture crop health and vegetation index for yield monitoring.

All these sensors work together to provide a full picture of the farm’s environmental conditions.

2. AI Model I Chose to Predict Crop Yields

For predicting crop yields, I decided to use a Gradient Boosting Regression Model (such as XGBoost or CatBoost). I selected this model because:

It handles a mix of environmental, soil, and crop-related data very well.

It works effectively even when the dataset is small or medium-sized.

It gives explainable results, which helps me understand which factors influence yield the most.

What the Model Uses as Inputs

My model learns from:

Time-series sensor readings such as soil moisture, temperature, rainfall, humidity, PAR, and NDVI.

Static farm data like crop type, soil type, planting date, and fertilizer application.

Derived features, for example:

cumulative rainfall

average soil moisture

growing degree-days

NDVI trends

Model Output

The model predicts the expected crop yield (kg/ha).

Why This Model Works for My System

I chose Gradient Boosting because it captures complex relationships between weather, soil, and crop growth. It is also stable, powerful, and easy to deploy in a real-world farm setup.

3. Data Flow Diagram (How My System Works)
                ┌──────────────────────────┐
                │     IoT Sensors I Use    │
                │ (Moisture, Temp, NDVI,   │
                │ Rainfall, PAR, etc.)     │
                └──────────────┬───────────┘
                               │
                        (Wireless Link)
                               │
                               ▼
                ┌──────────────────────────┐
                │  Edge Device/Gateway     │
                │ - Collects all sensor    │
                │   readings               │
                │ - Cleans and timestamps  │
                └──────────────┬───────────┘
                               │
                         (Uploads Data)
                               │
                               ▼
                ┌──────────────────────────┐
                │    Cloud Data Storage    │
                │ - Stores sensor data     │
                │ - Saves crop metadata    │
                └──────────────┬───────────┘
                               │
                      (Processing Step)
                               │
                               ▼
                ┌──────────────────────────┐
                │  Feature Engineering      │
                │ - Aggregates data        │
                │ - Extracts trends        │
                │ - Creates model features │
                └──────────────┬───────────┘
                               │
                           (AI Model)
                               │
                               ▼
                ┌──────────────────────────┐
                │   Yield Prediction Model  │
                │ - Predicts crop yield     │
                └──────────────┬───────────┘
                               │
                       (Sends Output)
                               │
                               ▼
                ┌──────────────────────────┐
                │   Farmer App/Dashboard    │
                │ - Shows predicted yield   │
                │ - Gives recommendations   │
                │ - Sends alerts            │
                └──────────────────────────┘

Final Summary

In this task, I designed a smart agriculture simulation system that uses IoT sensors to collect real-time field data. I process this data in the cloud and apply a Gradient Boosting AI model to predict crop yields. The output helps farmers (or users of the system) make informed decisions about irrigation, planting, and harvest planning.