# 📋 Batch Management System — MEAN Stack CRUD App

A full-stack web application built with the **MEAN (MongoDB, Express.js, Angular, Node.js)** stack that enables complete **Create, Read, Update, and Delete** operations on institutional batch records.

---

## 🚀 Features

- 📄 View all batch records fetched live from MongoDB
- ➕ Insert new batch records (Name, Fees, Duration)
- ✏️ Update existing batch information
- 🗑️ Delete batch records
- 🔌 RESTful API with dedicated endpoints for each operation
- 🔄 Angular HTTP Client service for seamless frontend–backend communication
- 🌐 CORS-enabled Express server for cross-origin support

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 17, TypeScript, RxJS |
| Backend | Node.js, Express.js |
| Database | MongoDB (Native Driver) |
| API Style | REST |

---

## 📁 Project Structure

```
MEAN with CRUD/
├── Client/          # Angular 17 Frontend
│   └── src/
│       └── app/
│           ├── app.module.ts
│           ├── app-routing.module.ts
│           ├── marvellous.service.ts   # HTTP Service Layer
│           ├── batch/                  # Batch list component
│           └── batch-names/            # Batch detail component
└── Server/          # Node.js + Express Backend
    └── server.js    # REST API + MongoDB connection
```

---

## ⚙️ Setup & Run

### Prerequisites
- Node.js (v18+)
- MongoDB (running locally on port 27017)
- Angular CLI (`npm install -g @angular/cli`)

### Backend
```bash
cd Server
npm install
node server.js
# Server runs at http://localhost:2100
```

### Frontend
```bash
cd Client
npm install
ng serve
# App runs at http://localhost:4200
```

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/getBatches` | Fetch all batch records |
| GET | `/insertBatches` | Insert a new batch |
| GET | `/updateBatches` | Update an existing batch |
| GET | `/deleteBatches` | Delete a batch |

---

## 📸 Screenshots

> Coming soon — run the app locally to see it in action!

---

## 👨‍💻 Author

**Pratiksha Pare**  
GitHub: [@pratikshabpare](https://github.com/pratikshabpare)
