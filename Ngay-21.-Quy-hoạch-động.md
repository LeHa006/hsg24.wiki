[De quy hoach dong.docx](https://github.com/user-attachments/files/22307938/De.quy.hoach.dong.docx)

Quy hoạch động (Dynamic Programming - DP), một trong những kỹ thuật mạnh mẽ và quan trọng nhất trong lập trình thi đấu và khoa học máy tính.
Quy hoạch động là gì? Một cách tiếp cận trực quan.
Quy hoạch động là một phương pháp giải quyết các bài toán phức tạp bằng cách chia chúng thành các bài toán con đơn giản hơn. Điểm mấu chốt là nó lưu trữ lại kết quả của các bài toán con để tránh phải tính toán lại chúng nhiều lần.
Hãy tưởng tượng bạn cần tính số Fibonacci thứ 5 (F(5)). Một hàm đệ quy thông thường sẽ hoạt động như thế này:
Bạn thấy rằng F(3) được tính 2 lần, F(2) được tính 3 lần. Đây là một sự lãng phí cực lớn.
Quy hoạch động giống như một người thông minh có một cuốn sổ tay. Khi tính F(3) lần đầu tiên, người đó sẽ ghi kết quả vào sổ. Lần sau khi cần F(3), thay vì tính lại từ đầu, người đó chỉ cần tra sổ. Đó chính là bản chất của DP: ghi nhớ để tối ưu.
Hai đặc tính cốt lõi
Một bài toán có thể giải bằng DP nếu nó thỏa mãn hai điều kiện sau:
1.	Các bài toán con gối nhau (Overlapping Subproblems): Cùng một bài toán con được giải quyết nhiều lần. Đây chính là lý do việc "ghi nhớ" trở nên hiệu quả.
2.	Cấu trúc con tối ưu (Optimal Substructure): Lời giải tối ưu của bài toán lớn có thể được xây dựng từ lời giải tối ưu của các bài toán con.
Hai phương pháp tiếp cận chính
1.	Top-Down (Từ trên xuống) với Ghi nhớ (Memoization):
o	Đây là phương pháp "đệ quy có ghi nhớ".
o	Bạn viết một hàm đệ quy như bình thường, nhưng thêm một mảng hoặc map để lưu kết quả.
o	Trước khi tính, kiểm tra xem kết quả đã có trong bộ nhớ chưa. Nếu có, trả về ngay. Nếu chưa, tính toán, lưu lại rồi trả về.
2.	Bottom-Up (Từ dưới lên) với Bảng (Tabulation):
o	Đây là phương pháp khử đệ quy.
o	Bạn tạo một bảng (thường là mảng 1D hoặc 2D) để lưu kết quả.
o	Bạn bắt đầu giải các bài toán con nhỏ nhất trước, sau đó dùng kết quả đó để xây dựng lời giải cho các bài toán lớn dần, cho đến khi giải được bài toán ban đầu.
________________________________________
Các bài toán minh họa kinh điển
1. Dãy Fibonacci
•	Bài toán: Tìm số Fibonacci thứ n.
•	Phân tích:
o	Trạng thái DP: dp[i] là số Fibonacci thứ i.
o	Công thức truy hồi: dp[i] = dp[i-1] + dp[i-2].
o	Cơ sở: dp[0] = 0, dp[1] = 1.
•	Code (Bottom-Up):
C++
<img width="2556" height="1332" alt="a" src="https://github.com/user-attachments/assets/ef617378-1983-4fb0-8b5a-c916e6641997" />

Bài 3:
[[text](url)](https://viblo.asia/p/bai-toan-cai-tui-va-nhung-ung-dung-xung-quanh-no-maGK7Nke5j2)

•	Phân tích:
o	Trạng thái DP: dp[i][j] là giá trị lớn nhất có thể đạt được khi xét i đồ vật đầu tiên với sức chứa túi là j.
o	Công thức truy hồi: Tại mỗi đồ vật i, ta có 2 lựa chọn:
1.	Không lấy vật i: dp[i][j] = dp[i-1][j].
2.	Lấy vật i (nếu có thể): dp[i][j] = v[i] + dp[i-1][j - w[i]]. Ta sẽ chọn phương án tốt hơn: dp[i][j] = max(dp[i-1][j], v[i] + dp[i-1][j - w[i]]).


