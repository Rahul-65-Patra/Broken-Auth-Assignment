# 🔐 Broken Auth Assignment – Fixed Authentication Flow ✅

This project is a backend debugging assignment where the authentication flow was intentionally broken 🧩.  
The goal was to debug and fix the auth endpoints so a user can complete the full login + OTP + token flow successfully.

---

## 🎉 Success Screenshot

📌 After completing the full flow, the protected route returns **Access granted** and a unique **success_flag**.

<p align="center">
  <img src="./assets/login.png" width="750" />
  <img src="./assets/verify_OTP.png" width="750" />
  <img src="./assets/token.png" width="750" />
  <img src="./assets/protected.png" width="750" />
</p>

---

## 🎯 Objective

After fixing the bugs, the user should be able to:

1. 🔑 **Login** to receive a `loginSessionId` and OTP (OTP is logged in server console)
2. ✅ **Verify OTP** to receive a valid session cookie (`session_token`)
3. 🎟️ **Exchange Session** cookie for a JWT access token
4. 🛡️ **Access Protected Route** using the JWT token and receive a unique `success_flag`

---

## 🛠️ Tech Stack

- 🟢 Node.js
- ⚡ Express.js
- 🍪 Cookies (`cookie-parser`)
- 🔐 JWT (`jsonwebtoken`)

---

## ⚙️ Setup

### 1️⃣ Install dependencies
```bash
npm install
```
---

### 2️⃣ Create .env
Create a file named .env in the project root 📁
```bash
APPLICATION_SECRET=
JWT_SECRET=J
NODE_ENV=development
PORT=3000
```
---

### 3️⃣ Start the server 🚀
```bash
npm start
```
Server runs on: http://localhost:3000

---

### 🧩 Bugs Fixed (Summary)

✅ POST /auth/login 🔑

- Fixed OTP logging so OTP is printed in the server console 🖥️

- Returns loginSessionId correctly

---

✅ POST /auth/verify-otp ✅

- OTP verification fixed 🧾

- Cookie was not properly handled 🍪 → fixed cookie setup + enabled cookie-parser

---

✅ POST /auth/token 🎟️

- Bug: endpoint was reading session from Authorization header ❌

- Fix: reads session from cookie (session_token) ✅

- Returns valid JWT access token 🔐

---

✅ GET /protected 🛡️

- Middleware was not calling next() ❌

- Fix: added next() so route completes properly ✅

- JWT verification works 🔐

- Returns user info + unique success_flag 🏁

---

🧾 Extra Fix

- Logger middleware was missing next() ❌

- Fixed so requests don’t hang 🛠️

--- 

### 🧪 API Testing (cURL Commands)

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"YOUR_EMAIL@gmail.com","password":"password123"}'
```
✅ Expected:

- Response contains loginSessionId

- Server console logs OTP like: [OTP] Session abc123 generated: 654321

---

2️⃣ Verify OTP ✅ (stores cookie 🍪)
```bash
curl -c cookies.txt -X POST http://localhost:3000/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"loginSessionId":"abc123","otp":"654321"}'
```
✅ Expected:

- Response: "OTP verified"

- cookies.txt created with session_token

---

3️⃣ Get JWT Token 🎟️

```bash
curl -b cookies.txt -X POST http://localhost:3000/auth/token
```
✅ Expected:
```bash
{
  "access_token": "...",
  "expires_in": 900
}
```

---

4️⃣ Access Protected Route 🛡️
```bash
curl -H "Authorization: Bearer <jwt>" http://localhost:3000/protected
```
✅ Expected:

- "message": "Access granted"

- "success_flag": "FLAG-..."

---

## 👤 Author
**Rahul Patra** 

🔗 GitHub: https://github.com/Rahul-65-Patra



