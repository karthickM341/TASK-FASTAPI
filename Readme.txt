Hospital API 

Project Overview

This project is a simple REST API built using FastAPI to manage Doctors and Patients.
It supports basic CRUD operations and uses in-memory storage.

Features
- Create Doctor
- Get All Doctors
- Get Doctor by ID
- Create Patient
- Get All Patients
- Input validation using Pydantic
- Interactive API docs (Swagger UI)

Tech Stack
- Python 3.9+
- FastAPI
- Uvicorn
- Pydantic

Installation & Setup

1. Clone the repository
git clone <your-repo-link>
cd hospital-API

2. Create virtual environment
python -m venv venv

3. Activate virtual environment
venv\Scripts\activate

4. Install dependencies
pip install fastapi uvicorn email-validator

Run the Application.
uvicorn main:app --reload

API Endpoints

Doctors

- POST /doctors → Create doctor
- GET /doctors → Get all doctors
- GET /doctors/{doctor_id} → Get doctor by ID

Patients

- POST /patients → Create patient
- GET /patients → Get all patients

---

📄 API Documentation
After running the server, open:
- Swagger UI: http://127.0.0.1:8000/docs

