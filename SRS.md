## Table Of Contents
1. [Introduction](#Introduction)
2. [Functional Requirements](#Functional_Requirements)
3. [Quality Attributes](#Quality_Attributes)
4. [Constraints](#Constraints)
5. [Actors/ Roles](#Actors/_Roles)
6. [Assumptions](#Assumptions)
7. [Use Case](#Use_Case)


## Introduction

  The Online Car Rental System is a web-based platform designed to facilitate the convenient and efficient renting of vehicles for various purposes. This 
  system aims to provide users with a seamless experience in searching, booking, and managing their car rental transactions.

## Functional Requirements

1. Users should be able to create accounts by providing necessary details such as name, email, contact information, and password.
2. The website should display a list of matching cars along with relevant details such as make, model, year, price, and availability.
3. Users should be able to view detailed information and images of each car to make an informed decision.
4. The website should display the total rental cost including any additional fees or taxes.
5. The website should support secure online payment methods.
6.  The website should send email/SMS notifications to users for important events such as booking confirmation, payment receipt, booking reminders, and 
     cancellation updates.

## Quality Attributes

1. The website should provide cars models and year , based on Keywords provide with in search bar.
2. The website should respond to user interactions swiftly.
3. The website should be able to handle a large number of concurrent users without significant degradation in performance.

## Constraints 

1. The system must comply with local,  including licensing, insurance, and data protection laws.
2. The system must ensure the security of user data, including personal information and payment details.

## Actors/ Roles 

* Customer: The primary actor who interacts with the system to search for available cars.
* Admin: Responsible for managing the car rental system.

## Assumptions

1. Internet Connectivity: The system assumes users have access to the internet to browse available cars, make reservations, and manage bookings.
2. Data Accuracy: The system assumes that the information provided about available cars, pricing, and rental terms is accurate and up to date. 
3. Payment Processing: It is assumed that the payment processing system integrated into the rental platform operates securely and reliably, handling 
   transactions without significant interruptions or errors.

## Use Case

 * Brief Description:<br>
  The System allows user to rent a car
*  Primary Actor:<br>
  Admin
*  Secondary Actor:<br>
  Customer
*  Precondition: The customer and the admin has to Log in<br>
*  Main Flow:<br>
  1-The admin can add new cars to allow the user to rent them<br>
  2-The admin can manage bookung by canceling the book or else<br>
  3-The system display a list of cars to rent it by the user<br>
  4-The User can search for a car to rent it<br>
  5-The user makes booking<br>
  6-The user choose the payment method<br>
*  Postconditions:<br>
  1-The System has displayed the search bar based on keywords provided<br>
  2-The system displays cars available at the moment<br>
*  Alternative Flow:<br>
   None

![image](https://github.com/Altaweel01/CarsRental/assets/163130636/27728818-976d-4d87-81fa-d646517c66be)




