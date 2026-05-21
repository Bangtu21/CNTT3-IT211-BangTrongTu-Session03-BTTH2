IT211-Session03-Ex02
1.	Các thành phần có trong HTTP Request
a.	Method: POST
i.	Giải thích:
1.	Dùng để gửi dữ liệu lên server
2.	Dùng để tạo mới tài nguyên
b.	URL: /api/sanpham
i.	Giải thích:
1.	Đây là đường dẫn API để thao tác với sản phẩm
c.	HTTP version: HTTP/1.1
i.	Giải thích:
1.	Đây là phiên bản giao thức mà HTTP đang sử dụng
d.	Header:
i.	HOST
1.	Host: example.com
a.	Giải thích: Xác định domain của server nhận request
ii.	CONTENT-TYPE
1.	Content-Type: application/json
a.	Giải thích: Cho biết dữ liệu gửi lên có định dạng là JSON
iii.	AUTHORIZATION
1.	Authorization: Bearer abc123
a.	Giải thích:
i.	Chứa token xác thực người dùng
ii.	Bearer abc123 là access token
iv.	CONTENT-LENGTH
1.	Content-Length: 48
a.	Giải thích: Kích thước dữ liệu body tính theo type
e.	Body
i.	{"ten": "Laptop", "gia": 15000000, "tonkho":10}
1.	Giải thích: Đây là dữ liệu được gửi lên server
a.	ten: Tên sản phẩm
b.	gia: Giá sản phẩm
c.	tonKho: Số lượng tồn kho

2.	Các thành phần trong HTTP Respone
a.	Status Line: HTTP/1.1 201 Created
i.	Giải thích:
1.	HTTP version: HTTP/1.1
2.	Status code: 201
3.	Status message: Created
b.	Header
i.	Date: Mon, 10 Apr 2025 07:30:00 GMT
1.	Giải thích: Thời gian server trả respone
ii.	Content-Type: application/json
1.	Giải thích: 
iii.	 Location: /api/sanpham/101
1.	Giải thích: Đường dẫn của tài nguyên vừa được tạo
c.	Body
i.	{"id":101, "ten": "Laptop", "gia": 15000000, "tonkho":10}
1.	Giải thích: Dữ liệu sản phẩm sau khi tạo thành công
d.	Mã trạng thái 201 created thuộc nhóm 2xx(Successful)
i.	Ý nghĩa:
1.	Request đã được xử lý thành công
2.	Server đã được tạo mới tài nguyên
3.	Nếu GET sản phẩm không tồn tại
a.	Request GET /api/sanpham/999
b.	Nếu như không tồn tại thì server thường trả về 404 Not found
i.	Giải thích:
1.	Server không tìm thấy tài nguyên có ID 999 tồn tại trong hệ thống
4.	Mã trạng thái khi server gặp lỗi không xác định
a.	Mã trnajg thái thuộc nhóm 5xx sẽ được dùng là 500 Internal Server Error
