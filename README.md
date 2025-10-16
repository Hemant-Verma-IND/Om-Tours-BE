# 🧭 OmTours Backend

A powerful, modular 🌐 **Node.js + Express** backend powering the OmTours travel platform.  
Handles authentication, tour management, weather integration, and more!  
**Live**

---

## 📚 Table of Contents

- [📌 Overview](#-overview)  
- [✨ Features](#-features)  
- [🛠 Tech Stack](#-tech-stack)  
- [📁 Project Structure](#-project-structure)  
- [⚙️ Setup & Installation](#-setup--installation)  
- [▶️ Running the Server](#-running-the-server)  
- [📂 Folder & File Guide](#-folder--file-guide)  
- [📡 API Overview](#-api-overview)  
- [🔐 Authentication & Security](#-authentication--security)  
- [🚀 Deployment](#-deployment)  
- [🤝 Contribution](#-contribution)  
- [📄 License](#-license)  
- [🎖️ Credits & Extras](#-credits--extras)  

---

## 📌 Overview

The **OmTours Backend** is a clean, scalable REST API built with **Node.js** and **Express.js**.  
It connects seamlessly and includes features like:

- 🔒 Secure user auth (JWT + bcrypt)
- ✈️ Tour CRUD operations
- 🌤 Weather data via API
- 🧱 MVC architecture
- 🧰 Clean middleware structure

---

## ✨ Features

- 👥 User authentication (signup/login)
- ✍️ Create, read, update, delete (CRUD) tours
- 🌦 Weather data for destinations
- 🧱 Modular MVC structure
- 🔒 Protected routes with middleware
- ⚠️ Error handling & validation

---

## 🛠 Tech Stack

| Tech         | Purpose                          |
|--------------|----------------------------------|
| 🟢 Node.js   | JavaScript runtime               |
| 🚂 Express.js | RESTful API framework            |
| 🍃 MongoDB    | NoSQL database (via Mongoose)    |
| 🛡 JWT       | Authentication tokens            |
| 🔐 bcryptjs  | Password hashing                 |
| 🌿 dotenv     | Environment variable management  |

---

## 📁 Project Structure

omtours-be/
├── config/ # DB & environment setup
├── controllers/ # Business logic per route
├── gemini/ # (Optional) AI/chatbot integration
├── middleware/ # Auth, validation, error handlers
├── models/ # Mongoose schemas
├── route/ # Express route definitions
├── utils/ # Helper functions
├── weather/ # Weather API logic
├── .gitignore
├── package.json
├── server.js # Entry point
