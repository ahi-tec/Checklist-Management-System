# Checklist Management System

<div align="center">

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4?logo=dotnet)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2019+-CC2927?logo=microsoftsqlserver)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.x-7952B3?logo=bootstrap)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-IIS%20%7C%20Windows-0078D4?logo=windows)

</div>

> **Hệ thống quản lý biểu kiểm tra định kỳ** dành cho doanh nghiệp — theo dõi, phê duyệt và cảnh báo tự động cho toàn bộ quy trình kiểm tra chất lượng nội bộ.

---

## ✨ Điểm nổi bật

| | |
|---|---|
| 📋 **Biểu kiểm tra linh hoạt** | 6 tần suất: Ngày / Tuần / Tháng / Quý / 6 tháng / Năm |
| 📊 **6 kiểu dữ liệu** | Text, Number (min/max), Dropdown, Date, Ok/Ng, Yes/No |
| ✅ **Quy trình phê duyệt** | Approval theo kỳ hoặc theo tháng, có thể reject kèm lý do |
| 🔔 **Cảnh báo email tự động** | Overdue / Due Soon / Approval Overdue — fallback thông minh theo phòng ban |
| 🔍 **Theo dõi bất thường** | Phát hiện tự động, tạo bằng chứng khắc phục, đính kèm file |
| 📈 **4 loại báo cáo** | Completion, Abnormal Values, Approval Status, Correction Evidence |
| 🔐 **Phân quyền 5 cấp** | SuperAdmin → DepartmentAdmin → Supervisor → Inspector → Viewer |
| 📧 **SMTP linh hoạt** | Internal Relay (không cần auth) hoặc External (Gmail, Office 365) |

---

## 📸 Giao diện

<div align="center">

| Lịch kiểm tra | Ghi kết quả | Báo cáo |
|:---:|:---:|:---:|
| Xem lịch theo tháng | Điền hạng mục từng kỳ | Lọc theo phòng ban & thời gian |

</div>

---

## 🚀 Bắt đầu nhanh

```bash
# 1. Clone repository
git clone https://github.com/your-org/ChecklistApp.git
cd ChecklistApp/ChecklistApp.Web

# 2. Cấu hình connection string
# Chỉnh sửa appsettings.json -> ConnectionStrings:DefaultConnection

# 3. Chạy migration & seed data
dotnet ef database update

# 4. Build & chạy
dotnet run
```

Đăng nhập lần đầu: `admin@example.com` / `Admin@123456` *(đổi ngay sau khi đăng nhập)*

---

## 🏗️ Kiến trúc

```
ChecklistApp.Web/
├── Controllers/          # MVC Controllers (17 controllers)
├── Services/             # Business logic & background services
│   ├── ReminderHostedService    # Background job gửi email
│   ├── ScheduleService          # Tạo lịch kiểm tra tự động
│   ├── ChecklistEntryService    # Logic ghi kết quả
│   └── ChecklistApprovalService # Logic phê duyệt
├── Models/
│   ├── Domain/           # Entity classes
│   └── Enums/            # Enumerations
├── Data/                 # EF Core DbContext, Migrations, Seed
├── ViewModels/           # ViewModels cho từng màn hình
└── Views/                # Razor views (Bootstrap 5)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Web Framework | ASP.NET Core 8 MVC |
| ORM | Entity Framework Core 8 (Code-First) |
| Authentication | ASP.NET Core Identity |
| Database | SQL Server 2019+ |
| Frontend | Bootstrap 5, Vanilla JS |
| Email | System.Net.Mail (SMTP) |
| Hosting | IIS với ASP.NET Core Module v2 |
| Background Jobs | IHostedService (built-in) |

---

## 📋 Yêu cầu hệ thống

- Windows Server 2019+ hoặc Windows 10/11
- .NET 8 Hosting Bundle
- SQL Server 2019+ (Express hoặc cao hơn)
- IIS 10+ với ASP.NET Core Module v2
