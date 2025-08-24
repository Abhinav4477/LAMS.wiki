## # Prerequisites

Before installing, make sure you have the following installed:

* Node.js (v14 or above)

* MongoDB (local installation or Atlas cloud)

* Git (for cloning the repository)

* Code Editor (VS Code recommended)

## Clone the Repository
*git clone https://github.com/Abhinav4477/LAMS.git
* cd LAMS

## Backend Setup

1. Navigate to the backend folder:

**cd backend**




Install dependencies:

npm install


Set up environment variables:

Create a .env file in the backend folder.

Add the following variables:

MONGO_URI=<Your MongoDB connection string>
JWT_SECRET=<Your JWT secret key>
PAYMENT_API_KEY=<Your payment gateway key, if used>


Start the backend server:

npm run server


The backend will run on http://localhost:5000.

Frontend Setup

Open a new terminal and navigate to the frontend folder:

cd frontend


Install dependencies:

npm install


Start the frontend server:

npm start


The frontend will run on http://localhost:3000.

Accessing the Application

Open your browser and go to http://localhost:3000.

You can now register as a User, Service Provider, or Admin and start using LAMS.

Optional Configuration

Admin Panel: Default admin credentials can be added manually in the database for first-time login.

Payment Gateway: Configure keys in the .env file to enable payment functionality.

💡 Tip: Make sure MongoDB is running before starting the backend. Use Postman to test API endpoints if needed.
***
