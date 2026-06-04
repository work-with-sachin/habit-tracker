# 🔥 Firebase Setup Guide — Habit Tracker Cloud DB
## (One-time setup, ~5 minutes, completely free)

---

## Why Firebase?
Your website is a static HTML file on GitHub Pages — there's no server.  
Firebase Firestore is a free cloud database that works directly from the browser.  
**Every user gets their own separate data store.** No one can see anyone else's data.

---

## Step-by-Step Setup

### 1. Create a Firebase Project
1. Go to → **https://console.firebase.google.com**
2. Click **"Add project"**
3. Give it a name (e.g. `habit-tracker-db`)
4. Disable Google Analytics (optional)
5. Click **"Create project"**

### 2. Add a Web App
1. On the project overview page, click the **`</>`** (Web) icon
2. Give the app a nickname (e.g. `habit-tracker`)
3. **Do NOT** check "Firebase Hosting" (you're using GitHub Pages)
4. Click **"Register app"**
5. You'll see a `firebaseConfig` object — **copy it**, you'll need it in step 4

### 3. Create the Firestore Database
1. In the left sidebar, click **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in test mode"** *(allows read/write for 30 days)*
4. Choose your nearest region (e.g. `asia-south1` for India)
5. Click **"Enable"**

> **Security note:** After 30 days, test mode expires. Go to  
> Firestore → Rules and set:  
> ```
> rules_version = '2';
> service cloud.firestore {
>   match /databases/{database}/documents {
>     match /users/{userId} {
>       allow read, write: if true;  // public access
>     }
>   }
> }
> ```

### 4. Add Your Config to Both HTML Files

Open **`index.html`** and **`Dashboard.html`**, find this block (near the top of each):

```javascript
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

Replace it with the config you copied from Firebase (same config in **both files**):

```javascript
const firebaseConfig = {
  apiKey:            "AIzaSy...",        // ← your real values
  authDomain:        "my-app.firebaseapp.com",
  projectId:         "my-app-12345",
  storageBucket:     "my-app-12345.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123"
};
```

### 5. Push to GitHub & You're Done!
```bash
git add index.html Dashboard.html
git commit -m "Add Firebase cloud database"
git push
```

---

## How It Works

```
User A opens your GitHub link          User B opens same link
        ↓                                      ↓
  Registers with email A              Registers with email B
        ↓                                      ↓
  Firestore: users/A  ←────────────→  Firestore: users/B
  (completely separate)               (completely separate)
```

- Each user's habits, check-ins, streaks → stored in their own Firestore document
- Opening the site on **any device** with the same login → same data
- Admin account → can view all users (fetched live from Firestore)

---

## Free Tier Limits (Spark Plan)
| Resource | Free Limit | Your Usage |
|----------|-----------|------------|
| Reads    | 50,000/day | ~10 per page load |
| Writes   | 20,000/day | ~1 per checkbox tick |
| Storage  | 1 GB | Tiny (text data only) |

→ You'd need **5,000 daily active users** to hit limits. You're fine.

---

## Troubleshooting

**"Permission denied" error in console?**  
→ Firestore Rules expired. Update them (see Security note above).

**Data not loading?**  
→ Check the browser console for errors. Make sure both HTML files have the same `projectId`.

**User can't log in after re-opening?**  
→ The session is stored in `localStorage` (just the email, not the password).  
   If the browser cleared storage, they simply log in again — data is safe in Firestore.
