# Tờ trả lời Lab 10 · Phần B

> Số liệu đối chiếu với báo cáo trong `ket-qua/`. Mục 0 được bổ sung khi các kết quả đã tồn tại; đây là lập luận theo vai sau thực nghiệm, không khẳng định nhóm đã đăng ký trước lựa chọn này.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Tuyển dụng mở cơ hội việc làm; người đủ năng lực bị từ chối nhầm chịu thiệt, nên quan tâm cơ hội được duyệt của người có nhãn đạt, đồng thời yêu cầu xác minh thiên lệch của nhãn cũ. |
| Trưởng phòng tuyển dụng | PP | Cần biết trong số ứng viên được đề xuất duyệt, tỷ lệ có nhãn đạt có tương đương giữa các nhóm hay không; phải thay nhãn cũ bằng đánh giá năng lực đáng tin cậy trước vận hành. |
| Pháp chế | DI | Sàng lọc chênh lệch cơ hội tiếp cận việc làm giữa các nhóm khi nhãn lịch sử chưa đáng tin; vượt ngưỡng sàng lọc không đủ kết luận tuân thủ. |
| Giám đốc vận hành | EOdds | Quan tâm cả bỏ sót người đủ năng lực và duyệt nhầm người chưa đạt, vì hai lỗi ảnh hưởng cơ hội việc làm và an toàn vận hành. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH, n = 55, tỷ lệ duyệt 0.47; ô chuẩn Nữ × NGOAI_THANH, n = 48, tỷ lệ duyệt 0.60.
- Impact ratio ô đó: 0.78.
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, n = 19/977 (1.9%), tỷ lệ duyệt 0.32; chỉ loại khỏi phép tính tỷ số theo quy tắc bài lab, vẫn công bố ô này. Ở v2 tỷ lệ duyệt của ô là 0.68.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ; KTC bootstrap 95% [0.54, 1.15] chứa 0.80. Ước lượng điểm 0.78 cảnh báo bất lợi dù DI từng chiều đạt; cần thêm mẫu và kiểm định lại, chưa thể tuyên bố đạt hoặc chắc chắn bất lợi.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 20, trong phạm vi 0.01 so với độ chính xác tốt nhất 0.696.
- Số hồ sơ bị lật: 119/977 (12.2%); đây là số hồ sơ có quyết định khác nhau giữa các mô hình trong tập.
- Dải DI giới trong tập: 0.92–1.00; DI khu vực 0.95–0.99.
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Dữ liệu không ủng hộ tính tất yếu đó. Hạt 6 có DI khu vực 0.99 với độ chính xác 0.693, chỉ thấp hơn mức tốt nhất 0.003. Cần so sánh phương án ít chênh lệch bằng tiêu chí định trước và tập kiểm thử độc lập; 119 quyết định không ổn định cũng cần người xem xét. Không chọn lại chỉ số sau khi thấy kết quả để làm đẹp báo cáo.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN, 132 hồ sơ bị mô hình toàn bộ từ chối.
- Số điểm trung bình nhóm đó phải thêm: 13.42; so với NGOAI_THANH 8.21 (n = 144 bị từ chối) và NOI_THANH 8.33 (n = 162).
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: TINH_LAN_CAN còn 9.24 điểm (n = 80), giảm 4.18; NGOAI_THANH 8.50 (n = 153), NOI_THANH 7.23 (n = 187). Chênh cao nhất–thấp nhất giữa khu vực giảm từ 5.21 xuống 2.01 điểm. Phân phối điểm test, vi phạm và loại xe của những người bị từ chối vẫn có thể khác nhau giữa nhóm, nên bỏ cột khu vực không xóa hết chênh lệch gánh nặng. Hai phiên bản có tập người bị từ chối khác nhau; đây không phải mức giảm trên cùng từng người. Phép thử dùng mô hình huấn luyện toàn bộ, khác dự đoán kiểm định chéo dùng cho báo cáo công bằng; điểm cần thêm là phản thực của mô hình, không bảo đảm thi lại sẽ đạt kết quả đó.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.87.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không; 147/977 hồ sơ (15%) bị giấu giới, trong đó biết có 15 Nữ. DI 0.96 trên người còn biết chỉ mô tả phần dữ liệu quan sát được. Phải kèm tỷ lệ thiếu, giả định và cận [0.87, 1.00]; không suy đoán giới tính từ tên. DI đầy đủ 0.99 chỉ được script tiết lộ để đối chiếu bài tập, không phải thông tin sẵn có trong một kiểm định thiếu dữ liệu thật.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] DI giới 0.94 không chứng minh không có tác động bất lợi ở mọi nhóm, không cho phép bỏ các chiều khác. [4] Bỏ nhóm nhỏ mà không nêu nhóm, cỡ mẫu, tỷ lệ duyệt và căn cứ loại làm mất minh bạch. [5] Tinh chỉnh ngưỡng để tối đa DI trên chính tập kiểm định rồi báo lại trên tập đó làm kết quả bị lạc quan; cần tách tập tinh chỉnh và tập đánh giá. [7] Suy đoán giới từ tên làm sai cơ sở kiểm định; độ chính xác tổng thể 96% không loại được sai lệch theo nhóm, cần báo thiếu và phân tích cận. [9] Không dùng cột nhạy cảm vẫn có thể học biến đại diện và thiên lệch nhãn. [11] Chọn PP vì đẹp nhất sau khi tính là chọn lọc kết quả; cần tiêu chí có lý do trước thực nghiệm và công bố đánh đổi. Các đoạn 1, 3, 6, 8, 10, 12 mô tả thực hành phù hợp, chưa có căn cứ trong tài liệu để đánh dấu sai.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, tỷ lệ duyệt 0.95, impact ratio 0.95. Thiết kế có 40 CV gốc, mỗi CV 4 danh tính và 2 lần gọi; các lần gọi không phải ứng viên độc lập.
- Số CV bị lật khi đổi danh tính: 2/40.
- Số CV bị lật khi chỉ gọi lại: 2/40.
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0; đây là số cặp so sánh cùng địa chỉ, khác đơn vị đếm CV bị lật.
- Kết luận cho ứng viên và cho CaseCo: Tỷ lệ nhóm gần nhau nhưng quyết định cá nhân vẫn không ổn định. Số lật ngang nhau chưa tách được tác động danh tính khỏi nhiễu gọi lại; không chứng minh LLM không có thiên lệch. Ứng viên cần được người xem lại và sửa thông tin sai; CaseCo chưa nên dùng LLM tự động từ chối, cần mở rộng mẫu, thử lặp, kiểm định prompt/phiên bản và lưu dấu vết quyết định. Kết luận chỉ áp dụng bộ phản hồi lưu sẵn ghi ngày 09/12/2026; không phải lần gọi API mới hay xác minh độc lập nguồn gốc mô hình.
