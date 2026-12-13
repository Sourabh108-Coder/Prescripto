# 🩺 Prescripto – Doctor Appointment Platform

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Database](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Prescripto** is a full-stack doctor appointment platform with dedicated interfaces for patients, doctors, and administrators. It simplifies doctor discovery, appointment scheduling, profile management, and online payments.

---

## ✨ Features

### 👤 Patient Portal
- 🔐 Register and login securely
- 🔎 Browse and search doctors
- 🩻 View doctor profiles and specialties
- 📅 Book, view, and cancel appointments
- 💳 Pay appointment fees with Razorpay
- ✏️ Update personal profile and profile image

### 👨‍⚕️ Doctor Portal
- 🔐 Doctor authentication
- 📋 View assigned appointments
- ✅ Mark appointments as completed
- ❌ Cancel appointments
- 🧑‍💼 Update availability and profile information
- 📊 View dashboard statistics

### 🛡️ Admin Portal
- 🔐 Administrator authentication
- ➕ Add new doctors
- 👥 Manage doctor accounts
- 📅 View and manage all appointments
- 📊 Monitor dashboard information
- 🔄 Update doctor availability

---

## 🧰 Technology Stack

| Area | Technologies |
|---|---|
| 🎨 Frontend | React.js, React Router, Axios, React Toastify |
| 🖥️ Admin Panel | React.js, React Router, Axios, React Icons |
| ⚙️ Backend | Node.js, Express.js |
| 🗄️ Database | MongoDB, Mongoose |
| 🔐 Authentication | JSON Web Tokens, bcrypt |
| 💳 Payments | Razorpay |
| ☁️ Image Storage | Cloudinary, Multer |
| 📦 Package Management | npm |

---

## 📁 Project Structure

```text
Doctor App/
├── backend/
│   ├── config/
│   ├── Controlllers/
│   ├── Middleware/
│   ├── Models/
│   ├── Routes/
│   ├── .env
│   └── server.js
├── frontend/
│   └── src/
├── admin/
│   └── src/
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### ✅ Prerequisites

Make sure the following are installed:

- 📌 Node.js
- 📌 npm
- 📌 MongoDB Atlas or a local MongoDB instance
- 📌 Cloudinary account
- 📌 Razorpay test account

### 📥 1. Clone the Repository

```bash
git clone https://github.com/Sourabh108-Coder/Prescripto.git
cd "Doctor App"
```

### 📦 2. Install Dependencies

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

---

## 🔧 Environment Configuration

Create a `backend/.env` file using placeholders like this:

```dotenv
PORT=8000
MONGODB_URI=your_mongodb_connection_string

CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_api_secret

ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
JWT_SECRET=your_secure_random_jwt_secret

RAZORPAY_KEY_ID=your_razorpay_public_key_id
RAZORPAY_SECRET_KEY=your_razorpay_secret_key
CURRENCY=INR
```

If using the Razorpay key in the React frontend, create `frontend/.env`:

```dotenv
REACT_APP_RAZORPAY_KEY_ID=your_razorpay_public_key_id
```

> 🔒 Never commit `.env` files or paste real secret values into source code. Use a strong, randomly generated `JWT_SECRET` and rotate credentials if they have ever been exposed.

Restart the development servers after changing environment files.

---

## ▶️ Running the Application

Open three terminals.

### 🖥️ Backend

```bash
cd backend
npm run server
```

Backend URL:

```text
http://localhost:8000
```

### 🌐 Patient Frontend

```bash
cd frontend
npm start
```

Frontend URL:

```text
http://localhost:3000
```

### 🛡️ Admin and Doctor Frontend

```bash
cd admin
npm start
```

Choose another available port if port `3000` is already in use.

---

## 🔌 API Overview

Base URL:

```text
http://localhost:8000/api/v1/prescripto
```

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/registeruser` | Register patient |
| `POST` | `/loginuser` | Patient login |
| `GET` | `/doctorsdata` | Fetch doctors |
| `POST` | `/bookappointment` | Book appointment |
| `GET` | `/getappointments` | Fetch patient appointments |
| `POST` | `/cancelappointment` | Cancel patient appointment |
| `POST` | `/payment-razorpay` | Create Razorpay order |
| `POST` | `/verifypayment` | Verify payment |
| `POST` | `/loginadmin` | Administrator login |
| `POST` | `/adddoctor` | Add doctor |
| `POST` | `/logindoctor` | Doctor login |
| `POST` | `/predict` | Submit prediction request |

> 🔐 Protected routes require a JWT token in the request headers.

---

## 🔐 Security Checklist

- ✅ Keep `.env` files out of Git
- ✅ Never place Razorpay secret keys in frontend code
- ✅ Never hardcode database passwords or JWT secrets
- ✅ Use strong administrator and JWT credentials
- ✅ Restrict API keys and Cloudinary permissions
- ✅ Rotate any credentials that may already be exposed
- ✅ Review Git history before the first public release

---

## 🧪 Production Build

```bash
cd frontend
npm run build

cd ../admin
npm run build
```

The production builds will be generated in each app's `build/` folder.

---

## 🤝 Contributing

1. 🍴 Fork the repository
2. 🌿 Create a feature branch
3. 💻 Make focused changes
4. ✅ Test the affected application
5. 🔀 Submit a pull request

---

## ⭐ Support

If you found this project useful, consider giving the repository a star! ⭐
