📋 My Tasks - Task & Project Management Web App
A clean, responsive, and customizable Task & Project Management web application built with vanilla HTML5, CSS3, JavaScript (ES6+ Modules), and Firebase Firestore. Designed as a Progressive Web App (PWA) that offers seamless cloud-synced usability across desktop laptops and mobile devices.

✨ Features
☁️ Cloud Sync with Firebase Firestore: Real-time persistence of projects, tasks, and custom task ordering across devices.

📂 Project Management: Create, rename, and delete custom project categories, and easily assign or move tasks between projects.

📌 Custom Task Ordering & Pinning:

Pin any task directly to the top of the project list with a single click.

Reorder tasks via drag-and-drop (touch and mouse supported with auto-scroll) or step-by-step up/down controls.

🏷️ Task Filtering & Search:

Full-width search bar across task titles and notes with a single-click clear (X) button.

Filter tasks by status (All, To Do, In Progress, Completed) with live task counters on every filter button.

📝 Expandable Notes & Resizable Editor:

Attach, edit, or delete notes per task with automatic 2-line clamping and expand/collapse toggles.

Horizontally and vertically resizable task description editor on desktop screens.

📊 Real-time Dashboard: Live counters for total tasks, completed tasks, in-progress tasks, and urgent priorities.

🌓 Dark / Light Mode: Toggle between light and dark themes with preference persistence.

💾 JSON Backup & Restore: Export all your projects and tasks to a .json backup file or restore from a previous backup (automatically syncing restored data to Firestore).

📱 PWA Support: Installable directly to your mobile home screen or desktop application list.

🌐 Fully Hebrew / RTL Ready: Built natively with Right-to-Left (RTL) alignment.

🛠️ Built With
HTML5 - Semantic markup structure

CSS3 - CSS Custom Properties (Variables), Flexbox, CSS Grid, and responsive media queries

JavaScript (ES6+ Modules) - Dynamic DOM manipulation and modular Firebase integration

Firebase Firestore (v10 Modular SDK) - Cloud NoSQL database for tasks and projects

Font Awesome v6 - UI Icons

🚀 Getting Started
Prerequisites
Because script.js uses ES6 import statements for the Firebase SDK, the app must be served over HTTP/HTTPS (opening index.html directly via file:// will be blocked by browser CORS policies).

You will need:

A modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari).

A local development server such as the Live Server extension in VS Code, or Python/Node HTTP server.

A Firebase project with Cloud Firestore enabled.

Running Locally
Clone or download the repository:

git clone https://github.com/your-username/my-tasks-app.git
cd my-tasks-app

Configure Firebase: Ensure your Firebase project credentials are set in the firebaseConfig object at the top of script.js, and that your Firestore security rules allow read/write access.

Launch with a local server:

Using VS Code Live Server: Right-click index.html and select Open with Live Server.

Using Python: Run python -m http.server 8000 and open http://localhost:8000 in your browser.
