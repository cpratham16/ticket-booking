# Ticket Booking System 🧳

A console-based train ticket-booking application built in Java 8 and Gradle.  
It supports signup/login, train search, seat selection and booking/cancellation.

## Features

- User signup and login  
- Fetching current bookings for a user  
- Searching trains by source & destination  
- Displaying available seats for a selected train  
- Booking a seat (row & column)  
- Basic cancellation workflow (to be implemented / extended)  
- Uses Java 8 streams/features for collections & data handling  
- Built with Gradle for dependency management & build automation  

## Architecture & Technologies

- **Language:** Java 8  
- **Build tool:** Gradle  
- **Packages:**  
  - `entities` – domain classes (`User`, `Train`, etc)  
  - `service` – business logic (`UserBookingService`)  
  - `util` – helper utilities (`UserServiceUtil`, etc)  
- **Data storage:** Flat files (e.g., JSON or text) or in-memory data structures (depending on current implementation)  
- **Console UI:** Simple `Scanner`-based loop for interaction  

## Setup & Run

1. Clone the repository:  
   ```bash
   git clone https://github.com/cpratham16/ticket‐booking.git
   cd ticket‐booking
