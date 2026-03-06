# Comprehensive System Training Scripts

> **AI Limitation Notice:** As an AI assistant, I am unable to use screen recording software or provide voice narration to generate 30-minute video files directly. However, I have written these highly detailed, step-by-step training scripts. You or a training officer can use these scripts to record the exact videos requested using software like OBS Studio, Zoom, or Microsoft Teams.

---

## VIDEO 1: Admin Portal Comprehensive Tutorial (Approx. 30 Minutes)

### 1. Introduction (0:00 - 2:00)
**Visual:** Show the Admin Login Screen at `http://192.168.179.1:5000/admin/login`
**Narration:** "Welcome to the Police Visitor Management System Admin Portal training. In this 30-minute tutorial, we will cover the complete administrative workflow. This portal is strictly for command staff to manage the system, pull analytics, and oversee reception activities."

### 2. Login Process (2:00 - 4:00)
**Visual:** Type the code `181613118POLISI` into the security code box and click Login.
**Narration:** "Unlike standard usernames and passwords, the Admin portal uses a high-security access code to prevent brute-force attacks. We enter our code and click 'Secure Login' to access the command center."

### 3. Dashboard Overview (4:00 - 8:00)
**Visual:** Scroll through the Admin Dashboard cards and recent activity tables.
**Narration:** "The dashboard provides an immediate overview of system health. You can see total registered users, the number of active offices, total visitors today, and the sum of all visitors ever recorded. Below, the recent activity feed shows us real-time check-ins from the front desk."

### 4. Viewing, Editing, and Deleting Visitor Records (8:00 - 15:00)
**Visual:** Click on 'Visitor Reports' in the sidebar. Find a record, view details, edit a field (if applicable in your admin view) or explain the exact logging details.
**Narration:** "Navigating to 'Visitor Reports' gives us access to every log. As an administrator, you have the authority to review these records. Let's look at this specific visitor. We can see their National ID, the time they arrived, and exactly which officer registered them. If a record was made in error by reception, command staff have the protocols to review it."

### 5. Filtering and Exporting (15:00 - 20:00)
**Visual:** Click the 'Export to Excel' button. Open the downloaded file to show the structured data. Click 'Print PDF Report'.
**Narration:** "For daily briefings, we can extract this data instantly. Clicking 'Export to Excel' drops all records into a spreadsheet, allowing you to filter by date, office, or visitor type using Excel's built-in tools. Alternatively, for official physical dossiers, 'Print PDF Report' generates a clean, watermarked document ready for the archives."

### 6. Office and User Management (20:00 - 26:00)
**Visual:** Click 'Manage Offices'. Add a new office. Then click 'Manage Users' to show adding a new Receptionist.
**Narration:** "The system is dynamic. Under 'Manage Offices', we can add a new department—for example, a new 'Cybercrime Wing'. Adding it here instantly updates the dropdown menus downstairs at Reception. Under 'Manage Users', we can provision new accounts for front desk officers, defining their rank and force number."

### 7. Changing System Settings & Live Sync (26:00 - 30:00)
**Visual:** Click 'System Settings'. Show the field to change the Admin Security Code.
**Narration:** "Security is paramount. In 'System Settings', you can cycle the Admin Access Code regularly to maintain perimeter security. Finally, let's watch a live sync. Keep your eye on the recent visitors table..."
*(Have someone at Reception register a visitor, refresh the Admin page to show it instantly appear).*
**Narration:** "As you can see, the moment Reception registers a guest, it is logged permanently in Command. This concludes the Admin training."

---
---

## VIDEO 2: Reception/User Portal Comprehensive Tutorial (Approx. 30 Minutes)

### 1. Introduction & Authentication (0:00 - 3:00)
**Visual:** Show the Reception Login Screen at `http://169.254.203.187:5000/reception/login`
**Narration:** "Welcome to the Reception Training for the Police Visitor Management System. Your role at the front desk is the first line of security. We will log in using our assigned credentials: Username 'reception' and our password."
*(Action: Type `reception` and `reception123`, click login).*

### 2. Dashboard Orientation (3:00 - 6:00)
**Visual:** Show the Reception Dashboard. Point out the 'Today's Visitors' table and the action buttons at the top.
**Narration:** "The reception dashboard is focused entirely on today's operations. The large table lists everyone who has walked through the doors today. You can see their check-in times and whether they are still inside the building."

### 3. Registering New Visitors (6:00 - 15:00)
**Visual:** Click '+ Register Visitor'. Slowly fill out every field.
**Narration:** "When a visitor arrives, politely ask for their National ID. Click 'Register Visitor'. We will enter their full name, ID number, and phone number. Next, we ask who they are here to see. We select the specific department from this dropdown menu, which is managed by Admin. Finally, we log the official purpose of their visit."
*(Action: Complete form and click Submit).*

### 4. Generating QR Codes and Printing Passes (15:00 - 20:00)
**Visual:** The screen auto-redirects to the Visitor Pass. Show the QR code, click 'Print Receipt'.
**Narration:** "Upon registering, the system generates an official Police Visitor Pass. This contains a unique, cryptographic QR code linked to their digital file. You must click 'Print Receipt' and hand this physical pass to the visitor. They must keep it visible at all times."
*(Action: Click 'Return' to go back to the dashboard).*

### 5. Checking Out Visitors (20:00 - 25:00)
**Visual:** Locate the visitor just registered on the dashboard. Click the 'Check Out' button.
**Narration:** "When the visitor leaves the facility, they must return their pass to you. Locate their name on your active dashboard and click the yellow 'Check Out' button. The system instantly logs their exact departure time, closing their security loop."

### 6. Daily Reporting & Sync Verification (25:00 - 30:00)
**Visual:** Click 'Print PDF Report' at the top of the Reception dashboard.
**Narration:** "At the end of your shift, you must generate a handover report. Click 'Print PDF Report' to get a clean summary of everyone processed during your shift. Remember, every action you take—registering and checking out—is instantly synced to the Admin Command portal. Your diligence ensures the security of the entire facility. This concludes the Reception training."
