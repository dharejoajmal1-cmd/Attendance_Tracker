# Attendance Tracker

## Setup

1. Open a terminal in `c:\Users\male\Desktop\Attendance_Tracker`.

2. Install server dependencies:
   ```bash
   cd server
   npm install
   ```

3. Install client dependencies:
   ```bash
   cd ../client
   npm install
   ```

## Run

- Start the API server:
  ```bash
  cd server
  npm start
  ```

- Start the React app:
  ```bash
  cd client
  npm start
  ```

## Notes

- The server uses MongoDB at `mongodb://127.0.0.1:27017` and database `attendance_db`.
- The React app calls `http://localhost:4000/api/attendances`.
- Use the form to add, edit, and delete attendance records.
- Present and absent counts are shown at the top.
