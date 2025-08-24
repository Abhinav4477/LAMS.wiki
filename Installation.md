# Local Aid Management System (LAMS) - Installation Guide

This guide will help you set up and run the **Local Aid Management System (LAMS)** project on your local machine.

---

## Prerequisites

Before installing LAMS, make sure you have the following installed:

* [Node.js](https://nodejs.org/) (v18 or above)
* [npm](https://www.npmjs.com/) (comes with Node.js)
* [MongoDB](https://www.mongodb.com/) (community server or Atlas cloud instance)
* Git (optional, for cloning the repository)

---

## Step 1: Clone the Repository

Clone the project repository using Git:

```bash
git clone https://github.com/Abhinav4477/LAMS.git
cd LAMS
```

## Step 2: Install Backend Dependencies

Navigate to the backend folder and install dependencies:

```bash
cd backend
npm install
```
## Step 3: Configure Backend Environment Variables

Create a `.env` file in the backend folder and add:

```env
PORT=5000
MONGODB_URI=<your_mongodb_connection_string>
JWT_SECRET=<your_secret_key>
```
## Step 4: Start the Backend Server

Start the backend server:

```bash
npm start
```
## Step 5: Install Frontend Dependencies

Navigate to the frontend folder and install dependencies:

```bash
cd ../frontend
npm install
```
## Step 6: Configure Frontend Environment Variables

Create a `.env` file in the frontend folder and add:

```env
REACT_APP_API_URL=http://localhost:5000
```
## Step 7: Start the Frontend

Start the frontend development server:

```bash
npm start
```
## Step 8: Verify Installation

Check that the application is working:

```text
1. Open http://localhost:3000 in your browser
2. Sign up or log in
3. Ensure MongoDB is running and connected
```

