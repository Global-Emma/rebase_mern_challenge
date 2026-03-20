# Rebase Challenge: MERN Stack (Stage 0)

Welcome to the Rebase Challenge. Your task is to fix a simple Todo application. The project is "broken" in a few places.

### Time Limit
This should take no more than **1 hour**.

### The Task
1.  **Clone** this repository (or copy the files).
2.  **Fix the Backend**:
    *   The database connection might be unstable.
    *   The `POST /api/todos` endpoint is currently failing to save the title correctly.
3.  **Fix the Frontend**:
    *   The "Add Task" button is sending data, but it's not appearing in the list without a refresh.
    *   Ensure the property names match between Frontend and Backend.
4.  **Host it**:
    *   Deploy the backend (e.g., Render, Fly.io, or Railway).
    *   Deploy the frontend (e.g., Vercel or Netlify).
5.  **Submit**:
    *   Paste your **GitHub Repository Link** and **Live Website Link** in the Rebase LMS dashboard.

### Live Url
*   https://rebase-assessment-frontend.vercel.app/

### What I Added
*   Installed cors and nodemon
*   Added the frontend url as origin to cors origin and the methods called to tighten security
*   created a mongodb database and added it to the dotenv file i created
*   added gitignore to the backend and added my node_modules and dotenv file
*   Installed/created vite`
*   Added my backend url to my frontend so it can be called from fetch
*   Changed the Incorrect parameter name in the frontend
*   Made the todo task to display on the todo list once added even without refresh

### Setup
*   `cd backend && npm install && npm run dev`
*   `cd frontend && npm install && npm run dev`
*   Create a `.env` file in the backend with `MONGODB_URI`.
