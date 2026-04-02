# KodeKurrent IEEE

## Overview
KodeKurrent is a full-stack web application built using the MERN stack (MongoDB, Express, React, Node.js). The project is divided into dedicated frontend and backend services, designed to deliver a high-performance user experience securely integrated with a robust backend API.

## Project Structure
The repository is structured into two main directories:
- **Frontend**: Contains the client-side application.
- **Backend**: Contains the server-side application.

## Technology Stack

### Frontend
- **Framework**: React 19, Vite
- **Styling**: Tailwind CSS, Radix UI Primitives, class-variance-authority
- **Animations**: Framer Motion, GSAP, Three.js
- **Form Management**: React Hook Form, Zod
- **Data Fetching**: TanStack React Query / Wouter

### Backend
- **Runtime Environment**: Node.js
- **Web Framework**: Express.js
- **Database ORM**: Mongoose (MongoDB)
- **Middleware**: CORS, Dotenv

## Prerequisites
Ensure the following dependencies are installed on your local environment:
- Node.js (v18 or higher recommended)
- npm or yarn
- MongoDB (local instance or cloud database such as MongoDB Atlas)

## Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd kodekurrent_IEEE
```

### 2. Backend Environment Configuration
Navigate to the Backend directory and install dependencies:
```bash
cd Backend
npm install
```

Create a `.env` file in the Backend directory and define the necessary environment variables:
```env
PORT=5000
MONGODB_URI=<your-mongodb-connection-string>
```

Start the backend application:
```bash
node server.js
```

### 3. Frontend Environment Configuration
Open a new terminal window, navigate to the Frontend directory, and install dependencies:
```bash
cd Frontend
npm install
```

Start the Vite development server:
```bash
npm run dev
```

## Usage
Once both the backend and frontend servers are actively running, open your web browser and navigate to the address provided by Vite (typically `http://localhost:5173`) to view and interact with the application.

## License
The Frontend is released under the MIT License and the Backend is under the ISC License. See the respective `package.json` files for more details.