## Table Of Contents
1. [Introduction](#Introduction)
2. [System Architecture](#System-Architecture)
3. [Design Patterns and Principles](#Design-Patterns-and-Principles)
4. [Design Patterns](#Design-Patterns)
5. [Design Phase](#Design-Phase)
6. [Class diagram](#Class-diagram)
7. [Data Design](#Data-Design)
8. [Generated UI Design](#Generated-UI-Design)

## Introduction

The Cars Rental System vehicle rentals by offering a comprehensive platform for users to explore, and book vehicles for their transportation needs. With a diverse range of vehicles available.

The Software Design Document (SDD) presents a detailed description of the design and architecture of the Car Rental System. This document serves as a blueprint for developers, testers, and stakeholders involved in the development, implementation, and maintenance of the system. It outlines the structure, components, and functionalities of the system, providing a comprehensive guide for its construction and future enhancements.

## System Architecture

The Online Car Rental System is a web-based platform designed to streamline the process of renting vehicles for various purposes. It provides users with a convenient and efficient way to search for, book, and manage car rental transactions, all from the comfort of their computer or mobile device.<br>
**Components:**<br>

_**User Management:**_
* Responsible for user authentication, registration, and profile management functionalities.
*  Ensures secure access to the system and maintains user-specific data.
*  Allows users to register, log in, manage their profiles, and handle account-related tasks securely.<br>

_**Vehicle :**_

   Stores and manages the inventory of vehicles available for rental, Provides functionalities for adding, editing, categorizing, and retrieving vehicle 
   information.<br>

_**Search Engine:**_

   Empowers users to discover rental vehicles based on various criteria such as location, date, vehicle type, and amenities.

_**Booking and Reservation System:**_

   Allows users to search for available vehicles, make reservations, and confirm bookings.

_**User Interface (UI):**_

   Represents the frontend components of the system, including web pages, mobile applications, and interactive elements.

_**API Layer:**_

  *  Facilitates communication and data exchange between different system components.
*    Exposes endpoints for accessing system functionalities, such as user authentication, vehicle search, and booking management.



## Design Patterns and Principles   

   Design patterns and principles play a crucial role in shaping the architecture and implementation of software systems, including car rental platforms.

# Design Patterns

   Design patterns are proven solutions to recurring design problems in software development.  the following design patterns have been utilized:


* _**Model-View-Controller (MVC):**_

  MVC is a widely used architectural pattern for designing user interfaces. In the context of a car rental system, MVC can help separate the presentation 
  layer (UI), business logic (vehicle management, booking), and data storage (database). This separation of concerns enhances maintainability and 
  flexibility .

* _**Factory Method:**_

  The Factory Method pattern can be employed to create instances of rental vehicles based on user requests. Different vehicle types (e.g., compact, SUV, 
  luxury) can be implemented as subclasses of a common interface (e.g., Vehicle), with a factory method responsible for instantiating the appropriate 
  type of vehicle based on user preferences.<br>

* _**Singleton:**_

  The Singleton pattern can ensure that certain components, such as the database connection pool or the user session manager, are instantiated only once 
  throughout the lifecycle of the application. This helps manage resources efficiently and ensures consistency in data access or user session management.

## Design Phase

_**Sequence Diagram:**_

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/55e540f7-0df6-4357-a3bf-c3badb9611e6)<br>

## Class diagram
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/3b8ddcde-a0a4-49de-9ea5-88c96de6689b)
# Principles
   In the realm of software development, adhering to fundamental design principles is paramount to the creation of robust, maintainable, and scalable 
   systems. 

* _**Single Responsibility :**_
  Each class or module within the Cars Rental system should have a single responsibility. 

* _**Open/Closed Principle:**_
  The Cars Rental system should be open for extension but closed for modification. 

* _**Liskov Substitution Principle:**_
  Objects of a superclass should be replaceable with objects of its subclass without affecting the correctness of the program.

* _**Interface Segregation Principle :**_
  Clients should not be forced to depend on interfaces they don't use. Instead, interfaces should be tailored to the specific needs of clients.

* _**Dependency Inversion Principle :**_
  High-level modules should not depend on low-level modules; both should depend on abstractions.

## Data Design

The Online Car Rental System organizes data using a relational database. It stores information like user profiles, vehicle inventory, rentals, and reservations. Each piece of data is neatly arranged in tables with clear connections between them. This setup ensures smooth operation and easy access to information for users. Security measures are also in place to protect sensitive data like user credentials and payments.
## Welcome page <br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/b943c94d-38e2-474e-8090-e33fd584d64f)<br>

## Login page<br>

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/86e56ac1-f020-4afa-a0c7-ba7156490333)<br>

## Home page<br>

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/0bf65891-ca2f-4d05-90be-92393d7c3905)<br>

## Car search page<br>

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/6659c18b-3db5-409d-9459-570f4c8a4602)<br>


## Result page<br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/23df9ce3-be04-4deb-840f-378157619295)<br>



## Generated UI Design<br>

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/295f98aa-7a70-43ce-af28-6b2bd317230e)<br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/7bebd0d1-1842-4b24-93c3-aef2bb76733e)<br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/f13b57c9-a299-43a9-b1ad-5b4e8c32ce46)<br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/45fe4ac4-30cd-46d0-a02b-d4b2bd5800c3)<br>
![image](https://github.com/Altaweel01/CarsRental/assets/163130636/f1a8d081-683e-46a0-9c5d-95e26ff1f5d8)<br>








