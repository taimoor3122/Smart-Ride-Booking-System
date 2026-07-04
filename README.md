# Smart Ride Booking System (TravaGo Ride)

A ride booking web application built with Flask, allowing users to request rides, view live fare estimates, and see their pickup location on a map. The project also includes separate signup and login flows for riders and drivers.

![Python](https://img.shields.io/badge/Backend-Python%20Flask-000000)
![Frontend](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJavaScript-orange)
![Status](https://img.shields.io/badge/Status-Early%20Development-yellow)

---

## Table of Contents

1. [About This Project](#about-this-project)
2. [Current Development Stage](#current-development-stage)
3. [Tech Stack](#tech-stack)
4. [Features Implemented So Far](#features-implemented-so-far)
5. [Folder Structure](#folder-structure)
6. [Installation and Setup](#installation-and-setup)
7. [Skills Demonstrated](#skills-demonstrated)
8. [Planned Improvements](#planned-improvements)
9. [License](#license)

---

## About This Project

Smart Ride Booking System, branded in the interface as TravaGo Ride, is a ride hailing style web application. A user can enter a pickup and drop-off location, choose a ride type, see an estimated fare, and confirm a ride. Separate login and signup pages exist for riders and drivers, laying the foundation for a two sided marketplace similar in concept to Uber or Careem.

This repository is part of my personal learning portfolio while I build practical, hands on experience in backend and full stack web development, and while I prepare to apply for web development internships.

---

## Current Development Stage

This project is at an early, actively developed stage, and I want to be transparent about exactly what is and is not working today:

**Working:**
- All pages (home, services, contact, login, signup, ride confirmation) render correctly through Flask routes
- Live location detection using the browser's Geolocation API, with the location name resolved through OpenStreetMap's Nominatim reverse geocoding service
- Fare estimation logic based on ride type, calculated on the frontend
- Ride confirmation flow that passes pickup, drop-off, and ride type between pages

**Not yet connected:**
- Login and signup forms are built in the interface but are not yet wired to backend processing or a database
- Three backend model classes (`User`, `Driver`, `Ride`) are written in `models/` but are not yet imported or used inside `app.py`
- A `database/rides.json` file exists as the planned storage location for ride records, but no read or write logic has been implemented yet
- Fare calculation currently lives only in JavaScript with fixed prices; it is not yet calculated or validated on the backend

I am sharing the project at this stage deliberately, since the next section of this README doubles as my active development roadmap.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript (no frontend framework) |
| Planned Data Storage | JSON file (`database/rides.json`) |
| Location Services | Browser Geolocation API, OpenStreetMap Nominatim (reverse geocoding), Google Maps embed |

---

## Features Implemented So Far

- Home, Services, and Contact pages
- Separate User and Driver login pages
- Separate User and Driver signup pages
- Ride booking form with pickup, drop-off, and ride type selection
- Live "Use my current location" button that detects and fills in the pickup field automatically
- Instant fare estimate based on selected ride type (Bike, Mini Car, Luxury Car, Cargo Delivery, or other)
- Ride confirmation page showing a summary of the booked ride
- Dark mode toggle across the interface

---

## Folder Structure

```
Smart-Ride-Booking-System/
├── app.py                        # Flask application and route definitions
├── requirements.txt               # Python dependencies
├── database/
│   └── rides.json                  # Planned storage for ride records (not yet in use)
├── models/
│   ├── user.py                      # User model (not yet connected to app.py)
│   ├── driver.py                     # Driver model (not yet connected to app.py)
│   └── rider.py                      # Ride model (not yet connected to app.py)
├── static/
│   ├── css/                          # Stylesheets
│   ├── js/
│   │   ├── booking.js                  # Fare estimation and ride confirmation logic
│   │   ├── map.js                       # Geolocation and reverse geocoding logic
│   │   └── darkmode.js                  # Dark mode toggle
│   └── images/                       # Image assets
└── templates/
    ├── index.html                    # Home page
    ├── services.html                  # Services page
    ├── contact.html                    # Contact page
    ├── user_login.html                  # User login page
    ├── user_signup.html                  # User signup page
    ├── driver_login.html                  # Driver login page
    ├── driver_signup.html                  # Driver signup page
    ├── booking_history.html                # Booking history page
    └── ride_confirmed.html                  # Ride confirmation page
```

---

## Installation and Setup

```bash
# 1. Clone the repository
git clone https://github.com/taimoor3122/Smart-Ride-Booking-System.git
cd Smart-Ride-Booking-System

# 2. Create and activate a virtual environment (recommended)
python -m venv venv
venv\Scripts\activate      # on Windows
source venv/bin/activate   # on macOS or Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the application
python app.py

# 5. Open in your browser
http://127.0.0.1:5000
```

---

## Skills Demonstrated

Working on this project has given me hands on practice in:

- Building a multi page web application using Flask's routing system
- Passing data between pages using URL query parameters
- Working with browser APIs, specifically the Geolocation API
- Integrating a third party service (OpenStreetMap Nominatim) for reverse geocoding
- Structuring a Python project with a clear separation between routes, models, static assets, and templates, even before every part is fully wired together
- Planning a data model (`User`, `Driver`, `Ride`) ahead of implementing the storage and logic that will use it

---

## Planned Improvements

- Connect the login and signup forms to real backend routes with proper validation
- Implement read and write logic for `database/rides.json`, or migrate to a proper database such as SQLite or PostgreSQL as the project grows
- Import and use the existing `User`, `Driver`, and `Ride` model classes inside `app.py` instead of leaving them disconnected
- Move fare calculation to the backend so it cannot be manipulated from the browser
- Add session based authentication so logged in users and drivers are remembered across pages
- Add a real driver matching flow, rather than a static confirmation page
- Add form validation and error handling on both the frontend and backend

---

## License

This repository is shared for educational and portfolio purposes. The code is original work and may be referenced with attribution to this repository.
