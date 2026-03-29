# Bycriptjs-install-ducument-and-guidline
## 🔐 bcryptjs Setup Guide

This project uses **bcryptjs** to securely hash and verify user passwords.

---

## 📦 Install bcryptjs

```bash
npm install bcryptjs
```

---

## 🔑 Import bcryptjs

```js
import bcrypt from "bcryptjs";
```

---

## 🔒 Hash Password (Signup)

```js
const password = "123456";

// hash password
const hashedPassword = await bcrypt.hash(password, 10);

// save hashedPassword to database
```

---

## 🔍 Compare Password (Login)

```js
const isMatch = await bcrypt.compare(
  enteredPassword,
  storedHashedPassword
);

if (!isMatch) {
  throw new Error("Invalid password");
}
```

---

## ⚙️ Salt Rounds

```js
const saltRounds = 10;
```

* Higher value = more secure but slower
* Recommended: `10`

---

## ⚠️ Important Notes

* ❌ Never store plain text passwords
* ✅ Always hash passwords before saving
* 🔐 Use bcrypt.compare() for login verification

---
