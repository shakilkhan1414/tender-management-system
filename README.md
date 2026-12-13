<div align="center">

<img src=".github/assets/banner.svg" width="100%" alt="Tender Pro: tender management system"/>

<br/>

<img src="https://img.shields.io/badge/Laravel-9-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 9"/>
<img src="https://img.shields.io/badge/PHP-8-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8"/>
<img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18"/>
<img src="https://img.shields.io/badge/Vite-4-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 4"/>
<img src="https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5"/>

</div>

**Tender Pro** is a tender management system: a **Laravel 9 REST API** with a **React 18 single-page app** on top. Members submit tenders with supporting documents. An operating officer reviews them and refers each one to a tender reviewer, and both the submitter and the reviewer get an email when that happens.

## ✨ Features

- 🔐 **JWT authentication** with login, sign-up, refresh and logout (`tymon/jwt-auth`)
- 👥 **Three roles**, each with its own view of the system:

  | Role | What they can do |
  |---|---|
  | **Member** | Submit tenders and track their own submissions |
  | **Tender reviewer** | See the tenders referred to them |
  | **Operating officer** | See every tender, refer tenders to reviewers, manage users |

- 📄 **Tender workflow:** create tenders with a document upload, list and search them by name or location, view details, download the document, delete with confirmation
- ✉️ **Email notifications:** the submitter and the reviewer are emailed when a tender is referred
- 📊 **Role-aware dashboard:** total users, total tenders and total tender value, filtered by role
- 🧑‍💼 **User management** for the operating officer: create, edit and delete users and assign roles
- 🙍 **Profile page** with an edit form and optional location detection
- 🔔 Toasts, confirm dialogs and loading states (SweetAlert2, Noty)

## 🏗️ Architecture

```mermaid
flowchart LR
  SPA[React 18 SPA<br/>React Router 6] -- "Bearer JWT" --> API[Laravel 9 API]
  API --> AUTH[AuthController<br/>login · signup · refresh · me]
  API --> T[TenderController<br/>CRUD · refer]
  API --> U[UserController<br/>CRUD]
  T --> MAIL[Mail: referral emails]
  T --> FS[(Public disk<br/>tender documents)]
  API --> DB[(MySQL)]
```

**Data model:** `users` → `user_types` (role) · `tenders` → `submitted_by` (user) and `reffered_to` (reviewer)

## 🔌 API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/login` · `/signup` · `/logout` · `/refresh` · `/me` | Authentication |
| `GET` `POST` | `/api/tender` | List / create (multipart upload) |
| `GET` `PATCH` `DELETE` | `/api/tender/{id}` | View / refer to a reviewer / delete |
| `GET` `POST` | `/api/user` | List / create users |
| `GET` `PUT` `DELETE` | `/api/user/{id}` | View / update / delete a user |

## 🚀 Getting started

**Requirements:** PHP 8+, Composer, Node 18+, MySQL.

```bash
git clone https://github.com/shakilkhan1414/tender-management-system.git
cd tender-management-system

composer install
cp .env.example .env            # set DB_* and MAIL_* (referral emails)
php artisan key:generate
php artisan jwt:secret

# Database: import the bundled schema + sample data
mysql -u root -p your_database < tender-management-system.sql

php artisan storage:link        # serve uploaded tender documents
npm install
npm run dev                     # or: npm run build
php artisan serve               # http://localhost:8000
```

> Accounts created through **Sign up** get the *Member* role. To try the operating officer view, set that user's `user_type` to `3` in the `users` table (1 = member, 2 = reviewer, 3 = officer).
> The profile location badge is optional. It needs a free [ipgeolocation.io](https://ipgeolocation.io) key in `VITE_IPGEOLOCATION_KEY`.

## 🗺️ Roadmap

- [ ] Enforce roles on the API with policies and middleware (today the SPA hides actions by role)
- [ ] File type and size validation for tender documents
- [ ] Typed columns (decimal price, dates) and foreign-key constraints
- [ ] Feature tests for the tender workflow

<div align="center">
<br/>

Built by **[MD Shakil Khan](https://github.com/shakilkhan1414)** · [Portfolio](https://shakildev.com) · [LinkedIn](https://www.linkedin.com/in/shakilkhan19/)

</div>
