# Local Network (Office LAN) Deployment Guide

This guide explains how to make your **Police Visitor Management System** securely accessible to all computers connected to your building's Wi-Fi or LAN cable network.

## Automatic Network Configuration
The system has been specially configured (via `host='0.0.0.0'` in `app.py`) to automatically broadcast itself across your Local Area Network upon startup.

### Step 1: Start the System Confidently
1. Open your terminal or command prompt inside the project folder (`C:\Users\M I C R O S P A C E\.gemini\antigravity\scratch\police_visitor_system`).
2. Activate your Python environment.
3. Start the system by running:
   ```bash
   python app.py
   ```
4. **Important**: Wait 2 seconds. The system will now actively scan your computer's network cards and print out the correct Local IP Links directly in your terminal screen. 

*(Example Terminal Output you will see)*:
```
============================================================
POLICE VISITOR MANAGEMENT SYSTEM - LOCAL DEPLOYMENT READY
============================================================
The system is now running on your local network.
Access the system from any other computer using these links:

--- NETWORK IP: 192.168.179.1 ---
Admin Portal:     http://192.168.179.1:5000/admin/login
Reception Portal: http://192.168.179.1:5000/reception/login
```

### Step 2: Connect from other Computers
Simply leave the terminal running on your main Command Computer (acting as the 'server'). 

Next, tell your Reception desk officers or Administrative leaders to open Google Chrome or Edge on **their** computers, and navigate to the exact HTTP IP Links the terminal just gave you. 

Based on your current network interface scans, your likely links right now are:

**Link 1 (Primary Network):**
- Reception Login: `http://192.168.179.1:5000/reception/login`
- Admin Login: `http://192.168.179.1:5000/admin/login`

**Link 2 (Alternate Network Adapter):**
- Reception: `http://192.168.38.97:5000/reception/login`
- Admin: `http://192.168.38.97:5000/admin/login`

> **Note on Multiple Links:** If the terminal prints multiple IPs, simply try typing the first one into a browser on a different computer. If it loads the Police Logo immediately, that is the correct Local IP address for your office.

---

## 3. Credentials and Verification

The connection will act exactly like an online website. All features (QR generation, PDFs, Office matching) will process from the other computers cleanly.

**Admin Credentials**
- Use the Security Access Code: `181613118POLISI`

**Reception Credentials**
- Username: `reception`
- Password: `reception123`

## How to Restart the System
If you reboot your main Command Computer, or if electricity drops:
1. Re-open the terminal to the `police_visitor_system` folder.
2. Run `python app.py`.
3. Check the printed URLs to ensure your Office Router didn't change the IP address overnight. If it did, simply give the Reception officer the new IP link printed on the screen.
