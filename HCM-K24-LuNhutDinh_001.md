# Câu 1: Thiết kế cấu hình & tính lỏng lẻo

- Giải pháp thiêt kế cấu hình:
- Cấu hình với Spring Profile để chuyển đổi linh hoạt giữa mô hình Local với Cloud
- Sử dụng cơ chế DI (Dependencies Injection) để tiêm các Bean thông qua các lớp trừu tượng để dễ dàng chuyển đổi giữa
các model

- Giải thích nguyên lý kiến trúc tầng trừu tượng giúp việc thay đổi mô hình AI đơn giản hơn và tránh việc phải chỉnh sửa
các cấu hình bị lặp lại khi kết nối đến các mô hình thông qua Spring AI

# Câu 2: Giải pháp trích xuất cấu trúc hóa đơn & xử lý lỗi nghiệp vụ
a)
	•	Cấu hình tempeture mức 0.3 để giảm thiểu tính sáng tạo của model
	•	Sau khi nạp tài liệu doanh nghiệp vào model sẽ có 1 danh sách các vector, viết các prompt nhằm đảm bảo việc
AI không được phép sáng tạo câu trả lời nếu như không có vector nào gần với vector trong danh sách mà phải đưa
về một câu trả lời phù hợp
	•	Thiết kế các input đi kèm với đủ 5 thành phần kèm theo ràng buộc chặt chẽ (Role - Goal - Context - Constraint - Format ), nhằm đảm bảo việc
AI không thiết kế sai cấu trúc

b)
	•	Thiết kế input yêu cầu việc AI phải xử lý và format các ngoại lệ theo chuẩn RESTfuls API của dự án và trả về lỗi phù hợp khi thiếu các trường phù hợp hoặc sai định dạng ngày tháng, kèm theo việc bắt các Global Exception trong java

# Câu 3: Luồng hoạt động AI Agent và bảo mật Function Calling
a)
	•	Người dùng gửi câu hỏi -> Kiểm tra tính hợp lệ của câu hỏi (Kiểm tra quyền hạn người dùng, input hợp lệ hay không?, ...) -> Phân tích và tạo input phù hợp (nhằm tiết kiệm token và tối ưu input) -> Nạp input vào AI -> AI dựa trên input truy vấn vào database
	•	-> Nếu có kết hợp cơ chế Stream API trả về câu trả lời đầy đủ thông tin cần thiết cho người dùng
	•	-> Không có thì trả về thông báo “Không tìm thấy hóa đơn …"

b)
	•	Nhằm giảm thiểu rủi ro truy vấn trái phép hoặc mã hóa đơn không đúng chuẩn quy định theo em có những cách như sau:
	◦	Kiểm tra chặt chẽ các điều kiện và quyền hạn của người truy vấn trước khi đưa input vào AI
	◦	Validate chặt chẽ cấu trúc mã hóa đơn ( có thể dùng if else kết hợp với regex )
	◦	Trong tài liệu mô tả để nạp vào AI tạo ra vector phù hợp, nên đưa thêm các quy định nghiệp vụ của chương trình như ( tiền tố mã hóa đơn bắt đầu bằng INV- )

# Câu 4: Kiến trúc RAG, chiến lược Chunking & phòng chống hallucination
a)
	•	Với các chính sách có đề mục rõ ràng, nên chia nhỏ các đề mục thành các phần văn bản phù hợp để nạp vào AI thay vì đưa hết toàn bộ tài liệu vào trong AI gây ra tình trạng vỡ ngữ cảnh và ảo giác
	•	Với các đề mục có số lượng text quá lớn thì nên chia nhỏ theo các thông tin trọng tâm và quan trọng nhất của đề mục đó cũng như giữa các đề mục sẽ có sự liên kết với nhau

b)
	•	Ban đầu lập trình viên sẽ nạp các dữ liệu liên quan đến tài liệu của doanh nghiệp, hoặc các tài liệu cần thiết và chuyển nó thành một mảng gồm các tọa độ phù hợp dựa dùng công thức tích vô hướng Cosine Similarity
	•	Khi người nhập input -> gửi request sẽ có một bộ xử lý và định dạng lại câu trả lời của người dùng cho phù hợp và chuyển tiếp cho mô hình AI xử lý
	•	Sau đó AI sẽ dựa trên câu trả lời đó và tính toán tọa độ phù hợp
	•	Các vector gần nhau nhất sẽ có các câu trả lời gần chính xác nhất mà người dùng đang cần
	•	Nếu như không có vector nào gần với câu hỏi của người dùng để đảm bảo được việc AI sẽ không bị ảo giác thì có cách xử lý như sau (cho từng tình huống):
	◦	Thứ nhất: nếu như đây là một câu hỏi liên quan đến chính sách công ty (hay những thông tin mang tính nội bộ doanh nghiệp) và không có vector phù hợp thì AI nên trả về một thông báo “Không tìm thấy” hay thông báo phù hợp khác
	◦	Thứ hai: nếu như đây là một câu hỏi có khả năng tham khảo được thì AI sẽ tìm kiếm thông tin trên wiki hoặc các nguồn tài liệu chính thống để đưa ra câu trả lời phù hợp cho người dùng
-> Nhưng bắt buộc để giảm thiểu được tính ảo giác của AI phải có cấu hình phù hợp (ví dụ: tempeture: 0.3) cũng như là ràng buộc phù hợp trong prompt khi đưa vào AI
