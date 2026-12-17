FISHING CONDITIONS APP - SETUP

Files
- index.html: the app.
- sw.js, manifest.webmanifest, icon-192.png, icon-512.png, apple-touch-icon.png:
  these let your phone install the app and open it with no signal.

Use it on your PC now
1. Unzip the folder.
2. Double-click index.html. It opens in your browser and pulls live data.

Put it online for your phone (free, about 5 minutes)
1. Sign in at github.com. A free account is enough.
2. Click "+" (top right), then "New repository".
3. Name it "fishing". Set it to Public. Click "Create repository".
4. On the new page, click "uploading an existing file".
5. Drag in all 7 files (not the folder). Click "Commit changes".
6. Go to Settings > Pages. Set Source to "Deploy from a branch".
   Set Branch to "main" and "/ (root)". Click Save.
7. Wait 1 to 2 minutes. The app is at:
   https://YOUR-GITHUB-NAME.github.io/fishing/
8. On your iPhone, open that link in Safari.
   Tap Share, then "Add to Home Screen".

Change or add a spot
1. Open index.html in a text editor (Notepad is fine).
2. Find "const SPOTS". Each line is one spot:
   - pred: NOAA station for tide predictions
   - obs: NOAA station for live water level, wind and pressure
   - lat, lon: point for the forecast
   - zone: "bay" or "gulf" (selects the NWS marine forecast)
   - wave: Gulf point for wave height (Gulf spots only)
   - sub: true for NOAA "subordinate" stations, which publish highs and lows only
3. Find station IDs on the map: https://tidesandcurrents.noaa.gov/map/
4. Upload the changed index.html to the same GitHub repository.

Data sources (no keys needed)
- NOAA Tides & Currents: tide predictions, water level, wind, pressure, water temperature.
- Open-Meteo: hourly and 7-day forecast, Gulf waves. Free for personal use.
- National Weather Service Houston/Galveston: alerts and marine forecast.
- Moon and sun times are calculated in the app.

Notes
- Data refreshes every 10 minutes while the app is open.
- With no signal, the app shows the last data it loaded.
- Predicted tides do not include wind. Trust the observed line when they differ.
- Not for navigation.
