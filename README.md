# 🔐 Secrets App

A web application built with **Node.js** and **Express.js** that allows users to **register and log in** (via **Local** or **Google OAuth**) to **share anonymous secrets** and **view secrets from other anonymous users**. Authentication is handled using **Passport.js**, and data is persisted using **PostgreSQL**.

---

## 🚀 Features

- 🔐 User registration and login with **email & password (local strategy)**
- 🌐 **Google OAuth 2.0** login with Passport.js
- 🧾 Authenticated users can **submit anonymous secrets**
- 🌍 Users can **view secrets** submitted by others without revealing identities
- 🗃️ Session management with `express-session`
- 🔒 Passwords securely hashed with `bcrypt`
- 💾 PostgreSQL used for storing users and secrets

---

## 🛠️ Technologies Used

- Node.js
- Express.js
- EJS (Embedded JavaScript Templates)
- PostgreSQL + `pg` Node.js driver
- Passport.js (LocalStrategy + Google OAuth2Strategy)
- `dotenv`
- `express-session`
- `connect-pg-simple` (for storing sessions in PostgreSQL)
- `bcrypt` (for password hashing)

---
