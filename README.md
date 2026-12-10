<p align="center"><img src="https://raw.githubusercontent.com/biswal-prem-5677/10xCoders-Platform/main/assets/banner.svg" alt="10xCoders Platform" width="100%"/></p>

<div align="center">

# 🚀 10xCoders: Online Education Platform

**An AI-powered, full-stack learning platform for coders: learn, practice, prepare and grow in one place.**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## ✨ Features

- 🤖 **AI Tutor:** get help with concepts on demand
- 💻 **Coding Practice:** solve problems with in-browser code execution (via Judge0)
- 🔁 **Code Translator:** convert code between languages
- 🎯 **Career Agent and Interview Prep:** guidance and practice for job readiness
- 📚 **Courses and Dashboard:** structured learning with progress tracking
- 🗂️ **Kanban board:** plan and track your own study tasks
- 👥 **Community:** learn alongside other users

## 🧰 Tech stack

| Layer | Technology |
| :-- | :-- |
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MongoDB |
| Code execution | Judge0 |
| AI / ML notebooks | CNN and image-embedding experiments in `ai/` |

---

A full-stack online education platform for learning and coding.

## Project Structure

This project is organized as a monorepo with the following structure:

- **client/**: The frontend application built with React and Vite.
- **server/**: The backend application built with Node.js and Express.

## Prerequisites

Before running the application, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v16 or higher)
- [MongoDB](https://www.mongodb.com/) (Local or Atlas)
- [Judge0](https://judge0.com/) (Self-hosted or API) for code execution features

## Setup Instructions

### 1. Environment Variables

This project uses environment variables for configuration. You need to set them up for both the client and server.

**Server:**

1. Navigate to the `server/` directory.
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and fill in your actual credentials (MongoDB URI, OAuth keys, etc.).

**Client:**

1. Navigate to the `client/` directory.
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and fill in your API keys.

### 2. Installation

Install dependencies for both the client and server.

**Server:**
```bash
cd server
npm install
```

**Client:**
```bash
cd client
npm install
```

### 3. Running the Application

**Start the Server:**
```bash
cd server
npm start
# or for development
npm run dev
```
The server will start on port 5001 (or as defined in .env).

**Start the Client:**
```bash
cd client
npm run dev
```
The client will start on port 5173 (usually). Open [http://localhost:5173](http://localhost:5173) in your browser.

## Features

- User Authentication (Local & OAuth)
- Course Management
- Online Code Editor (Judge0 Integration)
- User Profiles & Dashboards
- File Uploads


## Live Demo

https://10xcoders-platform.netlify.app/
