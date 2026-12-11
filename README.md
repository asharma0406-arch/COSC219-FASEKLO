# FASEKLO — Version 1.0

**Go Beyond the Map!**

FASEKLO (Favourite Secret Location) is a website developed by explorers, for explorers. It allows users to discover new places, save their favourite locations, and return to them whenever they want.
Our goal is to provide a simple and interactive platform where users can organize their favourite destinations and store them digitally.


## Live Demo
GitHub Pages: https://asharma0406-arch.github.io/COSC219-FASEKLO/

## Features
- **Home:** Discover new places and quick acces for the page.
- **My Map:** Explore saved locations through an interactive map with custom markers displaying information upon click.
- **Create Spot:** Save your current location and add personal information and notes.
- **Saved Places:** View and search your saved locations.
- **Get Directions:** Get the actaul directions using Google Maps.
- **Data Persistence:** Store saved locations using localStorage.
- **Responsive Design:** Support different screen sizes, adjusting for maximun visual comfort.

## How to Run
1. Fork or download the Github repository.
2. Open the project folder in Visual Studio Code.
3. Install the Live Server extension if needed.
4. Open `index.html` using Live Server.
5. Allow location access for Geolocation API.

## Technologies and APIs
- **HTML**
- **CSS**
- **JavaScript**
- **Leaflet.js**
- **OpenStreetMap**
- **Nominatim API**
- **Browser Geolocation API**
- **localStorage**

## Design Note
Our original idea was to use the Overpass API to display points of interest within a 3 km radius of the user's location. However, during testing, we experienced long response times and sometimes received no response. We decided that this functionality could be applied for a future version, and decide to use another API. We used the Nominatim API together with the Browser Geolocation API to retrieve location information through reverse geocoding. This decision helped us reduce unnecessary complexity and improve the user experience while maintaining the original concept of the website.

## Accessibility Statement
We considered keyboard accessibility, responsive design, alternative text for images, and visible focus indicators during development. CSS focus-visible styling was implemented to help users identify selected interactive elements, including buttons, navigation links, and map markers.

## AI Use Declaration
AI was used as a supporting and learning tool throughout the development of FASEKLO. It helped us organize our original idea, clarify concepts, and find practical approaches before starting the coding process.

We used AI to get suggestions on CSS styling, responsive design, and possible improvements to the user interface.

AI help making tecnical decisions regarding the APIs. We discussed whether using the Overpass API was worth it considering its long response times and occasional lack of response. It helped us understand how to use of the Nominatim API without making the project unnecessarily complicated. AI also suggested using the Browser Geolocation API to get the user's current location.

During development, AI give us API information and coding tips whenever we got stuck.

The original idea, implementation, testing, and final UI decisions were our responsibility. We reviewed and evaluated AI suggestions based on our project requirements. AI was mainly used to support our learning, clarify 
ideas, solve problems, and make better technical decisions. 

AI was used to address all this `READMED.md` file, for better clarification and clear understanding of Faseklo.

## Division of Work

### Gian Rosas

- Home page development.
- Create Spot styling and functionality.
- Geolocation and Nominatim API integration.
- Saved Places interface and functionality.
- localStorage implementation.
- Global CSS styling.
- Branding and visual assets (AI help).
- Contributions to My Map development.

### Anshika Sharma

- My Map page Structure
- My Map interactivity and information card
- Leaflet map Fucntionality
- Leaflet markers customazing
- My Map responsiveness and keyboard accesability
- Create Spot interface
- Surprise Quick access implementng random place visibility

## Developers

Gian Rosas & Anshika Sharma

Okanagan College — Bachelor of Computer Information Systems

COSC 219 — Client-Side Web Services

---

**Discover. Save. Return.**

© 2026 FASEKLO. All rights reserved.