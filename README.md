# python-project
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather Forecast App</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        :root {
            --primary: #3b82f6;
            --secondary: #60a5fa;
            --dark: #1e3a8a;
            --light: #e0f2fe;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f0f9ff 0%, #dbeafe 100%);
            min-height: 100vh;
        }
        
        .weather-card {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }
        
        .weather-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        
        .weather-icon {
            filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.2));
        }
        
        .unit-toggle {
            position: relative;
            display: inline-block;
            width: 60px;
            height: 30px;
        }
        
        .unit-toggle input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #ccc;
            transition: .4s;
            border-radius: 34px;
        }
        
        .slider:before {
            position: absolute;
            content: "";
            height: 22px;
            width: 22px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }
        
        input:checked + .slider {
            background-color: #3b82f6;
        }
        
        input:focus + .slider {
            box-shadow: 0 0 1px #3b82f6;
        }
        
        input:checked + .slider:before {
            transform: translateX(30px);
        }
        
        .slider:after {
            content: "°F";
            color: white;
            display: block;
            position: absolute;
            transform: translate(-50%, -50%);
            top: 50%;
            left: 25%;
            font-size: 10px;
            font-weight: bold;
        }
        
        input:checked + .slider:after {
            content: "°C";
            left: 75%;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .loading {
            animation: pulse 1.5s infinite;
        }
    </style>
</head>
<body class="min-h-screen p-4 md:p-8">
    <div class="max-w-6xl mx-auto">
        <header class="mb-8 text-center">
            <h1 class="text-3xl md:text-4xl font-bold text-blue-800 mb-2">Weather Forecast</h1>
            <p class="text-blue-600">Check current weather conditions and 5-day forecast</p>
        </header>
        
        <div class="mb-8 flex flex-col md:flex-row gap-4 items-center justify-between">
            <div class="w-full md:w-1/2">
                <div class="relative">
                    <input type="text" id="location-input" placeholder="Enter city name..." 
                           class="w-full p-4 rounded-lg border border-blue-200 focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <button id="search-btn" class="absolute right-2 top-1/2 transform -translate-y-1/2 bg-blue-500 text-white p-2 rounded-lg hover:bg-blue-600 transition">
                        <i class="fas fa-search"></i>
                    </button>
                </div>
                <p id="location-error" class="text-red-500 text-sm mt-1 hidden">Please enter a valid location</p>
            </div>
            
            <div class="flex items-center gap-2">
                <span class="text-blue-800 font-medium">°F</span>
                <label class="unit-toggle">
                    <input type="checkbox" id="unit-toggle">
                    <span class="slider"></span>
                </label>
                <span class="text-blue-800 font-medium">°C</span>
            </div>
        </div>
        
        <div id="current-weather" class="bg-white bg-opacity-90 rounded-xl shadow-lg p-6 mb-8 hidden animate-fade-in">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="flex items-center mb-4 md:mb-0">
                    <div class="weather-icon mr-4" id="current-icon">
                        <img src="https://placehold.co/100x100" alt="Weather condition icon showing sunny with clear blue sky" 
                             class="w-20 h-20" id="current-weather-icon">
                    </div>
                    <div>
                        <h2 class="text-2xl font-bold text-blue-800" id="current-location">--</h2>
                        <p class="text-blue-600" id="current-date">--</p>
                        <p class="text-gray-500 capitalize" id="current-description">--</p>
                    </div>
                </div>
                
                <div class="text-center md:text-right">
                    <p class="text-5xl font-bold text-blue-800 mb-1" id="current-temp">--</p>
                    <div class="flex justify-center md:justify-end gap-4">
                        <div>
                            <p class="text-blue-600">Feels like</p>
                            <p class="font-medium" id="current-feels-like">--</p>
                        </div>
                        <div>
                            <p class="text-blue-600">Humidity</p>
                            <p class="font-medium" id="current-humidity">--</p>
                        </div>
                        <div>
                            <p class="text-blue-600">Wind</p>
                            <p class="font-medium" id="current-wind">--</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
        <div id="forecast" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4 mb-8">
            <!-- Forecast cards will be added here by JavaScript -->
        </div>
        
        <div id="chart-container" class="mt-8 mb-8 hidden">
            <h2 class="text-xl font-bold text-blue-800 mb-4">Temperature Trend</h2>
            <div class="bg-white bg-opacity-90 rounded-xl shadow-lg p-6">
                <canvas id="temperature-chart" height="300"></canvas>
            </div>
        </div>
        
        <div id="loading" class="text-center py-8">
            <div class="inline-block p-4 bg-blue-100 rounded-full loading">
                <i class="fas fa-cloud text-blue-500 text-4xl"></i>
            </div>
            <p class="mt-4 text-blue-700">Loading weather data...</p>
        </div>
        
        <footer class="text-center text-blue-600 mt-8 text-sm">
            <p>Data provided by OpenWeatherMap API</p>
        </footer>
    </div>
    
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // API key - in a real app, this would be securely stored
            const API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY'; // Replace with your actual API key
            
            // DOM elements
            const locationInput = document.getElementById('location-input');
            const searchBtn = document.getElementById('search-btn');
            const unitToggle = document.getElementById('unit-toggle');
            const currentWeather = document.getElementById('current-weather');
            const forecastContainer = document.getElementById('forecast');
            const loading = document.getElementById('loading');
            const chartContainer = document.getElementById('chart-container');
            const locationError = document.getElementById('location-error');
            
            let weatherData = null;
            let isCelsius = false;
            
            // Initialize with a default location
            fetchWeather('London');
            
            // Event listeners
            searchBtn.addEventListener('click', handleSearch);
            locationInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') handleSearch();
            });
            
            unitToggle.addEventListener('change', function() {
                isCelsius = !isCelsius;
                updateDisplay();
            });
            
            function handleSearch() {
                const location = locationInput.value.trim();
                if (location) {
                    locationError.classList.add('hidden');
                    fetchWeather(location);
                } else {
                    locationError.classList.remove('hidden');
                }
            }
            
            function fetchWeather(location) {
                loading.classList.remove('hidden');
                currentWeather.classList.add('hidden');
                forecastContainer.innerHTML = '';
                chartContainer.classList.add('hidden');
                
                const unit = isCelsius ? 'metric' : 'imperial';
                
                // Fetch current weather
                fetch(`https://api.openweathermap.org/data/2.5/weather?q=${location}&units=${unit}&appid=${API_KEY}`)
                    .then(response => {
                        if (!response.ok) {
                            throw new Error('Location not found');
                        }
                        return response.json();
                    })
                    .then(currentData => {
                        // Fetch forecast data
                        return Promise.all([
                            Promise.resolve(currentData),
                            fetch(`https://api.openweathermap.org/data/2.5/forecast?q=${location}&units=${unit}&appid=${API_KEY}`)
                                .then(response => response.json())
                        ]);
                    })
                    .then(([currentData, forecastData]) => {
                        weatherData = {
                            current: currentData,
                            forecast: forecastData
                        };
                        updateDisplay();
                        loading.classList.add('hidden');
                        currentWeather.classList.remove('hidden');
                        chartContainer.classList.remove('hidden');
                    })
                    .catch(error => {
                        console.error('Error fetching weather data:', error);
                        alert('Error fetching weather data. Please try another location.');
                        loading.classList.add('hidden');
                    });
            }
            
            function updateDisplay() {
                if (!weatherData) return;
                
                // Update current weather
                const current = weatherData.current;
                document.getElementById('current-location').textContent = `${current.name}, ${current.sys.country || ''}`;
                document.getElementById('current-date').textContent = new Date(current.dt * 1000).toLocaleDateString('en-US', {
                    weekday: 'long',
                    year: 'numeric',
                    month: 'long',
                    day: 'numeric'
                });
                
                const weatherCondition = current.weather[0].main.toLowerCase();
                document.getElementById('current-description').textContent = current.weather[0].description;
                document.getElementById('current-temp').textContent = `${Math.round(current.main.temp)}°${isCelsius ? 'C' : 'F'}`;
                document.getElementById('current-feels-like').textContent = `${Math.round(current.main.feels_like)}°${isCelsius ? 'C' : 'F'}`;
                document.getElementById('current-humidity').textContent = `${current.main.humidity}%`;
                document.getElementById('current-wind').textContent = `${Math.round(current.wind.speed)} ${isCelsius ? 'm/s' : 'mph'}`;
                
                // Update icon based on weather condition
                let icon = 'fa-sun';
                switch(weatherCondition) {
                    case 'clouds':
                        icon = 'fa-cloud';
                        break;
                    case 'rain':
                        icon = 'fa-cloud-rain';
                        break;
                    case 'snow':
                        icon = 'fa-snowflake';
                        break;
                    case 'thunderstorm':
                        icon = 'fa-bolt';
                        break;
                    case 'drizzle':
                        icon = 'fa-cloud-rain';
                        break;
                    default:
                        icon = 'fa-sun';
                }
                
                document.getElementById('current-weather-icon').src = `https://placehold.co/100x100?text=${current.weather[0].main}`;
                document.getElementById('current-weather-icon').alt = `Weather icon showing ${current.weather[0].description}`;
                
                // Update forecast
                forecastContainer.innerHTML = '';
                const dailyForecasts = processForecastData(weatherData.forecast.list);
                
                dailyForecasts.forEach(day => {
                    const forecastCard = document.createElement('div');
                    forecastCard.className = 'weather-card bg-white bg-opacity-90 rounded-xl shadow-md p-4 text-center hover:shadow-lg transition';
                    
                    const forecastDate = new Date(day.date * 1000).toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' });
                    
                    let forecastIcon = 'fa-sun';
                    switch(day.weather[0].main.toLowerCase()) {
                        case 'clouds':
                            forecastIcon = 'fa-cloud';
                            break;
                        case 'rain':
                            forecastIcon = 'fa-cloud-rain';
                            break;
                        case 'snow':
                            forecastIcon = 'fa-snowflake';
                            break;
                        case 'thunderstorm':
                            forecastIcon = 'fa-bolt';
                            break;
                        case 'drizzle':
                            forecastIcon = 'fa-cloud-rain';
                            break;
                        default:
                            forecastIcon = 'fa-sun';
                    }
                    
                    forecastCard.innerHTML = `
                        <h3 class="font-bold text-blue-800 mb-2">${forecastDate}</h3>
                        <div class="weather-icon mb-2">
                            <img src="https://placehold.co/100x100?text=${day.weather[0].main}" 
                                 alt="Weather icon for ${forecastDate} showing ${day.weather[0].description}" 
                                 class="mx-auto w-16 h-16">
                        </div>
                        <p class="text-sm capitalize mb-2 text-gray-600">${day.weather[0].description}</p>
                        <div class="flex justify-center gap-4">
                            <div>
                                <p class="text-sm text-blue-600">High</p>
                                <p class="font-medium">${Math.round(day.temp_max)}°${isCelsius ? 'C' : 'F'}</p>
                            </div>
                            <div>
                                <p class="text-sm text-blue-600">Low</p>
                                <p class="font-medium">${Math.round(day.temp_min)}°${isCelsius ? 'C' : 'F'}</p>
                            </div>
                        </div>
                    `;
                    
                    forecastContainer.appendChild(forecastCard);
                });
                
                // Update chart
                updateTemperatureChart(dailyForecasts);
            }
            
            function processForecastData(forecastList) {
                const dailyForecasts = [];
                const days = {};
                
                forecastList.forEach(item => {
                    const date = new Date(item.dt * 1000);
                    const dayKey = date.toLocaleDateString();
                    
                    if (!days[dayKey]) {
                        days[dayKey] = {
                            date: item.dt,
                            temp_max: item.main.temp_max,
                            temp_min: item.main.temp_min,
                            weather: item.weather,
                            temps: []
                        };
                    } else {
                        if (item.main.temp_max > days[dayKey].temp_max) {
                            days[dayKey].temp_max = item.main.temp_max;
                        }
                        if (item.main.temp_min < days[dayKey].temp_min) {
                            days[dayKey].temp_min = item.main.temp_min;
                        }
                    }
                    
                    days[dayKey].temps.push(item.main.temp);
                });
                
                for (const dayKey in days) {
                    dailyForecasts.push(days[dayKey]);
                }
                
                return dailyForecasts.slice(0, 5); // Get 5-day forecast
            }
            
            function updateTemperatureChart(dailyForecasts) {
                const ctx = document.getElementById('temperature-chart').getContext('2d');
                
                // Destroy previous chart if it exists
                if (window.tempChart) {
                    window.tempChart.destroy();
                }
                
                const labels = dailyForecasts.map(day => {
                    return new Date(day.date * 1000).toLocaleDateString('en-US', { weekday: 'short' });
                });
                
                const maxTemps = dailyForecasts.map(day => Math.round(day.temp_max));
                const minTemps = dailyForecasts.map(day => Math.round(day.temp_min));
                
                window.tempChart = new Chart(ctx, {
                    type: 'line',
                    data: {
                        labels: labels,
                        datasets: [
                            {
                                label: 'High',
                                data: maxTemps,
                                borderColor: 'rgb(239, 68, 68)',
                                backgroundColor: 'rgba(239, 68, 68, 0.1)',
                                borderWidth: 2,
                                tension: 0.3,
                                fill: false
                            },
                            {
                                label: 'Low',
                                data: minTemps,
                                borderColor: 'rgb(59, 130, 246)',
                                backgroundColor: 'rgba(59, 130, 246, 0.1)',
                                borderWidth: 2,
                                tension: 0.3,
                                fill: false
                            }
                        ]
                    },
                    options: {
                        responsive: true,
                        plugins: {
                            title: {
                                display: true,
                                text: '5-Day Temperature Forecast',
                                font: {
                                    size: 16
                                }
                            },
                            tooltip: {
                                callbacks: {
                                    label: function(context) {
                                        return `${context.dataset.label}: ${context.raw}°${isCelsius ? 'C' : 'F'}`;
                                    }
                                }
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: false,
                                title: {
                                    display: true,
                                    text: `Temperature (°${isCelsius ? 'C' : 'F'})`
                                }
                            }
                        }
                    }
                });
            }
        });
    </script>
</body>
</html>

