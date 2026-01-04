# Simple Notes App – Django, Nginx & MySQL (Dockerized)

This is a simple Notes application built using **Django** with **MySQL** as the database and **Nginx** as a reverse proxy.
The entire application is containerized using **Docker and Docker Compose**.

This project is created as part of hands-on learning and DevOps practice.

---

## Tech Stack
- Backend: Django (Python 3.9)
- Database: MySQL
- Reverse Proxy: Nginx
- Containerization: Docker & Docker Compose
- OS: Linux

---

## Architecture Overview

Client
|
| HTTP (80)
v
Nginx (Reverse Proxy)
|
| Internal Docker Network
v
Django Application
|
v
MySQL Database (Persistent Volume)


---

## Prerequisites
- Docker
- Docker Compose

(No need to install Python, MySQL, or Nginx locally)

---

## Project Structure

django-nginx-mysql-notes-app/
├── backend/ # Django application
├── nginx/ # Nginx configuration
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── .gitignore
└── README.md


---

## Environment Variables
Create a `.env` file in the root directory:

```env
DJANGO_SECRET_KEY=your_secret_key
DJANGO_DEBUG=False

MYSQL_DATABASE=notesdb
MYSQL_USER=notesuser
MYSQL_PASSWORD=notessecret
MYSQL_ROOT_PASSWORD=rootsecret

---

## Run the Application
docker-compose up --build

