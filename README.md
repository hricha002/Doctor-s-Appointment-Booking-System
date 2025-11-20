# Doctor's Appointment Booking System
A full-stack web application for scheduling medical appointments between patients and doctors.

## 🚀 Tech Stack
- Java (JSP, Servlet)
- JDBC
- MySQL
- HTML, CSS, JavaScript, Bootstrap
- MVC Architecture

## 📌 Features
- Patient Registration & Login
- Doctor Registration
- Book/Cancel Appointments
- Role-Based Access (Patient / Doctor / Admin)
- Secure Authentication
- Session Management
- Dashboard with SQL JOIN Queries

## 🧱 Database Structure
Tables:
- patients(patient_id, name, email, password)
- doctors(doctor_id, specialization, availability)
- appointments(app_id, patient_id, doctor_id, date, time, status)
- admin(admin_id, username, password)

## 🔄 Workflow
1. User logs in → credentials validated via Servlet  
2. Controller fetches data from MySQL  
3. Patient selects doctor & slot  
4. Appointment stored in DB  
5. Doctor updates status  

## 🧩 Architecture
Follows **MVC** pattern:
- Model → Java classes + SQL  
- View → JSP, HTML, CSS  
- Controller → Servlets

## 📘 Learning Outcomes
- MVC pattern implementation  
- JDBC integration  
- Database normalization  
- Session & Authentication  
