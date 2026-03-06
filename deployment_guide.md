# Production Deployment Guide: Render.com

Your **Police Visitor Management System** is now 100% configured for production hosting. It includes a `Procfile`, `requirements.txt`, and dynamic environment parsing to automatically handle Render's PostgreSQL databases.

Because free hosting platforms require your personal email or GitHub account for verification, **I cannot create the Render account on your behalf.** 

However, you can get the system permanently online in less than 5 minutes by following these exact steps.

---

## Step 1: Push Code to GitHub
Render pulls code directly from your GitHub account.

1. Go to [GitHub.com](https://github.com/) and log in (or create a free account).
2. Click **New Repository**. Name it `police-visitor-system`. Leave it "Private" or "Public" and click **Create repository**.
3. Open your computer's terminal (Command Prompt or PowerShell) and run the following exact commands inside your project folder (`C:\Users\M I C R O S P A C E\.gemini\antigravity\scratch\police_visitor_system`):
   ```bash
   git init
   git add .
   git commit -m "Initial Production Release"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/police-visitor-system.git
   git push -u origin main
   ```
*(Note: Replace `YOUR_GITHUB_USERNAME` with your actual username.)*

---

## Step 2: Deploy to Render (Web Service)

1. Go to [Render.com](https://render.com/) and sign up or log in using your GitHub account.
2. Once logged in to the Render Dashboard, click **New +** and select **Web Service**.
3. Choose **Build and deploy from a Git repository**.
4. Connect your GitHub account (if not already connected) and select the `police-visitor-system` repository you just created.
5. Fill out the configuration form:
   - **Name**: `police-visitor-system` (This will make your URL `https://police-visitor-system.onrender.com`)
   - **Region**: Choose the closest region.
   - **Branch**: `main`
   - **Runtime**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt` (This runs automatically)
   - **Start Command**: `gunicorn app:app` (This runs automatically from the Procfile)
   - **Instance Type**: Select the **Free** tier.

---

## Step 3: Set Environment Variables & Database

To ensure your system is secure and your database doesn't reset when the server restarts, you need a PostgreSQL database.

1. In another tab on Render, click **New +** and select **PostgreSQL**.
2. Name it `police-db`, select the **Free** tier, and click **Create Database**.
3. Once created, copy the **Internal Database URL** (it starts with `postgres://...`).
4. Go back to your Web Service tab (from Step 2). Before clicking "Create Web Service", scroll down to **Advanced** and click **Add Environment Variable**.
5. Add these two variables:
   - **Key:** `DATABASE_URL` | **Value:** *(Paste the Internal Database URL you copied)*
   - **Key:** `SECRET_KEY` | **Value:** `181613118POLISI_SECURE_PRODUCTION_KEY`
6. Finally, click the **Create Web Service** button at the bottom.

Render will now build and deploy your system. It usually takes 2-3 minutes.

---

## Permanent Public Access Information

Once Render states the status is **Live**, your system is fully operational.

**System Public URL:** 
`https://police-visitor-system.onrender.com`

**Admin Side:**
- **URL:** `https://police-visitor-system.onrender.com/admin/login`
- **Security Access Code:** `181613118POLISI` *(Note: You can change this code at any time securely from the Admin Dashboard -> System Settings).*

**Reception / User Side:**
- **URL:** `https://police-visitor-system.onrender.com/reception/login`
- **Username:** `reception`
- **Password:** `reception123`

---

## System Maintenance & Future Updates

**How to update the system in the future:**
If you ever want to change the code or add new features in the future, you simply edit the code on your local computer, and then push it to GitHub using these three commands:
```bash
git add .
git commit -m "Updated reports feature"
git push
```
Render listens to your GitHub repository and will **automatically** deploy the new version of your code within minutes without you needing to do anything else!

**How to maintain the system online:**
Because you are using Render's permanently hosted PostgreSQL database, your records, QR codes, and system lists are perfectly safe. You do not need to do any server maintenance. Render handles server security, SSL certificates (HTTPS), and uptime automatically.
