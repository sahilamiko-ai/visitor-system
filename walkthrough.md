# Police Visitor Management System Walkthrough & Deployment Guide

## System Overview
The Police Visitor Management System is a modern, secure Python Flask web application designed to separate Administration from Reception operations. Built rapidly with a local SQLite database for prototyping, it includes robust user identity management, image uploading (logos and profiles), and real-time QR code generation for visitors.

## How to Deploy Online (Free Hosting like Render.com)

1. **Upload Code to GitHub**: Create a private GitHub repository and push the entire `police_visitor_system` folder up. 
2. **Create Web Service**: In your Render dashboard, choose "New Web Service" and select your GitHub repository.
3. **Settings**:
   - Environment: `Python 3`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app` (This uses the included `Procfile` / server configs automatically)
4. **Environment Variables**: Add a new key called `SECRET_KEY` and set it to a secure random string (e.g., `very-secure-random-police-key`).
5. **Database Persistence Note**: Render spins down free instances. Since you're using SQLite natively, the database will reset occasionally on their free tier. For permanent production usage later, you should transition the `SQLALCHEMY_DATABASE_URI` to a managed PostgreSQL database URL (like Render's free PostgreSQL).

## Video Presentation Tutorials
### Phase 1: Core Functionality (Admin, Login, Basic Registration)
![Phase 1 Video](/C:/Users/M I C R O S P A C E/.gemini/antigravity/brain/f95c9b9a-d236-48bd-b490-bd5d28963fc3/police_system_tutorial_1772748794411.webp)
If the embedding does not display immediately after finish, please wait briefly while the background recording compresses to WebM context format.

### Phase 2: Upgrades (Offices, PDF Reports, Visitor Passes)
![Phase 2 Video](/C:/Users/M I C R O S P A C E/.gemini/antigravity/brain/f95c9b9a-d236-48bd-b490-bd5d28963fc3/police_system_updates_demo_1772750649165.webp)

### Admin Portal Video Demonstration (Detailed Workflow)
![Admin Training Video](/C:/Users/M I C R O S P A C E/.gemini/antigravity/brain/f95c9b9a-d236-48bd-b490-bd5d28963fc3/admin_training_video_1772755327451.webp)

### Reception Portal Video Demonstration (Detailed Workflow)
![Reception Training Video](/C:/Users/M I C R O S P A C E/.gemini/antigravity/brain/f95c9b9a-d236-48bd-b490-bd5d28963fc3/reception_training_video_1772755458926.webp)

## System Usage Guide

### Access Links
* **Admin Login**: `https://<your-render-url>.onrender.com/admin/login`
* **Reception Login**: `https://<your-render-url>.onrender.com/reception/login`

### How to Start the Server Locally
1. Navigate to the project folder (`police_visitor_system`).
2. Activate your virtual environment and start the Flask app: `python app.py`
3. The server will run on your local network's IPv4 address, and also globally on your mapped internet interfaces.

### Phase 2: Office Control & Advanced Reporting
1. **Manage Offices as Admin**: Log in as Admin, navigate to **Manage Offices** on the sidebar to dynamically Add/Update/Delete office options shown to the Reception floor.
2. **Professional Reports (PDF/Excel)**: The system creates pristine PDF rendering reports via standard browser print. Admin and Reception users both have buttons for **Export Excel** (generates .xlsx records) and **Print PDF Report** for their respective data scopes.
3. **Printable Pass**: When Reception registers a visitor, they are immediately navigated to a beautifully formatted Official Pass with embedded QR code. Reception users can print or save it from that viewport naturally.

### How to Access Admin & Change Codes
1. Go to the Admin Login link.
2. Enter the default Access Code: `181613118POLISI`.
3. Inside the dashboard, go to **System Settings** in the sidebar.
4. Input your new secure code twice under the "Update Security Access Code" card. This will irreversibly hash and save your new code.

### How to Manage Visitors & Generate Reports
1. **Generating Reports**: Log in as Admin -> Go to **Visitor Reports** -> Click **Export to CSV** to download a spreadsheet, or **Print Report** to print directly/save as PDF via browser print view.
2. **Managing Visitors (Reception)**: Log in as Reception (Default User: `reception`, Pass: `reception123`) -> Click **+ Register Visitor** -> Input information.
3. The system inherently generates and saves a real **QR Code** for the printed pass, which anchors the visitor to their registration instance. Reception can **Check Out** visitors directly from their dashboard.
