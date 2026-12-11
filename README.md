What it does and how to run it (including "use Live Server", if needed)
 # FASEKLO — Version 1.0

 Live Website:
GitHub Pages: https://asharma0406-arch.github.io/COSC219-FASEKLO/


**Go Beyond the Map!**

FASEKLO (Favourite Secret Location) is a website developed by explorers, for explorers. It allows users to discover new places, save their favourite locations, and return to them whenever they want.
Our goal is to provide a simple and interactive platform where users can organize their favourite destinations and store them digitally.


FASEKLO allows users to:
- Explore users to visit their saved/ secret locations using an interactive map.
- To differentiate between the secret places and saved places it uses different markers.
- Use theri current location to see where they are
- Discover random places from the places already saved in local storage.
- To view the saved and secret plaes including information i.e. name, city, latitude, longitude, category, location.

Features
- **Home:** Discover new places and quick acces for the page.
- **My Map:** Explore saved locations through an interactive map with custom markers displaying information upon click.
- **Create Spot:** Save your current location and add personal information and notes.
- **Saved Places:** View and search your saved locations.
- **Get Directions:** Get the actaul directions using Google Maps.
- **Data Persistence:** Store saved locations using localStorage.
- **Responsive Design:** Support different screen sizes, adjusting for maximun visual comfort.

How to access/Run the website
Option 1:
 Open the following link in your browser:

https://asharma0406-arch.github.io/COSC219-FASEKLO/

Option 2: Run Locally Using Live Server

- Download or clone the FASEKLO project folder.
- Open the project folder in Visual Studio Code.
- Install the Live Server extension if it is not already installed.
- Open index.html.
- Right-click inside the file and select Open with Live Server.
- The website will open in your browser.

***Mandatory***
- An active internet connection is required to load the map and access external services.
- Allow browser location permission to use the current-location feature.
- Geolocation requires a secure context, such as HTTPS or localhost.

***The API used, and any setup a marker needs***
- Leaflet.js: It is used to create and display the interactive map.
- OpenStreetMap: Provides the map tiles and geographical data displayed on the map.
- Nominatim API: Used for location search and converting geographical coordinates into location information.
- Overpass API: Used to retrieve geographical points and places from OpenStreetMap data.
- Browser Geolocation API: Used to access the user's current geographical coordinates with permission.

***Technologies***
- Loacal Storage: Used to store places in the web browser
- HTML: To create the basic structure of the website
- CSS: For syling the webpage.
- Javascript: Used to impliment website functionality and iteractions.
- Google Maps: Used to provide directions to selected locations.

  **A short design note**: 
  Our original idea was to use the Overpass API to display points of interest within a 3 km radius of the user's location. However, during testing, we experienced long response times and sometimes received no response. We decided that this functionality could be applied for a future version, and decide to use another API. We used the Nominatim API together with the Browser Geolocation API to retrieve location information through reverse geocoding. This decision helped us reduce unnecessary complexity and improve the user experience while maintaining the original concept of the website.


 **An accessibility statement**: 
 We considered keyboard accessibility, responsive design, alternative text for images, and visible focus indicators during development. CSS focus-visible styling was implemented to help users identify selected interactive elements, including buttons, navigation links, and map markers.


**An AI statement**: 
AI was used while creating The FASEKLO project. It was used as a learning tool. It helped us in clarifying the scope of the project and the requirements. 

We used AI to get suggestions for CSS styling and improving the user interface. We also discussed whether using the Overpass API was suitable or not, because it sometimes took a long time to respond or did not respond at all. AI helped us understand how the Nominatim API could be used without making the project unnecessarily complicated. The Browser Geolocation API was also explored as a way to access the user's current location.

During implementation, AI helped us troubleshoot errors, understand programming concepts, and debug code when we encountered problems. It was also used to improve the clarity and organization of this README documentation.

The original idea, implementation, testing, and final UI decisions were our responsibility. We reviewed and evaluated AI suggestions based on our project requirements. AI was mainly used to support our learning, clarify ideas, solve problems, and make better technical decisions.


***Developers:***
 - Gian Rosas
 - Anshika Sharma
 Okanagan College — Bachelor of Computer Information Systems
COSC 219 — Client-Side Web Services

 ***A division of work between partners***
 Gian Rosas

- Home page development.
- Create Spot styling and functionality.
- Geolocation and Nominatim API integration.
- Saved Places interface and functionality.
- localStorage implementation.
- Global CSS styling.
- Branding and visual assets (AI help).
- Contributions to My Map development.

Anshika Sharma

- My Map page Structure
- My Map interactivity and information card
- Leaflet map Fucntionality
- Leaflet markers customazing
- My Map responsiveness and keyboard accesability
- Create Spot interface
- Surprise Quick access implementng random place visibility

**Discover. Save. Return.**

© 2026 FASEKLO. All rights reserved. aa dekhi