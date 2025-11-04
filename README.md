Weather App

A simple and responsive weather application that allows users to check current weather conditions and other climate details for any city around the world.

🚀 Features

🌍 Search weather by city name

📍 Get weather for your current location 

☀️ Display current temperature, weather conditions, location and weather conditions

🌗 Dynamic icons changes based on weather conditions

📱 Responsive design for desktop and mobile devices

🛠️ Tech Stack
Layer	Technology
Frontend	HTML, CSS, JavaScript 
Backend 	OpenWeatherMap API

Deployment	Netlify / Vercel / Render / GitHub Pages
🔧 Installation

Clone the repository

git clone https://github.com/SrajanDongre/WeatherApp.git

cd WeatherApp


Install dependencies

npm install


(or pip install -r requirements.txt if using Python)

Set up API key

Get a free API key from OpenWeatherMap

Create a .env file in the project root and add:

REACT_APP_WEATHER_API_KEY=your_api_key_here


(Adjust the variable name if not using React.)

Run the app

npm start


The app should open in your browser at http://localhost:5500.

🧠 How It Works

The user enters a city name or allows location access.

The app sends a request to the OpenWeatherMap API.

The API returns real-time weather data in JSON format.

The UI updates dynamically to show weather information and icons.

📦 Deployment

To deploy the app:

npm run build


Upload the build folder to any static hosting provider (e.g., Netlify, Vercel, GitHub Pages).

🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to fork this repository and open a pull request.

💡 Future Improvements

Add hourly forecasts

Support for multiple languages and units (°C / °F)

Dark mode

Weather alerts and notifications