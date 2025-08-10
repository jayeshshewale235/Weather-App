# Setup Guide

## Prerequisites
- A modern web browser
- Internet connection
- Text editor (VS Code, Sublime Text, etc.)

## Getting Started

### Step 1: Download the Project
1. Download or clone this repository
2. Extract the files to your desired location

### Step 2: Get Weather API Key
1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to "API Keys" in your account dashboard
4. Copy your API key

### Step 3: Configure the App
1. Open `index.html` in your text editor
2. Find the line: `this.apiKey = 'YOUR_API_KEY_HERE';`
3. Replace `YOUR_API_KEY_HERE` with your actual API key
4. Save the file

### Step 4: Test the Application
1. Open `index.html` in your web browser
2. The app should load with demo weather data
3. Try searching for a city to test the API integration

## Troubleshooting

### Common Issues

**API Key Not Working**
- Ensure your API key is correctly pasted
- Check that your OpenWeatherMap account is activated
- Verify the API key has proper permissions

**Geolocation Not Working**
- Ensure you're using HTTPS (required for geolocation)
- Check browser permissions for location access
- Test on a local server instead of file:// protocol

**CORS Errors**
- Use a local development server instead of opening the file directly
- Try using Python's built-in server: `python -m http.server 8000`

## Development Server Options

### Python
```bash
python -m http.server 8000
# Access at http://localhost:8000
```

### Node.js
```bash
npx serve .
# Follow the provided URL
```

### PHP
```bash
php -S localhost:8000
# Access at http://localhost:8000
```

## Customization Tips

### Changing Colors
Modify the gradient in the CSS:
```css
background: linear-gradient(135deg, #your-color1 0%, #your-color2 100%);
```

### Adding New Weather Icons
Update the `iconMap` object in the JavaScript:
```javascript
const iconMap = {
    'Clear': '☀️',
    'YourWeatherType': '🌈'
};
```

### Modifying Demo Data
Edit the `demoConditions` object to change demo weather:
```javascript
const demoConditions = {
    clear: {
        name: 'Your City',
        main: { temp: 25, feels_like: 27, humidity: 60, pressure: 1015 },
        // ... other properties
    }
};
```