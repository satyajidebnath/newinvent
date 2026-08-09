# Inventory Pro — Firebase Edition

Multi-user, real-time inventory management system powered by Firebase Firestore + Auth.

Same UI and features as the IndexedDB version, but with:
- ☁️ **Cloud database** — all users see the same data in real-time
- 🔐 **Firebase Auth** — email/password login (no more hardcoded admin/admin123)
- 📱 **Multi-device sync** — open on your laptop, phone, and tablet simultaneously
- 🔄 **Real-time updates** — changes appear instantly across all connected users

---

## 🚀 Quick Deploy (10 minutes)

### Step 1: Create a Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"** → name it (e.g. "inventory-pro") → follow the wizard
3. Once created, click **"Web"** (</> icon) to add a web app
4. Register the app (name: "Inventory Pro") → **copy the `firebaseConfig` object**

### Step 2: Configure Your Project

Open these files and replace `YOUR_*` placeholders with YOUR Firebase config:

- **`inventory-system/js/firebase-init.js`** — line ~15: the `firebaseConfig` object
- **`inventory-system/login.html`** — line ~94: the `firebaseConfig` object  
- **`.firebaserc`** — replace `YOUR_PROJECT_ID` with your Firebase project ID

Example config:
```js
const firebaseConfig = {
  apiKey: "AIzaSyDxxxxxxxxxxxxxxxxxxxxxxxxx",
  authDomain: "inventory-pro-xxxxx.firebaseapp.com",
  projectId: "inventory-pro-xxxxx",
  storageBucket: "inventory-pro-xxxxx.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

### Step 3: Enable Firebase Services

In the Firebase Console:

1. **Authentication** → Get started → **Email/Password** → Enable
2. **Authentication** → Users → **Add User** → create your admin account (email + password)
3. **Firestore Database** → Create database → Start in **production mode** (rules restrict to authenticated users)
4. **Firestore** → **Rules** tab → paste the content of `firestore.rules` (or just deploy — the CLI will upload it)

### Step 4: Deploy

```bash
# Install Firebase CLI (one-time)
npm install -g firebase-tools

# Login to Firebase
firebase login

# Deploy
firebase deploy --only hosting,firestore:rules
```

Your app is now live at `https://YOUR_PROJECT.web.app`

### Step 5: Create User Accounts

In the Firebase Console → Authentication → Users → **Add User**:
- Enter their email and password
- Share the URL + credentials
- Each user logs in and sees the SAME real-time data

---

## 🏗️ Architecture

```
                  Firebase Hosting
                  ┌──────────────┐
  Browser #1 ───→ │  HTML/CSS/JS │ ←── Browser #2
  (Laptop)        │  (static)    │      (Tablet)
                  └──────┬───────┘
                         │
                  Firebase Auth
                  (email/password)
                         │
                  Firestore DB
                  ┌──────────────┐
                  │ items        │
                  │ stockIn      │
                  │ stockOut     │  ← All users
                  │ wastage      │     read/write
                  │ suppliers    │     the SAME
                  │ ... (12 col) │     data
                  └──────────────┘
```

---

## 📋 Script Loading Order (every page)

```html
<script src="js/firebase-init.js"></script>  <!-- Firebase SDK + Auth + Firestore init -->
<script src="js/db.js"></script>              <!-- InventoryDB wrapper (Firestore adapter) -->
<script src="js/common.js"></script>           <!-- Nav, theme, auth guard -->
<script src="js/dashboard.js"></script>        <!-- Page-specific logic -->
```

Every existing JS file calls `InventoryDB.open()`, `InventoryDB.getAll()`, etc. — same API as before, now backed by Firestore.

---

## 🔐 Security

- **Firestore rules** only allow reads/writes from authenticated users
- **Auth persistence**: "Remember me" checkbox uses Firebase Auth persistence (LOCAL vs SESSION)
- **No hardcoded passwords** — credentials are managed in Firebase Console

---

## 📦 Collections (Firestore)

| Collection | IndexedDB Store | Key Pattern |
|---|---|---|
| `items` | items | auto ID |
| `stockIn` | stockIn | auto ID |
| `stockOut` | stockOut | auto ID |
| `wastage` | wastage | auto ID |
| `suppliers` | suppliers | auto ID |
| `categories` | categories | auto ID |
| `units` | units | auto ID |
| `settings` | settings | `key` as doc ID |
| `payments` | payments | auto ID |
| `purchaseReturns` | purchaseReturns | auto ID |
| `stockAdjustments` | stockAdjustments | auto ID |
| `purchaseOrders` | purchaseOrders | auto ID |

---

## ⚠️ Known Differences from IndexedDB Version

| Thing | IndexedDB | Firestore |
|---|---|---|
| Auto-increment IDs | Numeric (1, 2, 3...) | Alphanumeric Firestore IDs |
| Batch writes | Single transaction | Batched (max 500/docs per batch) |
| `count()` | Built-in | Uses `count().get()` (needs Firestore aggregate query) |
| Sort ordering | Manual | Use `.orderBy()` for queries |
| Query limits | None | Firestore reads are billed per document |

**Pricing**: Firestore's free tier includes 50,000 reads/day — more than enough for small restaurant teams.

---

## 🔄 Migration from IndexedDB

1. On your old IndexedDB version: **Settings** → **Export Full Data** → download the `.json` file
2. Log in to the Firebase version
3. **Settings** → **Import Full Data** → select the same `.json` file

This will upload all your records to Firestore.
