# Glim Plus 125

A calm, minimalist new-tab-style homepage inspired by the screenshot shared in the conversation. It keeps the airy layout and quick-access widgets while using original Glim Plus 125 branding.

## Features

- Responsive, centered search homepage with a live clock and date
- Search terms with Google, or open a typed web address
- Favorite website shortcuts, plus custom shortcuts saved in your browser
- Optional local weather lookup by city using the free Open-Meteo APIs
- Quick notes saved locally in your browser
- Voice search where the browser supports speech recognition
- No build step, dependencies, API keys, or server required

## Run locally

Open `index.html` in a browser. For the weather lookup and speech recognition, use a browser that allows network requests and browser speech APIs; weather data is fetched from Open-Meteo. Notes, weather location, and custom shortcuts are stored in that browser's local storage.

## Deploy

This is a static site and can be hosted with GitHub Pages or any static web host. For GitHub Pages, select the `main` branch and `/ (root)` as the publishing source in the repository's Pages settings.

## Privacy

Searches and shortcuts navigate directly to the sites you choose. Notes, weather city, and custom shortcut details remain in local browser storage. A weather request sends the city name to Open-Meteo's geocoding service and coordinates to its forecast service when you set a location.
