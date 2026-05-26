# BTTH01: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## Câu 1: Khái niệm Web Service

**Web Service** là thành phần phần mềm có thể được gọi qua mạng (thường qua HTTP/HTTPS) bởi ứng dụng khác, dùng các chuẩn mở (HTTP, XML, JSON...) để trao đổi dữ liệu. Đặc điểm chính:

- Giao tiếp qua mạng, độc lập nền tảng (ngôn ngữ, hệ điều hành)
- Liên kết lỏng (loose coupling): client không cần biết chi tiết triển khai bên server

**Ví dụ thực tế:**

1. API thời tiết — app di động lấy nhiệt độ, độ ẩm theo thành phố
2. Cổng thanh toán — website gọi VNPay, PayPal xử lý giao dịch
3. Dịch vụ bản đồ — ứng dụng gọi Google Maps API định vị, chỉ đường
4. Gửi SMS/Email — hệ thống gọi Twilio, SendGrid gửi thông báo
5. Tích hợp nội bộ — ERP và CRM đồng bộ đơn hàng, khách hàng

---

## Câu 2: So sánh SOAP và REST

| Tiêu chí | SOAP | REST |
|----------|------|------|
| Giao thức truyền tải | Không bắt buộc HTTP; có thể SMTP, JMS... (thực tế hay dùng HTTP) | Chủ yếu HTTP/HTTPS |
| Định dạng dữ liệu chính | XML (SOAP Envelope, Body) | JSON (phổ biến), cũng có thể XML, text... |
| Trạng thái (stateful/stateless) | Có thể stateful (WS-*); thường stateless | Stateless — mỗi request mang đủ ngữ cảnh |
| Tính dễ dàng triển khai | Phức tạp hơn (WSDL, envelope, namespace) | Đơn giản hơn (URI + GET/POST/PUT/DELETE) |

---

## Câu 3: Chuyển đổi JSON sang XML

**Dữ liệu JSON (đề bài):**

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

**XML tương ứng:** xem file [`sinhvien.xml`](sinhvien.xml).

---

## Câu 4: Ưu điểm JSON so với XML (Web Service)

1. **Nhẹ hơn** — ít ký tự thừa, truyền tải nhanh hơn, phù hợp API và mobile.
2. **Dễ đọc/ghi** — cấu trúc key-value, mảng đơn giản, thuận tiện debug.
3. **Tích hợp tốt với JavaScript** — `JSON.parse()` trên trình duyệt, phù hợp REST hiện đại.
4. **Kiểu dữ liệu rõ** — số, boolean, null; XML chủ yếu là chuỗi cần chuyển đổi thêm.
