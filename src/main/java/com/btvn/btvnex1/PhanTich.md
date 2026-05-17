Tại sao Client không thể phân tích cú pháp (Parse)?
Sai định dạng dữ liệu (Data Format): Hàm products.toString() trong Java sẽ gọi hàm toString() của lớp 
ArrayList, kết quả trả về là một chuỗi. 
Đây là định dạng chuỗi thuần túy của Java (String representation), không phải là định dạng 
JSON chuẩn.

Client bị "lỗi" bởi Content-Type: Do kiểu trả về của hàm là String, Spring Boot sẽ cấu hình 
Header Content-Type trong HTTP Response là text/plain hoặc text/html. Khi các ứng dụng Client 
(Frontend/Mobile) cố gắng parse chuỗi này thành JSON Object/Array, thư viện parse JSON sẽ tung lỗi 
(Crash hoặc trả về rỗng) vì cấu trúc dấu ngoặc và dữ liệu không hợp lệ.




