# 🌙 Lunaria

**A Mobile-Friendly Web Application for Women's Health with Smart Assistant**

Lunaria is a web-based, mobile-friendly platform that helps women track their menstrual cycle, access medically reviewed articles, connect with a supportive community, and get instant guidance from an AI-powered smart assistant — all in one place.

---

## 📖 About the Project

Half of the world's population is female, yet reproductive health remains under-discussed due to information gaps and cultural stigma. Existing period-tracking apps tend to focus narrowly on cycle prediction, while forums often lack expert moderation and medically accurate content.

Lunaria brings four things together in a single, accessible interface:

- 📅 **Menstrual cycle tracking** with predictions and symptom logging
- 📰 **Medically reviewed articles** written and published by verified health experts
- 💬 **Anonymous community Q&A forum** for support and discussion
- 🤖 **Smart assistant (Luna)** — an AI chatbot for quick, on-topic health guidance

The project was developed using an **Iterative Model + Prototyping** methodology, informed by a literature review of existing platforms (Glow, Clue, Flo) and a 31-response user survey used to prioritize features.

---

## ✨ Features

### General User
- Register / log in (email & password), manage profile
- Log period start date, view auto-calculated cycle predictions & ovulation window on a calendar
- Log symptoms (flow, notes) alongside cycle entries
- View a home dashboard with cycle phase, days-to-next-period, and daily tips
- Browse, search, and filter medically reviewed articles by tag
- Like and comment on articles
- Post questions to the community forum (anonymously or not)
- Heart questions, view/write answers
- Chat with **Luna**, the AI smart assistant, for health-related questions
- Apply to become a verified Medical Expert (submit certification for review)

### Medical Expert
- All general user permissions, plus:
- Write, edit, and publish medically reviewed articles with tags and images
- Answer community questions (displayed with name + specialty for credibility)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, Tailwind CSS, React.js |
| Backend | PHP (RESTful API, returns JSON) |
| Database | MySQL (via XAMPP) |
| AI Assistant | Gemini API (prompted persona: "Luna") |
| Auth | Email/password (OAuth via Google planned) |
| Tools | Visual Studio Code, draw.io (UML/EERD), GitHub |

### Architecture

Lunaria follows a **three-tier architecture**:

```
[ Frontend (React.js + Tailwind) ]
            ⇅  REST API / JSON
[ Backend (PHP) — auth, cycle prediction logic, AI integration ]
            ⇅
[ Database (MySQL) — users, cycles, articles, forum data ]
```

This separation keeps sensitive logic and data isolated from the presentation layer, supports role-based access control, and allows modules (e.g. an Admin Panel) to be added later without rewriting the system.

---

## 🗄️ Database Overview

Core entities (see full database DDL in Database.txt):

- `USER` (with `GENERAL` / `EXPERT` role subtypes)
- `PERIOD_CYCLE`, `SYMPTOM`
- `ARTICLE`, `ARTICLE_MEDIA`, `ARTICLE_COMMENT`
- `QUESTION`, `ANSWER`
- `ASSISTS_LOG` (smart assistant chat history)
- Join tables: `USER_LIKE_ARTICLE`, `USER_HEART_QUESTION`, `USER_UPVOTE_ANSWER`

Design principles: hashed passwords, SQL-injection/XSS-safe input handling, "ghost user" pattern so deleted accounts don't break referential integrity on old posts.

---

## 🚀 Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP)
- [Node.js](https://nodejs.org/) & npm
- A Gemini API key (for the smart assistant)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/lunaria.git
cd lunaria

# 2. Set up the database
# - Start Apache & MySQL in XAMPP
# - Paste the schema: Database.txt via phpMyAdmin

# 3. Backend setup
cd backend
# add your DB credentials in lunaria-backend/config/database.php
# add your Gemini API key in lunaria-backend/api/sendChat.php $api_key
# place the backend folder inside your XAMPP htdocs directory

# 4. Frontend setup
cd ../frontend
npm install
npm start
```

The app should now be running at `http://localhost:3000` (frontend) with the PHP backend served via XAMPP.

> ⚠️ Update the folder names/paths above to match your actual repo structure.

---

## 📱 Screenshots

| Home | Calendar | Smart Assistant |
|---|---|---|
| <img width="932" height="1018" alt="image" src="https://github.com/user-attachments/assets/3db7f320-0fee-4fba-9f15-c8679f9012b2" />
| <img width="920" height="440" alt="image" src="https://github.com/user-attachments/assets/0a7e0f86-3b92-474c-ad45-f8a9bf3b1203" />
| <img width="916" height="462" alt="image" src="https://github.com/user-attachments/assets/f293caf7-b775-431c-a9cb-e20af0cd3c2d" />
|

| Articles | Community Forum | Profile |
|---|---|---|
| <img width="916" height="442" alt="image" src="https://github.com/user-attachments/assets/25939c57-190c-429a-9b9b-bb6a056f1509" />
| <img width="716" height="506" alt="image" src="https://github.com/user-attachments/assets/2f5d3d4e-f247-48a2-9d15-7cd384c4bca1" />
| <img width="910" height="952" alt="image" src="https://github.com/user-attachments/assets/d7bb5181-b689-4ab4-9fb5-fa25601c2347" />
|

---

## ⚠️ Known Limitations

- Period tracking currently only accepts a **start date** (fixed 5-day period length); end-date input & Google Calendar sync are planned
- No "forgot password" flow yet; password changes don't require re-entering the old password
- OAuth (Google) login not yet implemented
- Article media supports images only (no video, no multi-image slider yet)
- Community forum currently has no content filter/category tagging and no threaded/upvoted answers
- Smart assistant responds per-message only — it doesn't yet read a user's cycle data to personalize insights

## 🔭 Planned Enhancements

- Admin panel (user/content moderation)
- Guided resources module (breathing exercises, yoga, meditation by cycle phase)
- Partner/"Connect" companion view
- AI-generated cycle reports based on logged symptom data
- OAuth login, password reset via email, threaded forum answers

---

## 🙋 Author

**WinsletLai**
