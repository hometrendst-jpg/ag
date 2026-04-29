# GENZ FITNESS Website

Sivakasi's premier gym website with member auth, payment tracking, and admin dashboard.  
**Developed by BSBDevelopers**

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `index.html` | Main gym website |
| `login.html` | Sign In / Sign Up page (opens first) |
| `profile.html` | User profile + payment history |
| `admin.html` | Gym master payment tracker |
| `vercel.json` | Vercel deployment config |

## 🖼️ Required Image Files (place in same folder)

Rename your 5 uploaded gym photos as:
- `gym1.jpg` → First gym interior photo
- `gym2.jpg` → Second gym interior photo
- `gym3.jpg` → Third gym interior photo
- `gym4.jpg` → Fourth gym interior photo
- `gym5.jpg` → Fifth gym interior photo
- `gym6.jpg` → Sixth (used in About section)
- `gym7.jpg` → Seventh (used in gallery)

---

## 🔥 Firebase Setup (Required for Auth + Payment Tracking)

### Step 1 – Create Firebase Project
1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"** → Name it `genz-fitness`
3. Disable Google Analytics → Click **Create Project**

### Step 2 – Enable Authentication
1. In Firebase Console → **Authentication** → **Get Started**
2. Click **Email/Password** → Enable → **Save**

### Step 3 – Create Firestore Database
1. In Firebase Console → **Firestore Database** → **Create Database**
2. Choose **Start in test mode** → Select region → **Done**

### Step 4 – Get Config
1. In Firebase Console → Project Settings (⚙️) → **Your Apps** → Web App (`</>`)
2. Register app as `genz-fitness-web`
3. Copy the `firebaseConfig` object

### Step 5 – Paste Config
Replace the placeholder config in **all 4 HTML files**:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_ACTUAL_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "your-sender-id",
  appId: "your-app-id"
};
```
Search for `AIzaSyPLACEHOLDER` in each file and replace the full config block.

### Step 6 – Firestore Security Rules
In Firestore → Rules, paste:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /payments/{paymentId} {
      allow read: if request.auth != null;
      allow write: if true; // payments can be written by anyone (guests too)
      allow delete: if false; // only admin can delete via Firebase console
    }
  }
}
```

---

## 🚀 Deploy to Vercel

### Option A – Drag & Drop (Easiest)
1. Go to [https://vercel.com/new](https://vercel.com/new)
2. Drag and drop this entire folder
3. Click **Deploy** — Done! ✅

### Option B – GitHub + Vercel (Recommended)
1. Create a GitHub account at [github.com](https://github.com)
2. Create new repository: `genz-fitness`
3. Upload all files to the repository
4. Go to [vercel.com](https://vercel.com) → **New Project**
5. Import your GitHub repository
6. Framework: **Other** → Deploy

---

## 🔐 Admin Panel

- URL: `yourdomain.com/admin.html`
- Default Password: **`genzadmin2024`**
- To change: Edit `admin.html`, find `const ADMIN_PASS = 'genzadmin2024';`

### Admin Features:
- View all payments in table/spreadsheet format
- Search by name, phone, or plan
- Filter by plan type
- Export to CSV (Excel-compatible)
- Add manual payment records
- Real-time from Firestore + localStorage fallback

---

## 📋 Membership Plans

| Plan | Price | Details |
|------|-------|---------|
| Junior Monthly | ₹500/mo | Age ≤23 |
| Adult Monthly | ₹1000/mo | Age >23 |
| Online Training | ₹1000/mo | Google Meet 1-on-1, client timings |
| Special Offer | ₹1300/3mo | 3 months, ₹200 discount |
| Welfare Plan | ₹600/mo | ₹500 gym + ₹100 welfare, 1 dinner/month |
| Junior Annual | ₹5000/yr | Age ≤23 |
| Adult Annual | ₹10000/yr | Age >23 |
| Personal Training | ₹5000/mo | With Trainer Raja |

---

## 📱 Mobile Responsive
All pages are fully mobile responsive.

---

*Developed by **BSBDevelopers***
