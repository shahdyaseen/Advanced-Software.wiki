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
* External APIs: Integration with external APIs to provide additional data, such as weather information and soil analysis.
## Why SpringBoot?
The Spring Boot framework streamlines development and accelerates deployment by minimizing setup time and reducing configuration overhead. Its auto-configuration feature automatically adjusts settings based on dependencies, which eliminates much of the repetitive setup work typical of Spring applications. This allows developers to focus on building application features rather than managing configuration details. With built-in support for embedded servers, Spring Boot simplifies both testing and deployment, enabling the application to run anywhere without additional server setup. Furthermore, Spring Boot integrates seamlessly with a broad array of Spring libraries, offering essential tools for security, data management, messaging, and more, making it an ideal choice for creating scalable, secure, and maintainable applications.

A layered architecture works exceptionally well with Spring Boot, as it aligns with the framework’s emphasis on separation of concerns. This structure divides the application into well-defined layers such as controllers, services, repositories, and models—each handling a specific role. By leveraging Spring Boot's strengths in dependency injection and auto-configuration, a layered approach encourages cleaner, more organized code. Additionally, this architecture supports scalability and testability, as each layer can be independently developed, tested, and optimized. This modular setup is especially advantageous for projects where different teams might work on various parts of the application, ensuring streamlined collaboration and ease of maintenance.
## File Structure
![06fe4937-0d3b-476a-9d7b-c20503445d6b](https://github.com/user-attachments/assets/cb6facb3-f08d-4636-9a76-dc89b19f9af6)

 **Root Directory:**
* `pom.xml`: The Maven Project Object Model file, which includes project dependencies, plugins, and build configurations.
*  .`gitignore`: Specifies files and directories that should be ignored by Git.
* `README.md`: An overview and instructions for the project.
* `.idea`, `.mvn`, `mvnw`, `mvnw.cmd`: These files are associated with the IDE (IntelliJ IDEA) and Maven wrapper for project configuration.
  **src/main/java/com/example/Rental:**
* controllers: Contains the REST controllers that are responsible for managing incoming requests and responses.
* DTO: Contains Data Transfer Objects used for transferring data between layers of the application.
* exceptions: Contains custom exception handling classes.
* models: Contains Entity classes representing the data model.
* repositories: Contains Interfaces that are extending Spring Data JPA repositories, used for data access operations.
* security.config: Contains configuration classes for security .
* services: Contains service classes that are responsible for the business logic.
* RentalApplication: Contains the main entry point for the Spring Boot application.

**src/main/resources:**
* `application.properties`: Configuration file for the Spring Boot application, including database connections, server settings, RabbitMQ setup and other properties.
 **target**: This directory is used by Maven to store compiled bytecode and build artifacts.

This structure ensures a clear separation of concerns, making the project modular, maintainable, and scalable. Each directory has a specific role, aligning with Java and Spring Boot development best practices, and is further divided into subdirectories for each feature of the application, promoting better organization and easier management of the codebase.
## API Documentation
The API is fully documented using Postman. You can access the API documentation by navigating to [API documentation] once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.
## UML Diagram
![received_1749301019238872](https://github.com/user-attachments/assets/097ea7dc-0a33-439b-9d7b-25edc5354ad4)

## API Documentation

The API is fully documented using Postman. You can access the API documentation by navigating to [API documentaton](https://rental-app-6121.postman.co/workspace/Rental~dcb06ec3-4aed-4505-91d5-e5c923b168d2/collection/38950343-9ea6f27b-6107-44c3-baf3-912a0d279141)once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.
## Demo
Click on the following link to watch the demo video [🚀 View Demo].
