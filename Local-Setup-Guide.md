This guide provides step-by-step instructions to set up and run **CareerConnect** locally from scratch. No prior familiarity with the codebase is required—follow the routines sequentially in order.

---

## 1. Prerequisites

Before starting, ensure the following are installed and configured on your machine:

* **Node.js (v20.19.0 or newer)** and **npm** (included with Node.js)
* **Git**
* **MongoDB Atlas Access:** CareerConnect connects to a cloud MongoDB Atlas database (`MONGO_URI`). Make sure your current IP address is whitelisted in MongoDB Atlas Network Access before starting the backend server.
* **Two Terminal Windows:** You will run the backend server and frontend client simultaneously in separate terminals.

---

## 2. Clone the Repository & Configure Environment Variables

Open **Terminal 1** and run the following commands to clone the project and create the required `.env` file in the repository root:

```bash
# 1. Clone the repository
git clone (https://github.com/Hinduino/CareerConnect.git)

# 2. Navigate into the project root directory
cd CareerConnect

# 3. Create a .env file in the repository root
touch .env
```

*(Note: If you are using Windows PowerShell and `touch` is unavailable, run `New-Item .env` instead.)*

Open the newly created `.env` file in your text editor and paste the following configuration, replacing the placeholder values with your actual MongoDB Atlas connection string and a secure secret key:

```env
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-url>/careerconnect?appName=Cluster0
PORT=3000
JWT_SECRET=replace_with_a_long_random_secret_key
```

> **Important Notes:**
> * Never commit the `.env` file to GitHub (it is excluded via `.gitignore`).
> * The backend loads this root `.env` file automatically whether launched from the repository root or from inside the `server/` directory.
> * **AI Features (Kilo AI Gateway):** No API key is required for local setup. The backend connects to Kilo's anonymous `kilo-auto/free` endpoint automatically.

---

## 3. Start the Backend Server (Terminal 1)

In **Terminal 1** (currently at the `CareerConnect/` root directory), install the backend dependencies and start the Express API server:

```bash
# 1. Navigate to the backend directory
cd server

# 2. Install backend dependencies
npm install

# 3. Start the backend server (runs src/server.js on port 3000)
npm start
```

**Verification:** Leave Terminal 1 open. You should see confirmation in your console that the server is listening on **`http://localhost:3000`** and connected to MongoDB.

---

## 4. Start the Frontend Application (Terminal 2)

Open a **second terminal window (Terminal 2)** at the `CareerConnect/` root directory, install the frontend dependencies, and start the Vite development server:

```bash
# 1. Navigate to the frontend directory
cd client

# 2. Install frontend dependencies
npm install

# 3. Start the Vite development server (runs on port 5173)
npm run dev
```

*(Note: The `client` package uses `npm run dev` rather than `npm start`.)*

**Verification:** Leave Terminal 2 open. Vite will output the local application URL: **`http://localhost:5173`**.

---

## 5. Launch & Verify the Application

1. Open your web browser and navigate to **`http://localhost:5173`**.
2. Confirm the **CareerConnect** landing page loads cleanly with the navigation bar and job search feed.
3. Click **Sign Up** to create a new account (choose either **Job Seeker** or **Recruiter**), or **Log In** with existing credentials to verify end-to-end communication between the frontend (`5173`), backend (`3000`), and MongoDB Atlas.

---

## 6. Running Automated Tests & Linters (Optional)

To verify code quality and run the full test suites locally, stop the running servers (`Ctrl + C` in each terminal) and execute the following:

```bash
# Run frontend linter and unit tests
cd client
npm run lint
npm run test:unit

# Run backend linter, unit tests, and integration tests
cd ../server
npm run lint
npm run test:unit
npm run test:integration
```

*(Tip for Windows users: If Jest encounters memory limits during parallel execution, append `--runInBand` to the Jest test commands, e.g., `npx jest --runInBand`.)*

---

## 7. Troubleshooting Common Issues

* **`MONGO_URI or JWT_SECRET is missing from .env`:** Confirm your `.env` file is saved in the root `CareerConnect/` folder and contains both `MONGO_URI` and `JWT_SECRET` without extra spaces around `=`.
* **Database Connection Refused / Timeout:** Verify your current IP address is authorized in MongoDB Atlas Network Access and that your `MONGO_URI` password has no unencoded special characters.
* **Port Already in Use (`EADDRINUSE`):** Ensure no previous Node or Vite processes are still running on ports `3000` or `5173` before starting the servers.
* **PowerShell Script Execution Error (Windows):** If `npm` commands are blocked in Windows PowerShell, run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, confirm with `Y`, and re-run the command[cite: 1, 3, 4, 6, 12].