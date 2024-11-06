# Welcome to RentItOut Project wiki!
## Overview
 The Project involves creating a RESTful API backend for RentItOut, a peer-to-peer rental platform that allows users to rent out everyday items. The goal is to facilitate a circular economy, encouraging the sharing of items that are used infrequently, such as tools, sports equipment, electronics, and party supplies. This project focuses on developing a robust backend, by using Spring Boot in programming language and framework .

##  Core Features
1. Item Listings for Rent: Users can list items across various categories like tools, gear, and electronics, enabling others to rent items for short-term use.
1. Rental Management and Pricing: The platform will manage rental periods, pricing structures, and other rental-related logistics, providing flexibility for both item owners and renters.
1. User Experience and Recommendations: The platform aims to deliver an engaging and intuitive user experience, potentially with personalized recommendations.
1. Authentication:Using JSON Web Tokens (JWT) and OAuth2 for more complex cases, by supporting third-party login (Google).
1. Logistics: Delivery and Pickup: Brainstorm logistics options, including in-person pickups 
or delivery services. Consider how a location-based system (like maps) could help 
facilitate item exchanges.

## Additional Features
1. User Privacy and Data Security: by encoding passwords for privacy and security  to 
protect users' data.
1. Error Handling and Logging: by implementing error handling and logging to help 
with debugging and troubleshooting. 

## Project Architecture
The RentItOut project follows a modular architecture, ensuring scalability and maintainability. The main components include:
* Backend: Built using Spring Boot, the backend exposes a RESTful API to manage the data and business logic.
* Database: MYSQL is used to store the application data, it serves as the primary database for storing user and rental information.
* 
