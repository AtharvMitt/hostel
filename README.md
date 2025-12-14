# 🏢 PESU Hostel Management System

[ Code is in a private repo for now , walkthrough+ demo is attached below ]
A full-stack hostel management system made with Django+Postgres tailored for the PES University boys’ hostel,
Developed over the holidays by **Atharv Mittal** and **Akshat Sharma**

https://github.com/user-attachments/assets/6fbc2673-18d2-45ea-9cce-4be29121cb63

---

## 🚀 Tech Stack

**Frontend**

- React.js
- Tailwind CSS**Backend**
- Django REST Framework (DRF)  and ORM
- PostgreSQL Database
- JWT Authentication

---

## ⚙️ Key Features

### 👨‍🎓 Student Dashboard

- View personal details and room info
- Lodge and track complaints
- Manage laundry requests (with order history)
- Apply for leaves with approval tracking
- Access all hostel announcements in one place

### 🧑‍💼 Staff Dashboard

- Role-based login for wardens, laundry staff, and admins
- Approve/Reject student leave requests
- Update complaint statuses and announcements
- Manage laundry orders and completion logs

---

## 🧩 Backend Highlights

- Fully configured Django backend with **RESTful API endpoints**
- **PostgreSQL** integration for secure, structured data storage
- Optimized query design for performance and reliability
- **JWT-based authentication** for secure role management

---

## 💻 Frontend Highlights

- **Responsive UI** built with React + Tailwind CSS
- Clean and minimal dashboard layout
- Dynamic views based on user roles (student/staff)

## 🧑‍🏫 Presentation

This project was presented to **Dr. Shylaja S**, Head of the Department of CSE at PES University, and received highly positive feedback.

A demo video showcasing the system in action is attached in the repository.

---

## 🛠️ Setup Instructions

```bash
# Clone the repository

# Backend Setup
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Frontend Setup
cd ../frontend
npm install
npm start or npm run dev
```
