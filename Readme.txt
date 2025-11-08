# This will use only for online setup
# Wilmar Visitor Tracking System — Quick Setup

## 1. Backend Setup

```bash
# Go to project folder
cd C:\Users\YourUsername\Documents\Projects\wilmar-visitor-system

# Create backend folder
mkdir backend
cd backend

# Initialize Node.js
npm init -y

# Install dependencies
npm install express cors

# Run backend server
node server.js
Backend runs on: http://localhost:5000

2. Frontend Setup
bash
Copy code
# Go to project folder
cd C:\Users\YourUsername\Documents\Projects\wilmar-visitor-system

# Create React app
npx create-react-app frontend

# Navigate to frontend
cd frontend

# Start frontend
npm start
Frontend runs on: http://localhost:3000

3. Optional: Install Axios for API Requests
bash
Copy code
cd frontend
npm install axios