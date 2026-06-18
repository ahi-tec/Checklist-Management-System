<div align="center">

# ChecklistApp

**Hệ thống quản lý checklist định kỳ cho doanh nghiệp**

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2019%2B-CC2927?logo=microsoftsqlserver)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## Giới thiệu

**ChecklistApp** là ứng dụng web quản lý checklist định kỳ dành cho môi trường sản xuất và dịch vụ. Hệ thống tự động lập lịch các lần thực hiện kiểm tra, thu thập dữ liệu từ Inspector, phát hiện bất thường, theo dõi khắc phục và thực thi quy trình phê duyệt — tất cả trong một nền tảng tập trung theo phòng ban.

Ứng dụng được xây dựng trên **ASP.NET Core 8 MVC**, sử dụng **Entity Framework Core 8** và triển khai trên **IIS**. Kiểm soát truy cập dựa trên **ASP.NET Core Identity** với 5 cấp vai trò.

---

## Tính năng

### Quản lý Template Checklist

- Tạo và quản lý template checklist theo **6 tần suất**: Daily, Weekly, Monthly, Quarterly, Semi-Annual, Annual
- Cấu hình hạng mục kiểm tra với **6 kiểu giá trị**: Text, Number, Dropdown, Date, OK/NG, Yes/No
- Hạng mục kiểu Number hỗ trợ **giới hạn tiêu chuẩn** (min/max với toán tử `>`, `>=`, `<`, `<=`) để phát hiện bất thường tự động
- Quản lý nhiều **mục tiêu** (targets) trên cùng một template — ví dụ: nhiều máy móc, vị trí, ca làm việc
- Phân công nhân sự với 3 vai trò: **Inspector** (nhập liệu), **Approver** (phê duyệt), **Editor** (chỉnh sửa)
- Hạng mục và mục tiêu hỗ trợ **thời gian hiệu lực** (`Effective From / To`) để quản lý thay đổi theo tháng

### Lập lịch & Theo dõi Occurrence

- Tự động tạo **occurrence** (lần thực hiện) theo lịch template
- Loại trừ **ngày nghỉ lễ** (toàn công ty hoặc riêng phòng ban) khỏi lịch tần suất Daily
- Trạng thái occurrence: `Pending` → `In Progress` → `Completed` / `Overdue`
- Hỗ trợ đánh dấu **Exempted** (miễn trừ) khi không cần thực hiện
- **Calendar view** trực quan theo tháng với mã màu trạng thái

### Nhập liệu & Phát hiện bất thường

- Giao diện nhập liệu theo từng target trong mỗi occurrence
- Hỗ trợ **lưu nháp** (Draft) và **nộp chính thức** (Submit)
- Phát hiện **giá trị bất thường** tự động theo giới hạn tiêu chuẩn định nghĩa sẵn
- Dữ liệu bị **khóa** sau khi phê duyệt, ngăn chỉnh sửa trái phép

### Khắc phục bất thường (Correction Evidence)

- Tạo bằng chứng khắc phục cho từng giá trị bất thường
- Đính kèm **file tài liệu / hình ảnh** làm bằng chứng
- Theo dõi trạng thái: `Open` → `Corrected`
- Phê duyệt bị chặn cho đến khi tất cả bất thường được xử lý hoàn toàn

### Luồng Phê duyệt

- Hai chế độ phê duyệt: **Monthly** (cho Daily/Weekly) và **Occurrence** (cho Monthly trở lên)
- Dashboard tổng hợp tất cả checklist đang chờ và lịch sử phê duyệt
- Badge **Ready / Blocked** với chi tiết các vấn đề còn tồn đọng
- Vòng đời: `Pending` → `Approved` / `Rejected` → `Pending` (tạo lại)
- Hiển thị tiến độ: số occurrence dự kiến / đã hoàn thành / được miễn trừ

### Báo cáo & Xuất dữ liệu

| Báo cáo | Nội dung |
|---|---|
| Completion | Tỷ lệ hoàn thành theo template và tháng |
| Abnormal Values | Danh sách giá trị bất thường, người nhập, trạng thái |
| Correction Evidence | Tình trạng xử lý bất thường |
| Approval Status | Trạng thái phê duyệt tổng hợp |
| Entry Detail | Chi tiết từng lần nhập liệu theo target |

Tất cả báo cáo hỗ trợ **xuất CSV**, lọc theo phòng ban / template / target / tháng-năm.

### Thông báo Email tự động

| Loại | Mô tả | Người nhận |
|---|---|---|
| Checklist Overdue | Occurrence quá hạn chưa hoàn thành | Inspector của template |
| Checklist Due Soon | Sắp đến hạn trong N ngày (cấu hình được) | Inspector của template |
| Approval Overdue | Phê duyệt chậm trễ quá N ngày | Approver của template |

SMTP cấu hình qua giao diện admin, hỗ trợ internal relay và external (Gmail, Office 365).

### Quản trị hệ thống

- **Phân quyền 5 cấp**: SuperAdmin · DepartmentAdmin · DepartmentSupervisor · Inspector · Viewer
- Quản lý phòng ban, người dùng, phân công phòng ban
- Quản lý ngày nghỉ lễ toàn công ty hoặc riêng phòng ban
- **Audit log** tự động ghi nhận mọi thao tác thay đổi dữ liệu
- Cấu hình SMTP và thông báo trực tiếp từ giao diện (không cần sửa file cấu hình)

---

## Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | ASP.NET Core 8 MVC |
| ORM | Entity Framework Core 8 (Code-First, Migration) |
| Database | SQL Server 2019+ |
| Authentication | ASP.NET Core Identity |
| Frontend | Bootstrap 5.3, Bootstrap Icons 1.11 |
| Background Jobs | IHostedService (built-in .NET) |
| Deployment | IIS 10 + ASP.NET Core Hosting Bundle |

---

## Cài đặt nhanh

```bash
# 1. Tạo database SQL Server và cập nhật ConnectionString
# 2. Publish ứng dụng

cd ChecklistApp.Web
dotnet publish -c Release -o ./publish

# 3. Sao chép publish/ vào thư mục IIS
# 4. Tạo Application Pool (No Managed Code) và Website trên IIS
# 5. Khởi động — migration và seed data chạy tự động lần đầu

# Tài khoản mặc định:
#   Email:    admin@checklist.local
#   Password: Admin@123456
```

> **Bắt buộc**: Đổi mật khẩu ngay sau lần đăng nhập đầu tiên.

Xem [tài liệu chi tiết](https://chkms.readme.io/) để biết hướng dẫn cài đặt IIS, cấu hình SMTP và hướng dẫn sử dụng đầy đủ.

---

## Kiến trúc

```
ChecklistApp.Web/
├── Controllers/                 # 15 MVC Controllers
├── Models/
│   ├── Domain/                  # EF Core entities
│   ├── Enums/                   # Enum definitions
│   └── ViewModels/              # View-specific models
├── Services/                    # Business logic
│   ├── ChecklistApprovalService # Phê duyệt (batch N+1 optimized)
│   ├── ChecklistEntryService    # Nhập liệu (TOCTOU-safe transactions)
│   ├── ReminderService          # Logic gửi email thông báo
│   └── ScheduleService          # Tạo lịch occurrence
├── Data/
│   ├── ApplicationDbContext.cs
│   ├── Migrations/
│   └── SeedData.cs
└── Views/                       # Razor views (Bootstrap 5)
```

---

## License

MIT License
