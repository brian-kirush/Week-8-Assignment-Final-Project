Clinic Booking System
 Overview
This project is a relational database management system designed for a clinic to manage patients, doctors, appointments, rooms, and treatments. It is implemented using MySQL and follows best practices in database normalization and integrity constraints.

 Features
Patient and doctor records with contact details

Appointment scheduling with status tracking

Room assignments for doctors (One-to-One)

Treatment catalog and appointment-treatment mapping (Many-to-Many)

Enforced data integrity using primary and foreign keys

 Schema Highlights
Patients: Stores patient demographics and contact info

Doctors: Stores doctor profiles and specialties

Appointments: Links patients and doctors with scheduling details

Rooms: Defines clinic rooms and types

DoctorRoomAssignment: Ensures each doctor is assigned one room

Treatments: Catalog of available treatments

AppointmentTreatments: Maps treatments to appointments

 Technologies Used
MySQL for database creation and management

SQL constraints: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE

Normalization: 1NF, 2NF, 3NF, and BCNF principles applied

How to Use
Import the ClinicBookingSystem.sql file into your MySQL environment.

Run the script to create the database and tables.

Use SQL INSERT statements to populate data.

Query and manage appointments, treatments, and assignments using standard SQL.

📬 Contact
For questions or suggestions, feel free to reach out to the project maintainer.
