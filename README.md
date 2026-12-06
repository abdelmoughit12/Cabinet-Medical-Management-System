# 🏥 Medical Practice Management System

A web-based application designed to digitalize and simplify the daily operations of a medical practice. The system centralizes patient records, doctor information, appointments, and medical files in one platform.

> **Repository Notice:** This repository contains the project's documentation and technical overview only. The source code is maintained in a private repository.

## 🏗️ System Architecture

The application follows a layered MVC-inspired architecture, based on Spring Boot and RESTful APIs.

```mermaid
flowchart TB
    subgraph T1["Tier 1 — Presentation Layer"]
        UI["Web Frontend"]
        HTML["HTML5 / CSS3"]
        JS["JavaScript"]
        UI --- HTML
        UI --- JS
    end

    subgraph T2["Tier 2 — Application Layer"]
        API["Spring Boot REST API"]
        CTRL["Controllers"]
        SERVICE["Services"]
        REPO["Repositories"]
        SECURITY["Spring Security"]
        API --> CTRL
        CTRL --> SERVICE
        SERVICE --> REPO
        API --- SECURITY
    end

    subgraph T3["Tier 3 — Data Layer"]
        JPA["Spring Data JPA"]
        DB[("MySQL Database")]
        REPO --> JPA
        JPA <--> DB
    end

    UI <-->|"HTTP / JSON"| API
```

### Architecture Overview

- **Presentation Layer:** Provides the user interface for managing patients, doctors, appointments, and medical records.
- **Application Layer:** Spring Boot handles REST API endpoints and business logic through Controllers and Services.
- **Security Layer:** Spring Security manages authentication, roles, and access to protected endpoints.
- **Data Layer:** Spring Data JPA and MySQL handle relational data persistence.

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
- User authentication using Spring Security.
- Role-based access for Admin, Doctor, and Secretary.
- Protection of sensitive application endpoints.

### 📊 Administrative Dashboard
- Administrative overview.
- Centralized access to the main management modules.

## 🛠️ Technology Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Spring Security
- RESTful API

### Frontend
- HTML5
- CSS3
- JavaScript

### Database
- MySQL

### DevOps & Tools
- Docker
- Docker Compose
- Maven
- Git & GitHub
- Postman

## 🔒 Security & Access Control

The application uses Spring Security to protect access to its resources.

Three user roles are defined:
- **Admin:** Administrative access.
- **Doctor:** Access according to the doctor's responsibilities.
- **Secretary:** Access according to administrative responsibilities.

Sensitive API endpoints are protected through authentication and role-based authorization.

## 👥 Authors & Project Context

Developed as a **Final-Year Project (PFE)** during the DUT program at **École Supérieure de Technologie (EST), Nador, Morocco**, in collaboration with **Star Direct, Casablanca (April–June 2024)**.

**Contributor:**
- **Abdelmoughit Mouradi** — Requirements Analysis, Application Design & Full-Stack Development.

The project focused on developing a web application to improve the organization and management of a medical practice.

## 🔒 Source Code & License

The source code is maintained in a private repository and is not publicly accessible.

This public repository is intended to present the project's overview, architecture, main features, and technologies.

The project was developed for academic and educational purposes. Its source code and distribution terms remain subject to the conditions of the private repository.
