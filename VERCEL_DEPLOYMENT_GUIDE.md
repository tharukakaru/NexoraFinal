# 🚀 Nexora - Vercel Deployment Guide

Complete step-by-step guide to deploy your Nexora project on Vercel. Follow EXACTLY as written!

---

## **STEP 1: Prepare Your GitHub Repository** ⭐

### 1.1 Push the Fixed Project to GitHub

```powershell
# Clone the fixed project locally first
cd C:\Users\THARUKA KARUNARATHNE\
git clone https://github.com/YOUR_USERNAME/Nexora-.git
cd Nexora-

# Replace all files with the fixed version
# Copy the ZIP file contents here (we'll provide it)

# Push to GitHub
git add .
git commit -m "Fix project structure for Vercel deployment"
git push origin main
```

**Make sure these files are in your GitHub repo root:**
- ✅ `vercel.json`
- ✅ `package.json`
- ✅ `.vercelignore`
- ✅ `frontend/` folder (contains your web build)
- ✅ `backend/` folder (your Python Flask app)
- ✅ `README.md`

---

## **STEP 2: Create Vercel Account** 

### 2.1 Go to Vercel
- Open browser → go to: **https://vercel.com**

### 2.2 Sign Up / Log In
- Click **"Sign Up"** (top right)
- Choose **"Continue with GitHub"**
- Click **"Authorize Vercel"** when GitHub asks
- Complete your profile setup

### 2.3 You should see the Vercel Dashboard
```
Look for: Import Project button
```

---

## **STEP 3: Import Project to Vercel** 🔗

### 3.1 Click "Add New Project"
- On Vercel dashboard, click **"+ Add New"** button
- Select **"Project"** from dropdown

### 3.2 Select Your Repository
- You'll see a list of your GitHub repos
- **Click on: "Nexora-"** (or your repo name)
- Click **"Import"** button

### 3.3 Configure Project Settings
You'll see a page with settings. Make these changes:

**Project Name:**
- Change to: `nexora` (or keep as is)

**Framework Preset:**
- Click dropdown and select: **"Other"**

**Root Directory:**
- Leave as: `.` (current directory)

