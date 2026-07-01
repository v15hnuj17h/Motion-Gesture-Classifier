# Real-Time Motion Gesture Classifier Web App

A browser-based Edge AI application that performs real-time motion gesture recognition using smartphone accelerometer data. The application runs a custom **Edge Impulse WebAssembly (WASM)** machine learning model directly in the browser, enabling fast, low-latency, and privacy-friendly gesture classification without requiring a backend server.

## Features

*  Real-time accelerometer data acquisition from mobile devices
*  On-device machine learning inference using Edge Impulse WebAssembly
*  Cross-platform sensor support with multiple fallback mechanisms
*  Live HTML5 Canvas waveform visualization
*  Real-time gesture prediction with confidence scores
*  Modern responsive UI with a futuristic dashboard
*  HTTPS deployment using Firebase Hosting

## Supported Gestures

* Circle
* Wave
* Idle

## Tech Stack

* HTML5
* CSS3
* JavaScript (ES6)
* Edge Impulse
* WebAssembly (WASM)
* HTML5 Canvas
* Generic Sensor API
* DeviceMotion API
* Firebase Hosting

## Project Architecture

```text
public/
├── index.html
├── style.css
├── script.js
├── edge-impulse-standalone.js
└── edge-impulse-standalone.wasm
```

## How It Works

1. The user grants permission to access the device's motion sensors.
2. Accelerometer readings (X, Y, Z) are collected in real time.
3. Sensor data is buffered using a sliding window based on the model's sampling frequency.
4. The buffered data is passed to the Edge Impulse WebAssembly model.
5. The model predicts the current gesture and returns probability scores.
6. The dashboard updates with live waveform data, prediction labels, and confidence indicators.

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/real-time-motion-gesture-classifier.git
```

Navigate to the project directory:

```bash
cd real-time-motion-gesture-classifier
```

Place the exported Edge Impulse model files inside the `public` directory:

* `edge-impulse-standalone.js`
* `edge-impulse-standalone.wasm`

Serve the project using any local web server.

Example using Python:

```bash
python -m http.server
```

or

```bash
npx serve public
```

> **Note:** Motion sensors require HTTPS on most mobile browsers. For full functionality, deploy the application using Firebase Hosting.

## Deployment

Initialize Firebase Hosting:

```bash
firebase init hosting
```

Deploy the application:

```bash
firebase deploy
```

Open the generated HTTPS URL on a mobile device and grant motion sensor permissions when prompted.

## Machine Learning Workflow

* Collected accelerometer data using a smartphone
* Labeled gesture samples (Circle, Wave, Idle)
* Generated spectral features in Edge Impulse
* Trained a neural network classifier
* Exported the optimized WebAssembly model
* Integrated the model into the browser for real-time inference

## Screenshots

Add screenshots of:

* Home Dashboard
* Live Waveform
* Gesture Prediction
* Mobile View

## Future Improvements

* Additional gesture classes
* Gyroscope integration
* Performance analytics
* Prediction history
* Progressive Web App (PWA) support
* Offline caching
* TensorFlow.js model comparison

## Learning Outcomes

This project demonstrates practical experience with:

* Edge AI
* WebAssembly
* Browser Sensor APIs
* Machine Learning Deployment
* Responsive Web Development
* Real-Time Data Visualization
* Firebase Hosting

## Author

**Vishnujith**

B.Tech Student | AI & Web Development Enthusiast

## License

This project is developed for educational purposes as part of an academic assignment.
