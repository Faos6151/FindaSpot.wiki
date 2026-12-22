<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Documentation</h1>
<h2>1. Purpose</h2>
<p>This document describes the Web APIs and cloud functions used by the app: endpoints, request methods, data formats and authentication.</p>

<h2>2. API Endpoints</h2>
# | API | Method | Endpoint | Purpose

1 | Maps JavaScript API | GET (script tag) | https://maps.googleapis.com/maps/api/js | Displays the interactive map <br>
2 | Geocoding API (v3) | GET | https://maps.googleapis.com/maps/api/geocode/json | Converts an address to coordinates <br>
3 | OpenWeather Current Weather | GET | https://api.openweathermap.org/data/2.5/weather | Current conditions for a location <br>
4 | OpenWeather 5 Day / 3 Hour Forecast | GET | https://api.openweathermap.org/data/2.5/forecast | Forecast in 3-hour steps

<h3>Recommended practices</h3>
<ul>
<li>Keep keys out of source control.</li>
<li>Restrict each Google key by application (website, mobile app or server IP) and by API.</li>
<li>Use a separate Google key for each app, and delete unused keys.</li>
<li>A key used by the Maps JavaScript API is visible in the browser, so restrict it by HTTP referrer.</li>
<li>Keep the OpenWeather key on the server, for example by calling OpenWeather through a cloud function.</li>
</ul>
<h2>3. References</h2>
<ul>
<li><a href="https://openweathermap.org/api/current.md">OpenWeather Current Weather</a></li>
<li><a href="https://openweathermap.org/forecast5">OpenWeather 5 Day Forecast</a></li>
<li><a href="https://developers.google.com/maps/documentation/geocoding/guides-v3/requests-geocoding">Geocoding requests and responses</a></li>
<li><a href="https://developers.google.com/maps/documentation/javascript/url-params">Load the Maps JavaScript API</a></li>
<li><a href="https://developers.google.com/maps/api-security-best-practices">Google Maps Platform security guidance</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>