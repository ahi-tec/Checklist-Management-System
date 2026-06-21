# ChecklistApp

> Hệ thống quản lý biểu kiểm tra định kỳ dành cho doanh nghiệp — xây dựng trên ASP.NET Core 8 MVC.

<div align="center">
  
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2019%2B-CC2927?logo=microsoftsqlserver)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## Mục lục

- [1. Giới thiệu](#1-giới-thiệu)
- [2. Tính năng](#2-tính-năng)
- [3. Cài đặt](#3-cài-đặt)
- [4. Hướng dẫn sử dụng](#4-hướng-dẫn-sử-dụng)

---

## 1. Giới thiệu

**ChecklistApp** là ứng dụng web giúp doanh nghiệp quản lý các biểu kiểm tra định kỳ theo phòng ban. Hệ thống hỗ trợ toàn bộ vòng đời của một biểu kiểm tra: từ **cấu hình mẫu** → **phân công thực hiện** → **nhập kết quả** → **phát hiện bất thường** → **khắc phục** → **phê duyệt** → **báo cáo**.

### Tech Stack

| Thành phần | Công nghệ |
|---|---|
| Backend | ASP.NET Core 8 MVC, EF Core 8, ASP.NET Core Identity |
| Database | SQL Server 2017+ |
| Frontend | Bootstrap 5.3, Bootstrap Icons 1.11.3 |
| Hosting | IIS (Windows Server) |
| Timezone | UTC+7 — SE Asia Standard Time |

### Vai trò người dùng

| Role | Quyền hạn |
|---|---|
| `SuperAdmin` | Toàn quyền hệ thống |
| `DepartmentAdmin` | Quản trị, nhập liệu, chỉnh sửa, phê duyệt trong phòng |
| `DepartmentSupervisor` | Nhập liệu, chỉnh sửa, phê duyệt trong phòng |
| `Inspector` | Nhập liệu biểu kiểm tra được phân công |
| `Viewer` | Chỉ xem (mặc định khi tạo user mới) |

---

## 2. Tính năng

### 🏢 Quản lý tổ chức
- Quản lý phòng ban (tạo, sửa, kích hoạt/vô hiệu hóa)
- Quản lý người dùng với tìm kiếm theo tên/username/email
- Phân công user vào phòng ban (multi-select, lọc user chưa thuộc phòng)
- Quản lý vai trò (Roles) trực tiếp từ màn hình Users
- Hiển thị role bằng badge màu trên danh sách user

### 📋 Biểu mẫu kiểm tra (Templates)
- **6 tần suất:** Hàng ngày, Hàng tuần, Hàng tháng, Hàng quý, Nửa năm, Hàng năm
- **6 kiểu mục kiểm tra:** Text, Number (với tiêu chuẩn min/max), Dropdown, Date, OK/NG, Yes/No
- Quản lý đối tượng kiểm tra (Targets): nhiều target/biểu mẫu
- Cấu hình ngày hiệu lực (EffectiveFromMonth/ToMonth) để thay đổi theo thời gian
- Snapshot bảo toàn lịch sử dữ liệu khi thay đổi cấu hình
- Phân công người phụ trách: Inspector (giới hạn nhập liệu), Approver (người duyệt), Editor (cho phép sửa)

### 📅 Lịch và Occurrence
- Giao diện lịch tháng hiển thị trạng thái từng lần thực hiện
- Trạng thái: Pending / InProgress / Completed / Exempted / Overdue
- Tích hợp ngày nghỉ (toàn công ty hoặc theo phòng ban)
- Tự động tạo occurrence theo lịch cấu hình

### ✏️ Nhập liệu
- Nhập kết quả theo từng target và mục kiểm tra
- Tự động phát hiện và đánh dấu giá trị bất thường
- Lưu nháp (Draft) hoặc hoàn thành (Completed)
- Mark Exempted với lý do

### 🔧 Bằng chứng khắc phục
- Ghi nhận người phụ trách, ghi chú, file đính kèm (≤10 MB)
- Trạng thái: Open → InProgress → Corrected

### ✅ Phê duyệt
- 2 phạm vi: theo tháng (MonthlyPeriod) hoặc theo occurrence
- Approve / Reject (kèm comment) / Revoke (thu hồi)
- Cấu hình Approver per-template; fallback về DepartmentAdmin nếu chưa cấu hình
- Audit log cho mọi hành động phê duyệt

### 📊 Báo cáo (+ Xuất CSV)
| Báo cáo | Mô tả |
|---|---|
| Completion | Tỉ lệ hoàn thành theo phòng/mẫu/thời gian |
| Abnormal Values | Danh sách giá trị bất thường |
| Correction Evidence | Trạng thái xử lý bất thường |
| Approval Status | Tổng quan Pending/Approved/Rejected |
| Entry Detail | Toàn bộ giá trị nhập theo occurrence và target |

### 🔔 Thông báo email tự động
- Checklist Overdue: occurrence quá hạn chưa hoàn thành
- Checklist Due Soon: N ngày trước ngày đến hạn
- Approval Overdue: approval Pending quá hạn
- Cấu hình: bật/tắt, giờ chạy, số ngày trước hạn; mỗi loại gửi tối đa 1 lần/ngày

---

## 3. Cài đặt

### 3.1 Yêu cầu

- Windows Server 2019+ (hoặc Windows 10/11)
- [.NET 8 ASP.NET Core Hosting Bundle](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server 2017+ (hoặc SQL Server Express)
- IIS 10+ với ASP.NET Core Module V2

### 3.2 Chuẩn bị database

```sql
CREATE DATABASE ChecklistAppDb;
```

Với SQL authentication:
```sql
CREATE LOGIN checklist_user WITH PASSWORD = 'YourStrongPassword!';
USE ChecklistAppDb;
CREATE USER checklist_user FOR LOGIN checklist_user;
ALTER ROLE db_owner ADD MEMBER checklist_user;
```

### 3.3 Deploy lên IIS

**1. Copy file:**
```
Copy file chương trình →  C:\inetpub\ChecklistApp\
```

**2. Tạo file cấu hình production** `C:\inetpub\ChecklistApp\appsettings.Production.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=ChecklistAppDb;User Id=YOUR_USER;Password=YOUR_PASSWORD;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

> ⚠️ File này **không nằm trong publish output**. Giữ lại qua mỗi lần cập nhật, không xóa khi copy file mới.

**3. Tạo Application Pool trong IIS:**
- Name: `ChecklistApp`
- .NET CLR Version: **No Managed Code**

**4. Tạo Website/Application:**
- Physical Path: `C:\inetpub\ChecklistApp`
- Application Pool: `ChecklistApp`

**5. Cấp quyền:**
```cmd
icacls "C:\inetpub\ChecklistApp" /grant "IIS AppPool\ChecklistApp:(OI)(CI)RX"
icacls "C:\inetpub\ChecklistApp\uploads" /grant "IIS AppPool\ChecklistApp:(OI)(CI)M"
icacls "C:\inetpub\ChecklistApp\DataProtection-Keys" /grant "IIS AppPool\ChecklistApp:(OI)(CI)M"
```

### 3.4 Cấu hình `appsettings.json`

| Key | Mô tả | Mặc định |
|---|---|---|
| `BusinessTimeZone` | Windows Timezone ID | `SE Asia Standard Time` |
| `SeedAdmin.UserName` | Username admin khởi tạo | `admin` |
| `SeedAdmin.Password` | Mật khẩu admin (đổi ngay sau đăng nhập đầu) | `Admin@123456` |
| `Upload.MaxAttachmentSizeMB` | Giới hạn kích thước file đính kèm | `10` |
| `Upload.UploadRootPath` | Thư mục lưu file upload | `uploads` |

### 3.5 Khởi động lần đầu

1. Start Application Pool `ChecklistApp`
2. Truy cập ứng dụng — hệ thống tự động:
   - Chạy migration tạo schema database
   - Tạo 5 roles mặc định
   - Tạo tài khoản admin theo `SeedAdmin`
   - Tạo cấu hình thông báo mặc định (tắt)
3. Đăng nhập và **đổi mật khẩu admin ngay**

### 3.6 Cập nhật phiên bản

```
1. Stop Application Pool
2. Copy file chương trình → C:\inetpub\ChecklistApp\  (giữ appsettings.Production.json)
3. Start Application Pool  →  migration tự động chạy
```

---

## 4. Hướng dẫn sử dụng

### 4.1 Thiết lập ban đầu (SuperAdmin)

```
1. Administration → Departments       → Tạo phòng ban
2. Administration → Users             → Tạo user (tự gán Viewer)
3. Administration → Users → [User] → Roles  → Gán role phù hợp
4. Administration → User Assignments  → Phân công user vào phòng
5. System → SMTP Settings             → Cấu hình email (nếu cần)
6. System → Notification Settings     → Bật thông báo (nếu cần)
```

### 4.2 Tạo biểu mẫu (DepartmentAdmin / SuperAdmin)

```
Checklists → Templates → + New Template
  ├─ Nhập tên, mô tả, chọn phòng ban
  ├─ Chọn tần suất và cấu hình ngày/thứ
  └─ Đặt ngày bắt đầu hiệu lực

→ [Template] → Items → + Add Item
  ├─ Chọn kiểu: Text / Number / Dropdown / Date / OK/NG / Yes/No
  ├─ Cấu hình tiêu chuẩn (Number: min/max; Dropdown: giá trị bất thường)
  └─ Đánh dấu Required nếu cần

→ [Template] → Targets → + Add Target
  └─ Nhập mã, tên đối tượng

→ [Template] → Responsible Users → Assign  (tùy chọn)
  └─ Inspector / Approver / Editor
```

### 4.3 Nhập liệu (Inspector / Supervisor / Admin)

```
Checklists → Templates → [Template] → Calendar
  └─ Nhấn vào ngày → mở trang nhập liệu
       ├─ Nhập giá trị từng mục (bất thường tự đánh dấu đỏ)
       ├─ Save Draft  →  lưu tạm
       └─ Complete    →  hoàn thành target
```

### 4.4 Xử lý bất thường

```
Từ entry bất thường → Add Evidence
  ├─ Nhập người phụ trách, ghi chú, đính kèm file
  ├─ Trạng thái: Open → InProgress → Corrected
  └─ Save
```

### 4.5 Phê duyệt

```
Checklists → Approvals → [Chọn biểu mẫu + tháng]
  ├─ Approve  (comment tùy chọn)
  ├─ Reject   (bắt buộc nhập lý do)
  └─ Revoke   (thu hồi sau khi đã duyệt)
```

### 4.6 Báo cáo

```
Reports → [Loại báo cáo]
  ├─ Đặt bộ lọc: Phòng ban, Biểu mẫu, Khoảng thời gian
  ├─ Apply Filter → xem kết quả phân trang
  └─ Export CSV   → tải toàn bộ dữ liệu
```

---

## Lưu ý vận hành

| Mục | Ghi chú |
|---|---|
| **Sao lưu** | Database + thư mục `uploads/` + `appsettings.Production.json` |
| **File đính kèm** | Lưu trong `uploads/` — không nằm trong database |
| **Lịch sử dữ liệu** | Snapshot bảo toàn config cũ trong dữ liệu đã nhập khi thay đổi Items/Targets |
