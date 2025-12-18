# AVANI
AVANI is a platform designed to help farmers with smart, personalized recommendations for better crop management and agricultural solutions.
Avani: AI-Powered Crop Recommendation System
Avani is a machine learning project designed to help farmers and agricultural enthusiasts identify the most suitable crops to grow based on specific environmental parameters. By analyzing soil data and weather conditions, the model provides accurate recommendations to maximize agricultural yield.

🚀 Features

. Data-Driven Insights: Uses a dataset containing Nitrogen, Phosphorous, Potassium, and weather data.

. Machine Learning Model: Includes a training script (training_model.py) that processes agricultural data to build a predictive model.

. Flask Web Interface: A user-friendly web application for real-time predictions.

. Clean & Scalable: Organized folder structure for static assets and HTML templates.

🛠️ Tech Stack
. Language: Python 3.x

. Libraries: Pandas, Scikit-learn, NumPy

. Web Framework: Flask

. Frontend: HTML5, CSS3

⚙️ Installation & Setup
. Clone the repository:
git clone https://github.com/mydemonicarc/AVANI.git
cd AVANI

. Install Dependencies:
pip install -r requirements.txt

. Train the Model:
python training_model.py

. Run the App:
python app.py

📊 How it Works
The model takes 7 key inputs:

N, P, K: Soil nutrient content (Nitrogen, Phosphorous, Potassium).

Temperature: Ambient temperature in °C.

Humidity: Relative humidity in %.

pH: Soil acidity/alkalinity level.

Rainfall: Average rainfall in mm.

Based on these, the model suggests the best crop (e.g., Rice, Maize, Jute, etc.).
