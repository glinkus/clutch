# The Clutch

The Clutch is a competitive matchmaking platform for car enthusiasts. It allows users to register their vehicles, find nearby opponents using real-world distance data, and climb a global leaderboard through a custom-built ranking system.

## Key Features

* **Automated Car Classification:** Groups vehicles into competitive classes (1-4) based on their power-to-weight ratio.
* **Distance-Based Matchmaking:** Integrates **Google Maps API** to calculate travel distances between users for local meetups.
* **Competitive Elo System:** A custom ranking algorithm that adjusts user scores based on race outcomes and vehicle specs.
* **Trust & Moderation:** Includes an administrative dashboard for managing race disputes (appeals) and user trust scores.
* **Real-time Alerts:** Uses **SignalR** to provide instant notifications for achievements and match requests.

## Tech Stack

* **Backend:** ASP.NET Core MVC
* **Database:** SQL Server (Entity Framework Core)
* **Real-time:** SignalR
* **APIs:** Google Maps Distance Matrix
* **State Management:** Session-based authentication

## My Contributions

As the project initiator, I established the foundation of the application and developed its core logic:

* **Core Architecture:** Set up the ASP.NET Core MVC framework and designed the relational database schema (Users, Cars, Races, and Achievements).
* **Classification Engine:** Developed the mathematical logic to automatically categorize cars based on performance data.
* **Geospatial Integration:** Implemented the initial integration with the Google Maps API to enable location-aware matchmaking.
* **System Design:** Built the primary controllers and data models that handle the lifecycle of a race from "Challenge" to "Result."
