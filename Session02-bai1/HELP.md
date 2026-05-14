Phần 1 - Phân tích logic:
Nguyên nhân gốc nằm ở dòng: return products.toString();
Sai định dạng dữ liệu (Format Mismatch): Khi bạn gọi .toString() trên một List<Product>,
Java sẽ trả về một chuỗi văn bản (String) theo định dạng mặc định của lớp ArrayList và lớp Product 
(ví dụ: [Product@123, Product@456]). 
Đây không phải là định dạng JSON chuẩn mà các ứng dụng Frontend hay Mobile có thể hiểu được.

Mất cấu trúc dữ liệu: JSON yêu cầu các cặp key-value (như {"id": "HP001", ...}). 
Trong khi đó, toString() chỉ là một chuỗi ký tự thô.

HTTP Content-Type: Khi bạn trả về một String, Spring Boot thường mặc định thiết lập Header Content-Type là text/plain. 
Các ứng dụng Client thường mong đợi application/json để kích hoạt bộ giải mã (parser) tự động.