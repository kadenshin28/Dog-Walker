# Dog Walker

A mobile-friendly web app that makes daily walks easier for dog owners. Set up a profile for each of your dogs, and the homepage shows live weather, helpful walking tips, walk tracking, and nearby dog park communities.

## Features

- **Dog profiles:** add each dog's name, breed, and picture. Multiple dogs are supported, and the app opens straight to the homepage once a dog has been added.
- **Live weather:** enter your ZIP code and the homepage shows the current temperature and conditions, plus whether it's getting dark, dark, or getting bright, based on sunrise and sunset.
- **Walking tips:** reminders that use your dogs' names, like "bring coat" when it's under 50 degrees and "bring water" when it's over 75.
- **Walk tracker:** a timer and GPS distance tracker (in miles) on each dog's profile page.
- **Dog stats:** the homepage shows total miles walked and total time walked for each dog.
- **Doggy Network:** a sidebar of nearby dog park communities with distances in miles, and a button to find more dog parks in Google Maps.

### Planned

- Messaging system so dog owners can set up playdates
- Live dog park lookup to replace the current communities list

## Tech Stack

- Node.js and Express (backend)
- JavaScript, HTML, and CSS (frontend)
- [Open-Meteo API](https://open-meteo.com/) for weather and sunrise/sunset data (no API key required)
- Browser Geolocation API for GPS walk tracking
- JSON files for community data (`communities.json`)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed

### Installation

```bash
git clone https://github.com/kadenshin28/Dog-Walker.git
cd Dog-Walker
npm install
```

### Run the app

```bash
node server.js
```

Then open the address shown in your terminal (for example, `http://localhost:3000`) in your browser. To use it on your phone, open the same address in your phone's browser while on the same network.

> GPS tracking uses your browser's location permission, so allow location access when prompted.

## How to Use

1. **Setup:** enter your dog's name, breed, and upload a picture. Click **Next**.
2. **Location:** enter your ZIP code to get local weather. You'll be taken to the homepage.
3. **Homepage:** see the weather, tips, and stats, and use the sidebars to open a dog's profile or browse the Doggy Network.
4. **Profile:** start the walk tracker to time your walk and track distance.

## Author

**Kaden Shin**
Computer Science and Software Engineering student at UW Bothell
GitHub: [@kadenshin28](https://github.com/kadenshin28)
