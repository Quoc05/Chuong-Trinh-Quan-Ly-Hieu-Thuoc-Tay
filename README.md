# 💊 Hệ Thống Quản Lý Hiệu Thuốc Tây Thiên Lương

> **Môn học:** Phát triển Ứng dụng (Lớp DHKTPM19ATT — Khoa CNTT, Đại học Công nghiệp TP.HCM - IUH)  
> **Nhóm thực hiện:** Nhóm 07

Ứng dụng quản lý bán hàng, kho dược và nhân sự chuyên biệt cho nhà thuốc, xây dựng bằng **Java (Swing/JavaFX + FlatLaf)** kết nối **Microsoft SQL Server (JDBC)**, đi kèm **Website Hướng dẫn sử dụng (`Web_HDSD` - HTML5/CSS3)** phân quyền trực quan theo vai trò người dùng.

---

## ✨ Tính năng chính

- **Bán hàng tại quầy (POS) & Đơn thuốc (ETC/OTC):** Phân tách quy trình bán thuốc kê đơn (lưu thông tin bác sĩ/đơn thuốc) và không kê đơn; hỗ trợ thanh toán **Dynamic QR Code** và xuất hóa đơn/báo cáo Excel (`Apache POI`).
- **Quản lý kho chuẩn FEFO & Cảnh báo 3 tầng:** Tự động ưu tiên xuất kho lô thuốc có hạn dùng gần nhất (**First Expired, First Out**), tích hợp cảnh báo real-time: Hết hàng, Dưới mức tồn tối thiểu, và Cận hạn sử dụng (`< 30 ngày`).
- **Dashboard Thống kê Đa luồng:** Hiển thị KPI doanh thu, tỷ lệ tồn kho, lịch sử hóa đơn và tự động cập nhật dữ liệu nền bằng Multi-threading.
- **Bảo mật & Khôi phục mật khẩu:** Kiểm soát đầu vào bằng Regex, khôi phục mật khẩu qua **Email OTP (`javax.mail`)**.
- **Website Hướng Dẫn Sử Dụng (`Web_HDSD`):** Tài liệu hướng dẫn thao tác từng bước bằng HTML/CSS phân theo 2 nhóm người dùng (Nhân viên bán hàng & Quản lý).

---

## 🛠️ Công nghệ sử dụng

- **Ngôn ngữ & UI Desktop:** Java, Swing / JavaFX, FlatLaf UI
- **Cơ sở dữ liệu:** Microsoft SQL Server, JDBC (`mssql-jdbc`)
- **Tiện ích & Giao thức:** Multi-threading, `javax.mail` (OTP Email), Apache POI (Xuất Excel)
- **Tài liệu Web HDSD:** HTML5, CSS3

---

## 👥 Nhóm thực hiện (Nhóm 07 — DHKTPM19ATT)

- **Nguyễn Văn Quốc** (MSSV: 23645971) — Business Analyst, Thiết kế quy trình FEFO/Dashboard, Lập trình Module & Biên soạn Website HDSD (`Web_HDSD`)
- **Nguyễn Trần Trọng Huy** (MSSV: 23671451)
- **Nguyễn Văn Trọng** (MSSV: 23728381)
- **Phan Hoàng Nhật Huy** (MSSV: 23681041)
