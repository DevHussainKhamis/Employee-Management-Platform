# 👥 Employee Management Platform
A comprehensive university faculty hiring management system with multi-role dashboards, digital signatures, PDF generation, and bilingual support. Built as a full-stack MERN application.

# ✨ Features

## Role-Based Dashboards

Role	Capabilities

HR	Add employees, assign forms, track submissions, export data

Staff	Complete assigned forms, upload documents, submit for review

Reviewer	Review submitted forms, approve/reject with feedback

Signer	Add digital signatures to approved forms, download signed PDFs

Admin	Manage all users, system configuration

## Core Features

Multi-role authentication (JWT-based)

Bilingual support (English / Arabic with RTL layout)

Digital signature canvas with position placement

PDF generation for signed forms with professional formatting

Excel export for all employee data

Form templates for hiring and review processes

Watermark tracking showing who filled each section

Real-time status tracking (draft → submitted → under review → approved/rejected → signed)

# 🛠️ Tech Stack

## Backend

| Technology | Purpose |
|------------|---------|
| Node.js + Express | REST API server |
| MongoDB + Mongoose | Database & ODM |
| JWT | Authentication |
| bcryptjs | Password hashing |
| PDFKit | PDF generation |
| ExcelJS | Excel export |
| Multer | File upload handling |

## Frontend

| Technology | Purpose |
|------------|---------|
| React 18 | UI framework |
| Material-UI (MUI) | Component library |
| Axios | API calls |
| React Router v6 | Navigation |
| i18next | Internationalization |
| React Toastify | Notifications |
| Signature Canvas | Digital signature drawing |

# 📂 Project Structure

```
employee-management-platform/
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── employeeController.js
│   │   ├── formController.js
│   │   ├── reviewerController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── roleMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Employee.js
│   │   └── Form.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── employeeRoutes.js
│   │   ├── formRoutes.js
│   │   ├── reviewerRoutes.js
│   │   └── signerRoutes.js
│   ├── server.js
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── HiringForm.js
    │   │   ├── ReviewerForm.js
    │   │   ├── SignatureCanvas.js
    │   │   ├── ProtectedRoute.js
    │   │   └── Watermark.js
    │   ├── pages/
    │   │   ├── FrontendLogin.js
    │   │   ├── BackendLogin.js
    │   │   ├── HRDashboard.js
    │   │   ├── StaffDashboard.js
    │   │   ├── ReviewerDashboard.js
    │   │   ├── SignerDashboard.js
    │   │   └── AdminDashboard.js
    │   ├── contexts/
    │   │   ├── AuthContext.js
    │   │   └── LanguageContext.js
    │   ├── i18n.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```

# 🚀 How It Works

## Workflow
```
1. HR creates employee account and assigns forms
2. Staff fills out assigned forms and submits
3. Reviewer evaluates submission (approve/reject with feedback)
4. If approved → Signer adds digital signature
5. System generates signed PDF for download
6. If rejected → Form returns to HR for revision
```

## Authentication Flow
```
Frontend Login (HR & Staff) → Select university + credentials

Backend Login (Admin, Reviewer, Signer) → Direct credentials
```

# 📸 Screenshots

<img width="1920" alt="frontend/login" src="https://github.com/user-attachments/assets/f2312d40-5b44-4ab3-9289-aef36b2b6a8e" />

<img width="1920" alt="frontend/hr/listpage/1" src="https://github.com/user-attachments/assets/31799abd-2ebc-4bb3-991d-8888fd503121" />

<img width="1920" alt="frontend/hr/add" src="https://github.com/user-attachments/assets/222ce725-ad6d-47cf-bfbc-3bd59f7f5a22" />

<img width="1920" alt="frontend/hr/listpage/2" src="https://github.com/user-attachments/assets/25595e52-e894-43b2-a43c-7eb9aeb7f3fb" />

<img width="1920" alt="frontend/hr/listpage/addform" src="https://github.com/user-attachments/assets/5bb928a7-2280-4ca3-bcde-4722e7bf856c" />

<img width="1920" alt="frontend/hr/listpage/addform/1" src="https://github.com/user-attachments/assets/57403654-0377-4a3e-988a-2544c0e77945" />

<img width="1920" alt="frontend/hr/listpage/3" src="https://github.com/user-attachments/assets/6b60002c-b2bc-4a70-b39f-55f8d9b167d3" />

