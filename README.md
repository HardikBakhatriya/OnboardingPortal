# 🏢 Onboarding Portal (Prototype)

A prototype HR Onboarding Portal built with **ASP.NET Core MVC** and **SQL Server**, designed to simplify the employee onboarding process by digitalizing offer letters, desk allocation, policy access, and task/document management.

---

## 🚀 Features
- **Employee Management** – Add, update, and view employee details.
- **Department Management** – Organize employees into departments.
- **Task Management** – Assign tasks with status tracking (Pending ✅ / Completed ✔️).
- **Document Management** – Upload and download employee-related documents.
- **Message System** – Simple communication between employees and HR.
- **Dashboard** – Central home page for navigation and stats.

---

## 🛠️ Tech Stack
- **Backend:** ASP.NET Core MVC (C#)
- **Frontend:** Razor Views + Bootstrap
- **Database:** SQL Server (via Entity Framework Core)
- **ORM:** Entity Framework with Code-First Migrations

---

## 📂 Project Structure
- **Models** → Defines entities like `Employee`, `Department`, `TaskItem`, `Document`, `Message`.
- **Controllers** → Scaffolded + customized controllers for CRUD and logic.
- **Views** → Razor pages for UI (Bootstrap styled).
- **Migrations** → Database schema managed using EF Core migrations.

---

## ⚡ Key Highlights
- Implemented **one-to-many relationships** (Employee–Department, Employee–Tasks, Employee–Documents).
- Added **file upload/download support** in Documents module.
- Used **SelectList & ViewBag** for dropdowns in forms.
- Used **status badges** in Task List for quick visualization.
- Clean **Bootstrap-based UI** for navigation.

---

## 📸 Screenshots (Optional)
👉 Add later (Home Dashboard, Task Page, Document Upload)

---

## 🎯 Future Scope
- Authentication & Role-based Access (HR/Admin/Employee)
- Notification system (Email/SMS)
- More detailed analytics on Dashboard

---

## 👤 Author
**Hardik Bakhatriya**  
🚀 Passionate about Web Development | .NET | SQL | Problem Solving
