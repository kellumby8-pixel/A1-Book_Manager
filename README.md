# Book Management System (MERN Stack)

A full-stack Book Management System built for **CCO5011-20 Web Apps (Assessment 1)**. Users can browse featured books, search their library, add/edit book details, mark favorites, and track reading history.

## Team Contributions
* **Member 1 ([Laiba]):** Core Node.js server architecture, middleware, HTTP security standards (`helmet`), error handling, and project integration.
* **Member 2 ([Neanna]):** Express REST API routes (`GET`, `POST`).
* **Member 3 ([Dhanya]):** Express REST API routes (`PUT`, `DELETE`) & controller logic.
* **Member 4 ([Marionne]):** React frontend components, state management, and responsive UI styling.
* **Member 5 ([Ken]):** MongoDB Atlas cluster configuration, database connection, and Mongoose schema.

## Prerequisites
* [Node.js](https://nodejs.org) (v18 or higher)
* A MongoDB Atlas connection string

## Setup & Installation Instructions

### 1. Backend Setup (`server/`)
1. Open a terminal and navigate to the `server` directory:
   ```bash
   cd server
   ```
2. Install the required Node dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file inside the `server/` folder and add the following variables:
   ```env
   PORT=5000
   MONGO_URI=<your_mongodb_atlas_connection_string>
   ```
   *(Note: A working MongoDB Atlas URI is also provided in our Ultra submission notes if needed for testing.)*
4. Start the Node/Express server:
   ```bash
   node server.js
   ```
   You should see: `Server is running on http://localhost:5000` and `MongoDB Atlas connected successfully!`.

### 2. Frontend Setup (`client/`)
1. Open a second terminal and navigate to the `client` directory:
   ```bash
   cd client
   ```
2. Install the required React dependencies:
   ```bash
   npm install
   ```
3. Start the React development server:
   ```bash
   npm run dev
   ```
   *(If created with Create React App instead of Vite, run `npm start`.)*
4. Open the local URL shown in the terminal (e.g., `http://localhost:5173` or `http://localhost:3000`) in your browser.

## Additional Web Standards & Technologies Used
* **Helmet.js:** Implemented in the Node.js middleware layer to enforce HTTP security headers and mitigate XSS/clickjacking vulnerabilities.
* **Responsive & Semantic UI:** Styled with CSS Grid/Flexbox and semantic HTML landmarks.
