# Telemedicine Platform for Remote Health Administration

A Django web application that connects patients and doctors online: patients book appointments and share medical records, doctors review requests, send cost estimates and manage appointment status, and administrators oversee everything from the Django admin panel.

> B.E. final-year project (Information Science), Sri Venkateshwara College of Engineering, Bengaluru.

## Features

**Patients**
- Register and log in with a patient account; complete a health profile (age, height, weight, medical history, profile photo)
- Book appointments with a chosen doctor and describe symptoms
- Upload, view, download and delete medical records
- Share selected records with the doctor on a specific appointment

**Doctors**
- Separate doctor registration with specialization; complete a professional profile
- Dashboard of incoming appointments with shared records
- Accept / update appointment status and send an estimated cost with comments

**Admin**
- Full control of users, appointments and records through the Django admin panel

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.1 |
| Database | SQLite (development) |
| Frontend | Django templates, HTML, CSS |
| Auth | Custom `User` model with patient / doctor roles |
| Files | Django `FileField` / `ImageField` uploads |

## Architecture

Three-tier design:

```
Templates (UI)  →  Views (core/views.py)  →  Models (core/models.py)  →  SQLite
```

Main models: `User` (patient / doctor), `PatientProfile`, `DoctorProfile`, `Appointment`, `MedicalRecord`.

## Getting started

```bash
git clone https://github.com/gowthamtm/Telemedicine-Platform-for-Remote-Health-Administration.git
cd Telemedicine-Platform-for-Remote-Health-Administration/Tele-Medicine-main

python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env          # then set DJANGO_SECRET_KEY
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000 for the app and http://127.0.0.1:8000/admin for the admin panel.

## Configuration

Settings are read from environment variables (or a `.env` file):

| Variable | Purpose | Default |
|---|---|---|
| `DJANGO_SECRET_KEY` | Django secret key | insecure dev key |
| `DJANGO_DEBUG` | Debug mode | `False` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hosts | `localhost,127.0.0.1` |

The database (`db.sqlite3`) and uploaded files (`media/`) are created locally and are not tracked in Git.

## Roadmap

- Doctor–patient live messaging
- Digital prescriptions
- Hospital admin role with an overview of doctors and patients
- Deployment on AWS

## Author

**Gowtham Kumar T M** · [LinkedIn](https://www.linkedin.com/in/gowtham-kumar-t-m) · [GitHub](https://github.com/gowthamtm)
