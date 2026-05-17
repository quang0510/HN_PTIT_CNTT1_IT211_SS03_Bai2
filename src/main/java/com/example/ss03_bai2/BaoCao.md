# Bài tập 2: HTTP Request / Response và các thành phần

Mục tiêu: Hiểu cấu trúc HTTP message, các method và status code.

Checklist
- [x] Liệt kê và giải thích các thành phần của HTTP Request (method, URL, headers, body).
- [x] Liệt kê và giải thích các thành phần của HTTP Response; xác định nhóm của mã trạng thái 201.
- [x] Trả lời trạng thái HTTP khi client GET /api/sanpham/999 mà sản phẩm không tồn tại, kèm giải thích.
- [x] Trả lời mã trạng thái 5xx phù hợp khi server gặp lỗi xử lý không xác định, kèm giải thích.

## 1) Thành phần của HTTP Request (theo ảnh đề bài)

- Request line:
  - Method: `POST` — hành động client muốn thực hiện (ở đây gửi dữ liệu để tạo resource).
  - Request-URI: `/api/sanpham` — đường dẫn trên server tới resource.
  - HTTP version: `HTTP/1.1` — phiên bản giao thức.
- Headers:
  - `Host: example.com` — tên host (và port nếu có); bắt buộc trong HTTP/1.1 để phân biệt virtual hosts.
  - `Content-Type: application/json` — định dạng dữ liệu trong body (ở đây là JSON).
  - `Authorization: Bearer abc123` — thông tin xác thực; kiểu Bearer thường là token (ví dụ OAuth2/JWT).
  - `Content-Length: 48` — số byte của body, dùng để server biết đọc bao nhiêu byte.
- Dòng trống (blank line) — phân tách giữa headers và body.
- Message body (payload):
  - `{"ten":"Laptop","gia":15000000,"tonkho":10}` — nội dung JSON gửi lên.

Ghi chú: Host + Request-URI hợp thành URL đầy đủ (ví dụ `http://example.com/api/sanpham`). Authorization có thể bị bỏ nếu API public hoặc dùng cookie/sessions thay token.

## 2) Thành phần của HTTP Response và nhóm mã 201

- Status line:
  - `HTTP/1.1 201 Created` — phiên bản HTTP, mã trạng thái (201), reason phrase (Created).
- Headers:
  - `Date: Mon, 10 Apr 2025 07:30:00 GMT` — thời gian server tạo response.
  - `Content-Type: application/json` — định dạng body trả về.
  - `Location: /api/sanpham/101` — URL của resource vừa tạo (thường kèm theo khi trả 201).
- Dòng trống.
- Message body:
  - `{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}` — representation của resource vừa tạo.

Về mã 201: 201 thuộc nhóm 2xx (Success). Cụ thể `201 Created` nghĩa là request đã thành công và server đã tạo một resource mới. Thông thường kèm header `Location` chỉ URL của resource mới.

## 3) Nếu client GET /api/sanpham/999 nhưng sản phẩm không tồn tại

- Mã trạng thái phù hợp: `404 Not Found`.
- Giải thích: Khi client yêu cầu một resource cụ thể và server không tìm thấy resource tương ứng với URI đó, server nên trả `404 Not Found` (thuộc nhóm 4xx — Client Error) để báo rằng resource không tồn tại. Một số API có thể trả khác (ví dụ 200 với body rỗng hoặc JSON lỗi) nhưng thao tác REST chuẩn là trả 404 cho đường dẫn resource không tồn tại.

## 4) Khi server gặp lỗi xử lý không xác định -> mã 5xx nên dùng?

- Mã khuyến nghị: `500 Internal Server Error`.
- Giải thích: Nhóm 5xx là Server Error (lỗi phía server). Khi server gặp lỗi nội bộ không dự đoán được (vd. exception không xử lý), chuẩn dùng `500` để báo lỗi chung. Các mã 5xx khác có ý nghĩa cụ thể hơn (501, 502, 503, 504) cho trường hợp server không hỗ trợ, gateway bị lỗi, hoặc service không khả dụng.

---

## Ví dụ raw HTTP request / response (đầy đủ)

Request (client gửi):

```
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{"ten":"Laptop","gia":15000000,"tonkho":10}
```

Response (server trả khi tạo thành công):

```
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101

{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}
```

Nếu GET /api/sanpham/999 mà không tồn tại, server nên trả:

```
HTTP/1.1 404 Not Found
Content-Type: application/json

{"error":"Product not found","id":999}
```

Nếu server bị lỗi nội bộ không xác định:

```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{"error":"Internal Server Error"}
```

---

Nếu bạn muốn tôi tạo thêm ví dụ mã (ví dụ Spring Boot controller) để minh họa trả 201/404/500, hãy nói rõ muốn ngôn ngữ nào (Java/Spring Boot, Node/Express, v.v.).

