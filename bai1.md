BÀI 1: Phân tích & Lựa chọn – Thiết kế mô tả Tool tối ưu
Phương án lựa chọn:

Phương án B

Phân tích phương án chọn:

Phương án B là lựa chọn tối ưu vì phần mô tả Tool cung cấp đầy đủ ngữ nghĩa nghiệp vụ, mục đích sử dụng, tham số đầu vào và điều kiện thực thi. Đây là những thông tin quan trọng để LLM lựa chọn đúng Function Calling trong Spring AI.

Đối với getRoomAvailability, mô tả chỉ rõ công cụ dùng để kiểm tra phòng trống, đồng thời xác định rõ các tham số checkInDate, checkOutDate và roomType. Đặc biệt, định dạng ngày yyyy-MM-dd và ví dụ loại phòng giúp LLM có cơ sở để trích xuất dữ liệu từ yêu cầu tự nhiên của người dùng và tạo arguments phù hợp với schema của Tool.

Ngoài ra, mô tả còn nêu rõ kết quả của Tool là trạng thái phòng và đơn giá mỗi đêm. Điều này giúp LLM hiểu được vai trò của Tool và biết khi nào cần sử dụng kết quả để thực hiện bước tiếp theo.

Đối với calculateTotalPrice, mô tả xác định rõ đây là Tool dùng để tính tổng chi phí lưu trú, nhận roomType và numberOfDays. Điều kiện numberOfDays phải lớn hơn 0 cũng giúp hạn chế việc LLM truyền tham số không hợp lệ. Quan trọng hơn, câu mô tả cho biết Tool này được gọi sau khi đã xác định loại phòng và số ngày lưu trú, giúp LLM phân biệt thứ tự xử lý giữa hai công cụ.

Trong cơ chế Function Calling, LLM dựa vào tên Tool, description và schema của các tham số để lựa chọn Tool cũng như sinh arguments. Vì vậy, description càng rõ ràng và tập trung vào nghiệp vụ thì khả năng LLM chọn đúng Tool và truyền đúng tham số càng cao.

Phân tích các phương án loại trừ:

Phương án A – Không tối ưu

Mô tả của phương án A quá ngắn:

"Check phòng trống khách sạn"
"Tính toán giá tiền phòng"

Mặc dù con người có thể hiểu được chức năng cơ bản, LLM có thể thiếu thông tin để xác định chính xác khi nào gọi Tool, cần những tham số nào và dữ liệu đầu vào phải có định dạng ra sao.

Ví dụ, getRoomAvailability không mô tả rõ cần checkInDate, checkOutDate, roomType hay định dạng ngày. Trong khi đó, calculateTotalPrice cũng không mô tả rõ ý nghĩa của numberOfDays hoặc điều kiện giá trị hợp lệ.

Rủi ro là khi người dùng yêu cầu như "Đặt phòng Deluxe từ ngày 20/08 đến 23/08", LLM có thể tạo arguments thiếu trường, hiểu sai số ngày hoặc thậm chí lựa chọn Tool không chính xác nếu các Tool khác trong hệ thống có mô tả tương tự.

Phương án C – Không tối ưu

Phương án C cung cấp nhiều thông tin nhưng chủ yếu là chi tiết kỹ thuật triển khai, chẳng hạn:

BookingService
room_status
MySQL
JPA
kiểu dữ liệu String, int, double
cách truy vấn database.

Các thông tin này không giúp LLM hiểu tốt hơn về mục đích nghiệp vụ của Tool. LLM không cần biết Tool sử dụng JPA hay truy vấn bảng MySQL nào để quyết định có nên gọi Tool hay không.

Đặc biệt, việc mô tả calculateTotalPrice là "trả về kiểu double đại diện cho tích của đơn giá phòng nhân với số ngày" thiên về cách triển khai hơn là ngữ cảnh nghiệp vụ. Description nên tập trung vào Tool làm gì, dùng trong trường hợp nào và cần những dữ liệu gì, thay vì mô tả nội bộ implementation.

Kết luận:

Phương án B là tối ưu nhất vì cân bằng được ba yếu tố quan trọng của Function Calling:

Mô tả rõ mục đích nghiệp vụ của Tool.
Xác định rõ tham số và định dạng dữ liệu đầu vào.
Nêu điều kiện/ngữ cảnh sử dụng, giúp LLM lựa chọn đúng Tool và thực hiện chuỗi gọi Tool theo đúng nghiệp vụ.