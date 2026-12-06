# 🏥 Medical Practice Management System

A web-based application developed to digitalize and simplify the daily operations of a medical practice. The system centralizes patient information, doctor management, appointments, and medical records in one platform.

> **Repository Notice:** This repository contains the project's documentation and technical overview only. The source code is maintained in a private repository.

## 🏗️ System Architecture

The application follows an MVC architecture based on Laravel. The backend handles business logic and communicates with the database, while the frontend provides the user interface.

```mermaid
flowchart TB
    subgraph T1["Tier 1 — Presentation Layer"]
        UI["Web Interface"]
        HTML["HTML5 / CSS3"]
        JS["JavaScript"]
        UI --- HTML
        UI --- JS
    end

    subgraph T2["Tier 2 — Application Layer"]
        ROUTES["Laravel Routes"]
        CTRL["Controllers"]
        MODEL["Eloquent Models"]
        AUTH["Authentication & Access Control"]
        ROUTES --> CTRL
        CTRL --> MODEL
        CTRL --- AUTH
    end

    subgraph T3["Tier 3 — Data Layer"]
        DB[("MySQL Database")]
    end

    UI <-->|"HTTP Requests / Responses"| ROUTES
    MODEL <-->|"Database Queries"| DB
```

### Architecture Overview

- **Presentation Layer:** Provides the interface for managing patients, doctors, appointments, and medical records.
- **Application Layer:** Laravel manages routing, controllers, application logic, and database interactions through Eloquent ORM.
- **Security Layer:** Handles authentication and role-based access control.
- **Data Layer:** MySQL stores the application's relational data.

## 🚀 Main Features

### 👤 Patient Management
- Patient registration and information management.
- Updating and deleting patient records.
- Centralized patient information.

### 👨‍⚕️ Doctor Management
- Doctor information management.
- Organization of medical staff information.

### 📅 Appointment Management
- Appointment creation and management.
- Appointment tracking and follow-up.

### 📂 Medical Records
- Centralized medical records.
- Access to patient medical information.

### 🔐 Authentication & Access Control
- User authentication.
- Role management for Admin, Doctor, and Secretary.
- Protection of application resources.

### 📊 Administrative Dashboard
- Overview of the main management activities.
- Centralized access to application modules.

## 🛠️ Technology Stack

### Backend
- PHP
- Laravel
- Eloquent ORM
- RESTful API

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap (if used in the project)

### Database
- MySQL

### DevOps & Tools
- Docker
- Docker Compose
- Git & GitHub
- Postman

## 🔒 Security & Access Control

The application includes authentication and role management to control access to its main functionalities.

Three roles are defined:
- **Admin:** Administrative management.
- **Doctor:** Access to medical management functionalities.
- **Secretary:** Access to administrative functionalities.

## 👥 Authors & Project Context

Developed during a **Final-Year Internship (PFE)** at **Star Direct, Casablanca, Morocco (April–June 2024)**, as part of the DUT program at **École Supérieure de Technologie (EST), Nador**.

**Contributor:**
- **Abdelmoughit Mouradi** — Requirements Analysis, Application Design & Full-Stack Development.

The project focused on developing a web application to improve the organization and management of a medical practice.

## 🔒 Source Code & License

The source code is maintained in a private repository and is not publicly accessible.

This public repository presents the project's overview, architecture, main features, and technologies.

The project was developed for academic and educational purposes. Its source code and distribution terms remain subject to the conditions of the private repository.
