# 🌐 CodeAlpha — Task 2: Social Media App

A fully functional **mini social media platform** built with HTML, CSS, and JavaScript (frontend) and Django REST Framework (backend).

---

## 🚀 Live Features

| Feature | Status |
|---|---|
| User Registration & Login | ✅ |
| User Profiles | ✅ |
| Create / Delete Posts | ✅ |
| Like / Unlike Posts | ✅ |
| Comments | ✅ |
| Follow / Unfollow Users | ✅ |
| Explore Page (search + filter) | ✅ |
| Edit Profile | ✅ |
| Persistent data (localStorage) | ✅ |

---

## 🗂️ Project Structure

```
pulse_app/
├── index.html       → Login / Register / Feed
├── explore.html     → Explore posts & people
├── profile.html     → User profiles
├── shared.css       → Common styles
└── shared.js        → Data layer & utilities
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend (optional) | Django 4.2 + Django REST Framework |
| Database | SQLite (Django) / localStorage (standalone) |
| Auth | Token Authentication |
| Styling | Custom CSS — dark brutalist theme |

---

## ▶️ How to Run

### Option 1 — Standalone (no server needed)
1. Download `pulse_social.html`
2. Double-click to open in any browser
3. Register or use demo accounts

### Option 2 — Multi-page (VS Code)
1. Extract `pulse_multipage.zip`
2. Open folder in **VS Code**
3. Right-click `index.html` → **Open with Live Server**

### Option 3 — Full Stack (Django backend)
```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_data
python manage.py runserver
```
Then open `frontend/index.html` in your browser.

---

## 🔑 Demo Accounts
| Username | Password |
|---|---|
| priya_s | demo1234 |
| arjunm | demo1234 |
| neha_r | demo1234 |
| karthik_v | demo1234 |
| shreyad | demo1234 |

---

## 📸 Pages

- **Feed** — Compose posts, like, comment, follow suggestions
- **Explore** — Search posts/people, filter by popular/recent/discussed
- **Profile** — View posts grid, liked posts, edit profile, follow/unfollow

---

## 👨‍💻 Built by
Intern @ **CodeAlpha**  
Task 2 — Social Media Platform

