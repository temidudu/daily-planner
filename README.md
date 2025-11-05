# 🗓️ Ultimate Daily Planner

A minimalist **15-minute day planner** that helps you stay intentional with your time — right in your browser.  
Built as a **Progressive Web App (PWA)**, it works **offline**, saves your data locally, and requires **no account or backend**.

👉 **Live site:** [https://temidudu.github.io/daily-planner/](https://temidudu.github.io/daily-planner/)

---

## 🚀 Features
- 🕒 Plan your day in **15-minute blocks**
- 💾 Automatically saves in your browser — no login required
- 🌓 Light & dark modes
- 📱 Works offline and installable as a mobile or desktop app
- 🖨️ Print-friendly daily view
- 🔒 100% private — your data never leaves your device

---

## 📲 How to Use It
1. Open the planner here: [https://temidudu.github.io/daily-planner/](https://temidudu.github.io/daily-planner/)
2. **On desktop:** it works instantly in any modern browser.
3. **On mobile:**
   - **Android (Chrome):** tap ⋮ → *Add to Home screen*
   - **iPhone (Safari):** tap Share → *Add to Home Screen*
4. Launch it from your home screen — it runs like an app and works offline after first load.

---

## 🧠 How It Works
- Built with **HTML**, **Tailwind CSS**, and **vanilla JavaScript**
- Uses **localStorage** to save your entries locally
- Includes a **service worker** (`sw.js`) for caching and offline access
- Includes a **manifest** (`manifest.json`) for installable PWA support

---

## 🛠️ Local Setup (Optional)
If you want to modify or test locally:

```bash
# clone the repo
git clone https://github.com/temidudu/daily-planner.git
cd daily-planner

# serve it locally
python3 -m http.server 8080
# open http://localhost:8080 in your browser
# daily-planner
Plan your day in 15-minute chunks. Simple, clean, and works offline.
