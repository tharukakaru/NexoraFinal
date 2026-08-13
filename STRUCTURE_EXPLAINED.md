# 📁 Nexora Project Structure - Explained

## What Changed?

Your project structure has been reorganized to be **Vercel-compatible**. Here's what's different:

---

## **New Folder Structure**

```
Nexora-/
│
├── 📁 frontend/
│   └── web/                    ← Your Flutter web build (was "web/")
│       ├── index.html
│       ├── main.dart.js
│       ├── assets/
│       └── ...
│
├── 📁 backend/                 ← Your Python Flask API
│   ├── app.py
│   ├── requirements.txt
│   ├── model1_random_forest.pkl
│   ├── model1_vectorizer.pkl
│   └── ...
│
├── 📁 lib/                     ← Flutter source code (unchanged)
├── 📁 assets/                  ← Images/videos (unchanged)
├── 📁 android/                 ← Android build files (unchanged)
├── 📁 ios/                     ← iOS build files (unchanged)
├── 📁 functions/               ← Firebase functions (unchanged)
│
├── 📄 vercel.json              ← ✨ NEW! Vercel configuration
├── 📄 package.json             ← ✨ NEW! Node.js config for Vercel
├── 📄 .vercelignore            ← ✨ NEW! Files to exclude from deployment
│
├── 📄 VERCEL_DEPLOYMENT_GUIDE.md     ← ✨ NEW! Your deployment guide
├── 📄 STRUCTURE_EXPLAINED.md         ← ✨ NEW! This file
├── 📄 pubspec.yaml             ← Flutter dependencies
├── 📄 README.md                ← Project info
└── 📄 .gitignore               ← Git ignore rules
```

---

## **What Each NEW File Does**

### **vercel.json**
- Tells Vercel HOW to deploy your project
- Specifies which folder is the frontend (`frontend/web`)
- Sets environment variables
- Configures routing rules
- **Don't modify** unless you know what you're doing

### **package.json**
- Tells Vercel this is a Node.js project (even though it's Flutter)
- Required for Vercel to process the deployment
- Contains build scripts
- **Don't modify** unless you know what you're doing

### **.vercelignore**
- Tells Vercel which files NOT to upload
- Excludes large files like node_modules, .git, etc.
- Speeds up deployment
- **You can modify** to exclude/include files

### **VERCEL_DEPLOYMENT_GUIDE.md**
- 📖 **Your step-by-step deployment instructions**
- Read this CAREFULLY before deploying
- Has exact clicks to make

---

## **What Stayed the Same?**

✅ Your Flutter code in `/lib` - **No changes**
✅ Your backend in `/backend` - **No changes**
✅ Your assets in `/assets` - **No changes**
✅ Your iOS/Android builds - **No changes**
✅ Your Firebase config - **No changes**

---

## **Important: The ONLY Change You Need to Know**

### The `web/` folder moved to `frontend/web/`

**Before:**
```
Nexora-/web/index.html
```

**After:**
```
Nexora-/frontend/web/index.html
```

**Why?** Vercel looks for the frontend code in a `frontend/` folder. This is the standard structure.

---

## **How to Use This**

### 1️⃣ **Push to GitHub**
```bash
git add .
git commit -m "Fix structure for Vercel deployment"
git push origin main
```

### 2️⃣ **Read VERCEL_DEPLOYMENT_GUIDE.md**
- Follow it STEP BY STEP
- It has exact instructions with no guessing

### 3️⃣ **Deploy on Vercel**
- Go to vercel.com
- Import your GitHub repo
- Click Deploy
- Wait for completion

### 4️⃣ **Update Your Flutter App** (Important!)
In `lib/config/api_config.dart`:
```dart
// Change this:
String kApiBaseUrl = 'http://localhost:8000';

// To this:
String kApiBaseUrl = 'https://YOUR_VERCEL_URL/api';
```

Then rebuild:
```bash
flutter build web --release
```

---

## **Common Questions**

### Q: Do I need to change anything in my Flutter code?
**A:** No. Just the API URL in `api_config.dart` (see above).

### Q: Do I need to change my backend code?
**A:** No. Your `backend/app.py` works as-is.

### Q: Will my local development still work?
**A:** Yes! Run locally as before:
```bash
# Terminal 1: Backend
cd backend
python app.py

# Terminal 2: Flutter
flutter run -d chrome
```

### Q: What if deployment fails?
**A:** Check the error in the VERCEL_DEPLOYMENT_GUIDE.md TROUBLESHOOTING section.

### Q: Can I change the folder structure again?
**A:** Not recommended. Vercel needs this specific structure.

---

## **Summary**

✅ **What you got:**
- Clean, organized folder structure
- Vercel-ready configuration files
- Detailed deployment guide
- No breaking changes to your actual code

✅ **What you need to do:**
1. Push this to GitHub
2. Follow VERCEL_DEPLOYMENT_GUIDE.md
3. Update API URL in Flutter
4. Deploy!

---

**Ready to deploy? Read VERCEL_DEPLOYMENT_GUIDE.md next!** 🚀
