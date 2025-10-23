AI Code Review System

A full-stack web application that uses Google's Gemini AI to review uploaded code files and provides a persistent dashboard to view and manage reports.

This application is built as a single-file, full-stack simulation, using vanilla JavaScript to manage a "backend" API and Firebase (Firestore) as a real-time database.

Overview

This tool moves beyond simple code snippet analysis by providing a complete workflow for developers:

Upload: Users can upload one or more source code files.

Analyze: The system sends the code to an LLM (Gemini) with a specific prompt to review it for readability, modularity, and potential bugs.

Store: The generated review report is saved securely to a per-user database in Firestore.

Review: Users can see a dashboard of all past reports, which are updated in real-time, and click any report to view the detailed analysis.

Key Features

File-Based Review: Accepts one or more source code files as input.

Drag & Drop UI: A modern, responsive interface with a drag-and-drop file zone.

Persistent Report Dashboard: All generated reports are saved and listed in the sidebar.

Real-Time Updates: The report list updates instantly (using Firestore onSnapshot) when a new review is completed.

Secure, Per-User Storage: Each user's reports are saved to a private collection in Firestore, secured by Firebase Authentication rules.

Direct LLM Integration: Communicates with the Gemini API to get high-quality code analysis.

Markdown Rendering: The AI's feedback is parsed from Markdown and rendered as clean, formatted HTML.

Tech Stack

Frontend: HTML5, Tailwind CSS

Backend (Simulated): Vanilla JavaScript (ES Modules) handling:

File reading (FileReader)

API requests (fetch)

DOM manipulation

Database: Google Firebase (Firestore)

Authentication: Google Firebase (Anonymous Auth / Custom Token)

AI Model: Google Gemini (gemini-2.5-flash-preview-09-2025)

System Architecture & Workflow

The entire application runs from a single index.html file, but it simulates a full-stack environment.

Initialization: On page load, the app initializes Firebase services (auth, db).

Authentication: It uses onAuthStateChanged to check for a user. If no user is found, it signs them in (either with a provided __initial_auth_token or signInAnonymously). This provides a secure userId.

Data Fetching: Once authenticated, an onSnapshot listener is attached to the user's private report collection: artifacts/{appId}/users/{userId}/reports. This populates the "Recent Reports" list and keeps it in sync.

File Upload: The user selects or drags files into the UI.

Review Request: When the "Analyze" button is clicked:
a.  The JavaScript reads the content of each file using FileReader.
b.  It constructs a systemInstruction and a userQuery (containing the code) for the Gemini API.
c.  It calls the Gemini API (simulating a backend API call).
d.  The AI returns a review in Markdown format.

Report Storage:
a.  The JavaScript (acting as the "backend") takes the AI's response.
b.  It creates a new document in the user's Firestore collection. This document contains the filenames, the report content, and a serverTimestamp.

Real-Time UI Update:
a.  The onSnapshot listener (from Step 3) immediately detects the new document.
b.  It triggers a re-render of the "Recent Reports" list, adding the new report to the top.
c.  The main view is updated to show the newly generated report.

Setup and Configuration

To run this application outside of its intended environment, you must set up your own Firebase project.

Create Firebase Project: Go to the Firebase Console and create a new project.

Add Web App: Add a new "Web" app to your project to get your firebaseConfig object.

Enable Services:

Authentication: Go to the "Authentication" section, click "Get started," and enable the Anonymous sign-in provider.

Firestore: Go to the "Firestore Database" section, create a database, and start in Production mode.

Set Firestore Security Rules: This is a critical step. Go to the "Rules" tab in Firestore and paste the following rules. This ensures users can only access their own data.

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Private user data: User can only read/write their own documents
    match /artifacts/{appId}/users/{userId}/{allPaths=**} {
      allow read, write: if request.auth.uid == userId;
    }

    // Public data (example, not used in this app):
    // Anyone can read, but only authenticated users can write.
    match /artifacts/{appId}/public/{allPaths=**} {
      allow read;
      allow write: if request.auth != null;
    }
  }
}


Publish these rules.

Configure the App:
The index.html file expects three global JavaScript variables to be defined:

__app_id: A unique string for your application (e.g., 'ai-code-reviewer').

__firebase_config: A JSON string of the firebaseConfig object you got in Step 2.

__initial_auth_token: (Optional) A custom auth token. If not provided, the app will default to anonymous sign-in.

For local development, you can add these directly to a <script> tag in the <head>:

<script>
    const __app_id = 'my-code-review-app';
    const __firebase_config = '{"apiKey":"...","authDomain":"...","projectId":"...","storageBucket":"...","messagingSenderId":"...","appId":"..."}';
    // Leave __initial_auth_token undefined to use anonymous auth
</script>


How to Use

Open the index.html file in your browser.

Your unique User ID will appear in the top-left sidebar.

Drag and drop one or more code files (e.g., .js, .py, .java) onto the upload area.

Click the "Analyze & Review Files" button.

A loading indicator will appear while the AI analyzes the code.

Once complete, the new report will automatically appear at the top of the "Recent Reports" list and be displayed in the main window.

You can click any report in the list to view it.
