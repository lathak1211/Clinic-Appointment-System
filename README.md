🏥 Clinic Appointment + AI Symptom Triage System

A full-stack web and mobile application that enables online appointment booking with AI-based symptom triage. The system integrates a responsive React frontend, a Go (Gin) REST API backend, PostgreSQL database, and a Flutter Android app to demonstrate real-time, end-to-end state synchronization.

🚀 Overview
This project simulates a small clinic system where:

Patients book appointments via a web interface.

Symptoms are analyzed through a triage engine.

The system assigns a triage category (Routine / Urgent / ER).

A recommended department is suggested.

Admins can filter appointments via web dashboard.

Receptionists mark patient arrivals using an Android app.

The system emphasizes clean frontend–backend integration, structured API design, and production-style architecture.

🏗 Architecture

Frontend (Web)

React (Vite)

Chakra UI

Asynchronous API integration

Dynamic triage result rendering

Backend (API)

Go (Gin framework)

RESTful endpoints

Rule-based triage engine

Structured request/response handling

Database

PostgreSQL

Appointment storage

Status tracking

Mobile App

Flutter (Android)

Fetch appointments

Mark patient as "Arrived"

Dev Environment

Docker Compose

Simple DB migrations

🤖 AI / Triage Logic

The system uses a rule-based symptom triage engine:

Symptoms Keywords	Triage Category	Department

chest pain, breathing difficulty	ER	Cardiology

high fever, vomiting	Urgent	General Medicine

default	Routine	General OPD

⚠ Disclaimer:
This system does not provide medical advice. In case of emergency, contact emergency services immediately.

Fallback rules ensure safe classification even if inputs are ambiguous.

✨ Key Features

Responsive booking interface

Real-time triage output

Clean REST API integration

State synchronization across web and mobile

Safe AI fallback logic
Dockerized setup for reproducibility
