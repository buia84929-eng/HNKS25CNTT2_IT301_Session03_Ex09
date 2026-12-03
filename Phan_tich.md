Phân tích và thiết kế: tra cứu giao dịch theo mã

1. Input / Output

- Hàm find_transaction
Đầu vào (kiểu dữ liệu) : codes(list[str]), target(str), index(int)
Trả về khi hợp lệ : Vị trí đầu tiên tìm thấy
Trả về trong các bẫy : Chuẩn hóa mã, mã trùng lấy vị trí đầu tiên, list rỗng hoặc không tìm thấy trả -1

- Hàm count_matches
Đầu vào (kiểu dữ liệu) : codes(list[str]), target(str), index(int) 
Trả về khi hợp lệ : Số lần mã xuất hiện
Trả về trong các bẫy : Đếm mã sau chuẩn hóa, list rỗng hoặc không tìm thấy trả 0

- Hàm search_message
Đầu vào (kiểu dữ liệu) : codes(list[str]), target(str)
Trả về khi hợp lệ : Thông báo mã và số dòng tìm thấy
Trả về trong các bẫy : Cảnh báo mã trùng, mã trống hoặc không tìm thấy
		
2. Ba câu hỏi kiểm tra
- Câu hỏi : find_transaction
Cơ sở : Hết list trả -1, tìm thấy trả index
Phần ghép : Trả về kết quả tìm ở vị trí tiếp theo
Tiến về cơ sở : Tăng index lên 1

- Câu hỏi : count_matches
Cơ sở : Hết list trả 0	
Phần ghép : Cộng kết quả hiện tại (0 hoặc 1) với kết quả đệ quy
Tiến về cơ sở : Tăng index lên 1

3. Cắt list và truyền vị trí
- Cách : codes[1:]
Số phần tử bị sao chép với n giao dịch : Sao chép n(n - 1)/2 phần tử nếu duyệt hết
- Cách : index
Số phần tử bị sao chép với n giao dịch : Sao chép 0 phần tử 
	
4. Chạy tay find_transaction(["A", "B", "C"], "C")
- Lời gọi 1 
index : 0 
mã xét : A
trả về : 2

- Lời gọi 2
index : 1 
mã xét : B
trả về : 2

- Lời gọi 3 
index : 2 
mã xét : C
trả về : 2

5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch
-   index = 599 (đỉnh stack)
    index = 598
    index = 597
    ...
    index = 1
    index = 0 (đáy stack)

- Có 600 lời gọi trên stack, lần lượt trả về 599
- Với 5.000 giao dịch, nếu phải duyệt hết sẽ gặp RecursionError do vượt giới hạn đệ quy mặc định
- Giải pháp: Sử dụng vòng lặp khi xử lý dữ liệu lớn

6. Độ phức tạp
- Hàm : find_transaction
- Thời gian : O(n)
- Bộ nhớ phụ : O(n)

- Hàm : count_matches
- Thời gian : O(n)
- Bộ nhớ phụ : O(n)

- Hàm : search_message
- Thời gian : O(n)
- Bộ nhớ phụ : O(n)