# AZ Moto Route Builder

An interactive, mobile-friendly motorcycle route builder tailored for paved 50–100 mile cruiser rides around **Marana and Tucson, Arizona**.

## Features
- **Local Gems & My Spots:** Browse local favorites with source links, roll a gems-first ride, or pin your own spots (saved in your browser).
- **120 Arizona POIs & 19 Curated Presets:** Filter by Windy Roads, Bars & Saloons, Food & Coffee, Sights, and Chill Spots within a 50, 75, or 100-mile radius (or All AZ).
- **Roll the Dice Ride Generator:** Pick a 30/60/90/120-minute ride with mandatory vibe filters (`Any` / `1` / `2` required stops per selected category).
- **Cruiser Tank Limit & Auto Gas Routing:** Set your tank range (80–260 mi) to automatically route in mapped Arizona gas stations (`⛽`) around 80% of your tank, with a warning when no listed station is in range.
- **Interactive Map & Route Builder:** Tap any map pin or route stop to zoom in and expand full details (hours, rating, vibe, twistiness, and Google Maps link), drop custom pins, reorder stops, or hit **Clear** right on the map.
- **Rider Intel & Alerts:** Active seasonal/surface warnings, Golden Hour finish badge, and Twistiness scoring.
- **Easy Sharing & Export:** Export turn-by-turn links to **Google Maps**, download **GPX 1.1** files, or copy a **Crew Invite** text.

## Privacy
All saved routes, favorites, and ridden checkmarks are stored locally in your own browser (`localStorage`). There is no account or tracking. To draw a route, the coordinates of its stops, including your own pins, are sent to the public OSRM routing service. Map tiles load from ArcGIS, fonts and code libraries load from Google Fonts, Tailwind and unpkg, and Google Maps links contain the stops you export.

## Tech
Single-file HTML/CSS/JS using Leaflet, ArcGIS MapServer tiles, OSRM road-snapping, Tailwind CSS, and Lucide Icons.
