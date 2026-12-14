# KBTester Enterprise (104-Key Keyboard QA Suite)

A single-file web application designed for **GitHub Pages** to test 104-key keyboards (main cluster, navigation/arrow cluster, and numeric keypad), monitor N-Key Rollover (NKRO), log pass/fail test results to **Firebase Realtime Database**, and export audit reports in **Excel (`.xlsx`)**, **PDF (`.pdf`)**, and **PNG (`.png`)**.

## Features

1. **Firebase Email/Password Authentication**: Only pre-registered accounts in Firebase Authentication can sign in.
2. **Real-Time Connection & Last Saved Timestamp**: Monitors Firebase `.info/connected` status and displays the latest cloud save timestamp.
3. **Instant Cloud Persistence**: Syncs live session state and saves final Pass/Fail inspection records to Firebase Realtime Database with local cache acceleration.
4. **104-Key Virtual Keyboard & Live Single-Character Canvas**:
   - Highlights active keys in real time and marks previously tested keys.
   - Displays the current pressed character on the canvas while automatically replacing the previous one.
   - Supports multi-key simultaneous presses (NKRO tracking).
   - Automatically opens the **Pass / Fail Verdict Modal** when key presses reach the configured threshold.
5. **History Report & One-Click Export**: Filter by status or keyword, view pass rate metrics, and export reports to **Excel**, **PDF**, or **PNG**.
6. **Dark / Light Mode & Bilingual UI (`中文 / EN`)**: Instant theme and language switching persisted in `localStorage`.

## Setup & Deployment on GitHub Pages

1. Create a new GitHub repository and add `index.html`, `README.md`, and `LICENSE`.
2. In **Firebase Console**:
   - Enable **Authentication > Sign-in method > Email/Password** and create user accounts under **Users**.
   - Add your GitHub Pages domain to **Authentication > Settings > Authorized domains**.
   - Configure **Realtime Database > Rules** as needed for your authorized users.
3. In GitHub repository **Settings > Pages**, set the source branch (e.g., `main` / `/ (root)`) and save.