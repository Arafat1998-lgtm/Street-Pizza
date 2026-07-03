# 🍕 Street Pizza — Self-Service Ordering & Kitchen Board

A free, static web app for a pizza counter:

- **`order.html`** — customers scan a QR code at their table, order, and see
  "pay at counter" — no online payment needed.
- **`kitchen.html`** — a live board for the kitchen: New → On the fire → Ready.
- **`admin.html`** — generates a printable QR code card for every table.

It's built as plain HTML/CSS/JS so it can be hosted **entirely free on GitHub
Pages**. Real-time sync between the order page and the kitchen board uses
**Firebase Firestore**, which also has a free tier (Spark plan) that's plenty
for a single shop.

---

## 1. Set up your free Firebase project (~3 minutes)

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Add project**, name it (e.g. `street-pizza`), finish the wizard.
3. In the left menu: **Build → Firestore Database → Create database**.
   - Choose a location close to your shop.
   - Start in **test mode** (lets the app read/write immediately). You can
     lock this down later — see the "Securing it" section below.
4. Click the ⚙️ gear icon (top left) → **Project settings**.
5. Scroll to **Your apps** → click the web icon `</>` → give it a nickname →
   **Register app**.
6. Firebase shows a code block with a `firebaseConfig = { ... }` object.
   Copy those values.
7. Open `js/firebase-config.js` in this project and paste your values in,
   replacing the placeholders:

   ```js
   const firebaseConfig = {
     apiKey: "your-real-value",
     authDomain: "your-real-value",
     projectId: "your-real-value",
     storageBucket: "your-real-value",
     messagingSenderId: "your-real-value",
     appId: "your-real-value"
   };
   ```

That's it — no server, no billing info required for the free tier.

---

## 2. Publish it on GitHub Pages (free)

1. Create a new **public** repository on GitHub, e.g. `street-pizza`.
2. Upload every file in this folder to the repo (keep the folder structure:
   `css/`, `js/`, and the `.html` files at the root), or push with git:

   ```bash
   git init
   git add .
   git commit -m "Street Pizza ordering system"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/street-pizza.git
   git push -u origin main
   ```

3. On GitHub, go to the repo's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to "Deploy from a branch",
   branch `main`, folder `/ (root)`. Save.
5. GitHub gives you a URL like:

   ```
   https://YOUR-USERNAME.github.io/street-pizza/
   ```

   Give it a minute to go live.

---

## 3. Generate your table QR codes

1. Visit `https://YOUR-USERNAME.github.io/street-pizza/admin.html`.
2. Paste your published order page URL into the field, e.g.:
   `https://YOUR-USERNAME.github.io/street-pizza/order.html`
3. Set how many tables you have and click **Generate**.
4. Click **Print**, cut out the cards, and put one on each table (under
   glass, laminated, or in a stand).

Each QR code links to `order.html?table=N`, so when a customer scans it,
their table number is filled in automatically — no typing needed.

---

## 4. Run the kitchen board

Open `https://YOUR-USERNAME.github.io/street-pizza/kitchen.html` on any
tablet, laptop, or monitor in the kitchen (keep it open all day). Turn on
🔔 **Sound** so a new order plays a beep. Tap a ticket's button to move it
from **New → On the fire → Ready → Served**.

---

## 5. Editing the menu

Open `js/menu-data.js` — it's a plain list of categories, items, descriptions
and prices. Edit it and re-publish (push to GitHub) any time your menu
changes. No code knowledge needed beyond editing text between quotes.

---

## Securing it (optional, recommended before real use)

"Test mode" in Firestore opens read/write to anyone for 30 days, then locks
automatically. For ongoing use, go to **Firestore → Rules** and set
something like:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /orders/{orderId} {
      allow read: if true;
      allow create: if true;
      allow update: if true; // needed so the kitchen board can change status
      allow delete: if false;
    }
    match /meta/{doc} {
      allow read, write: if true;
    }
  }
}
```

This keeps things simple (no login required for staff or customers) while
stopping deletions. If you'd like real staff logins later, Firebase
Authentication is also free for this scale — ask if you'd like that added.

---

## How it works (for your own reference)

- Customer places an order on `order.html` → it's written to a Firestore
  collection called `orders` with status `new`.
- `kitchen.html` listens to that collection live and shows tickets grouped
  by status.
- Kitchen staff tap a button to advance status: `new → preparing → ready → served`.
- The customer's confirmation screen listens to their own order and updates
  live ("Waiting…" → "🔥 On the fire!" → "✅ Ready!").
- Payment is always **pay at counter** — no card details are collected or
  stored anywhere in this app.