**Environment Variables:**
- Click **"Add"** button
- Add these ONE BY ONE:
  
  **Variable 1:**
  - Name: `FLASK_ENV`
  - Value: `production`
  - Click ➕ (plus button)
  
  **Variable 2:**
  - Name: `PYTHON_VERSION`
  - Value: `3.9`
  - Click ➕
  
  **Variable 3:**
  - Name: `API_URL`
  - Value: `https://YOUR_DEPLOYMENT_URL/api`
  - (We'll update this after first deployment)

### 3.4 Build & Output Settings
- **Build Command:** Leave empty (or set to `npm run build`)
- **Output Directory:** `frontend/web`
- **Install Command:** Leave empty

### 3.5 Click "Deploy" Button
- Click the big **"Deploy"** button (bottom right)
- ⏳ Wait 2-5 minutes for deployment to complete

---

## **STEP 4: Monitor Deployment** 📊

### 4.1 Watch the Deployment Log
- You'll see a progress bar and logs appearing
- Look for these messages:
  ```
  ✅ Build completed
  ✅ Deployment completed
  ```

### 4.2 If There Are Errors
Common errors and fixes:

**Error: "Cannot find module"**
- Solution: Make sure all dependencies are in `requirements.txt`
- Run in your backend folder: `pip freeze > requirements.txt`

**Error: "404 NOT FOUND"**
- Solution: The API endpoints aren't configured correctly
- Check your backend `app.py` has proper routes

**Error: "CORS error"**
- Solution: Add CORS headers in your `backend/app.py`:
  ```python
  from flask_cors import CORS
  CORS(app)
  ```

### 4.3 Successful Deployment
When done, you'll see:
```
🎉 Deployment successful!
Visit: https://nexora-xxxxxx.vercel.app
```

---

## **STEP 5: Get Your Deployment URL** 🌐

### 5.1 Copy Your URL
- The URL looks like: `https://nexora-xxxx.vercel.app`
- Copy this URL (you'll need it in your Flutter app)

### 5.2 Update Environment Variables (if needed)
- Go to **Settings** tab
- Click **"Environment Variables"**
- Update `API_URL` to your actual deployment URL

---

## **STEP 6: Test Your Deployment** ✅

### 6.1 Open Your Live App
- Click the URL shown on the deployment page
- Or type in browser: `https://nexora-xxxxx.vercel.app`

### 6.2 Test the Features
- Try uploading a file
- Try using the main features
- Check console for errors (press F12 in browser)

### 6.3 If You See "404: NOT FOUND"
This is NORMAL for root path in Flutter web. Try:
- Go to: `https://nexora-xxxxx.vercel.app/`  (with trailing slash)
- Or click any main navigation button in your app

---

## **STEP 7: Update Your Flutter App** (IMPORTANT)

### 7.1 Update Backend URL in Flutter
In `lib/config/api_config.dart`, change:

```dart
// BEFORE
String kApiBaseUrl = 'http://localhost:8000';

// AFTER - use your actual Vercel URL
String kApiBaseUrl = 'https://nexora-xxxxx.vercel.app/api';
```

### 7.2 Rebuild Flutter Web
```powershell
cd C:\Users\THARUKA KARUNARATHNE\Nexora-
flutter build web --release
```

### 7.3 Push to GitHub
```powershell
git add .
git commit -m "Update API URL to production"
git push origin main
```

### 7.4 Vercel Auto-Deploys
- Vercel will automatically redeploy when you push to GitHub
- You'll see the deployment progress in the Vercel dashboard

---

## **STEP 8: Domain Setup (Optional)** 

### 8.1 Add Custom Domain
1. Go to Vercel dashboard
2. Click on your project: **"Nexora"**
3. Go to **"Settings"** tab
4. Click **"Domains"** on left sidebar
5. Click **"Add Domain"**
6. Enter your domain name: `nexora.com` (if you have one)
7. Follow DNS setup instructions

---

## **TROUBLESHOOTING** 🔧

| Error | Fix |
|-------|-----|
| **Builds taking too long** | The model files are large (24MB). This is normal. |
| **Memory limit exceeded** | Vercel has limits. Consider removing large model files to `/api/models/` |
| **API 404 errors** | Make sure your Flask routes are configured correctly |
| **CORS errors** | Add `from flask_cors import CORS; CORS(app)` to your Flask app |
| **Page shows "Not Found"** | Try adding trailing slash or check your vercel.json rewrites |

---

## **IMPORTANT FILE STRUCTURE CHECK** ✅

Before deploying, verify your GitHub repo has this structure:

```
Nexora-/
├── frontend/
│   └── web/  ← Your Flutter web build
│       ├── index.html
│       ├── main.dart.js
│       └── assets/
├── backend/
│   ├── app.py  ← Your Flask app
│   ├── requirements.txt
│   └── model*.pkl  ← Your ML models
├── vercel.json  ← Configuration file
├── package.json  ← Node setup
├── .vercelignore  ← Ignore patterns
├── README.md
└── .git/  ← Git folder (GitHub will have this)
```

---

## **AFTER DEPLOYMENT** 🎯

### Monitor Your App
1. Visit your Vercel dashboard regularly
2. Check **"Deployments"** tab to see build history
3. Check **"Logs"** for any errors
4. Monitor **"Analytics"** for traffic

### Keep It Updated
```powershell
# When you make changes
git add .
git commit -m "Update: describe your changes"
git push origin main

# Vercel auto-deploys! ✨
```

---

## **QUICK REFERENCE - Copy & Paste URLs** 

```
Vercel Dashboard: https://vercel.com/dashboard
Your Project: https://vercel.com/dashboard/YOUR_USERNAME/nexora
Your Live App: https://nexora-xxxxxx.vercel.app
```

---

## **Need Help?** 

If you get stuck:
1. Check the error message carefully
2. Look at the build logs in Vercel dashboard
3. Check this guide for the error in the TROUBLESHOOTING section
4. Make sure your GitHub repo has all required files

---

**🎉 That's it! Your Nexora app is now live on the internet!**

Share your URL with anyone:
```
👉 https://nexora-xxxxxx.vercel.app
```

