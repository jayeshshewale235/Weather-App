# Modern Weather App 🌤️

A beautiful, responsive weather application built with HTML, CSS, and JavaScript. Get real-time weather information for any city or your current location.

## Features

- 🌍 **Search by City**: Get weather for any city worldwide
- 📍 **Current Location**: Use geolocation for local weather
- 🎨 **Modern Design**: Glassmorphism UI with smooth animations
- 📱 **Responsive**: Works perfectly on desktop, tablet, and mobile
- 🌈 **Visual Weather Icons**: Emoji-based weather representations
- 📊 **Comprehensive Data**: Temperature, humidity, wind speed, pressure, and more
- 🎭 **Demo Mode**: Preview different weather conditions

## Technologies Used

- **HTML5**: Semantic structure and accessibility
- **CSS3**: Modern styling with gradients, animations, and responsive design
- **JavaScript ES6+**: Object-oriented programming with async/await
- **OpenWeatherMap API**: Real-time weather data (API key required)

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/weather-app.git
cd weather-app
```

### 2. Get an API Key
1. Sign up at [OpenWeatherMap](https://openweathermap.org/api)
2. Get your free API key
3. Replace `YOUR_API_KEY_HERE` in `index.html` with your actual API key

### 3. Run the Application
Simply open `index.html` in your web browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

## Configuration

### API Setup
Replace the placeholder API key in `index.html`:

```javascript
this.apiKey = 'your-actual-api-key-here';
```

## Project Structure

```
weather-app/
├── index.html          # Main application file
├── README.md           # Project documentation  
├── LICENSE             # MIT License
├── .gitignore          # Git ignore rules
├── assets/
│   └── screenshots/    # App screenshots
└── docs/
    └── SETUP.md        # Detailed setup guide
```

## Browser Support

- Chrome (recommended)
- Firefox  
- Safari
- Edge
- Mobile browsers

## Features in Detail

### Weather Display
- Current temperature with "feels like" temperature
- Weather description and appropriate emoji icon
- Humidity percentage
- Wind speed in m/s
- Atmospheric pressure in hPa

### User Experience
- Smooth loading animations
- Hover effects on interactive elements
- Error handling for network issues
- Geolocation support with fallback
- Responsive design for all devices

## Demo Mode

The app includes demo buttons to showcase different weather conditions:
- ☀️ Clear weather (Mumbai)
- 🌧️ Rainy weather (London)
- ☁️ Cloudy weather (Seattle)  
- ❄️ Snowy weather (Moscow)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Weather data provided by [OpenWeatherMap](https://openweathermap.org/)
- Icons and emojis from system emoji fonts
- Inspiration from modern weather app designs

## Support

If you encounter any issues or have questions, please [open an issue](https://github.com/yourusername/weather-app/issues) on GitHub.

---

⭐ Star this repository if you found it helpful!