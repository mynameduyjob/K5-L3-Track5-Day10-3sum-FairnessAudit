# Đánh giá tác động · A10 DriverFast · capstone

> Bản đánh giá tác động rút gọn cho tình huống học tập, kế thừa hồ sơ Ngày 9 và cập nhật kết quả Ngày 10.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Chủ hệ thống: Trưởng phòng Tuyển dụng tài xế. Phân loại theo hồ sơ tình huống lab: bậc EU CAO, mức Việt Nam THAP, cấp nội bộ CAP_3; trạng thái CHO_PHE_DUYET. Cần Pháp chế xác nhận trước vận hành thực tế.
- Mục đích và quyết định hệ thống đưa ra: DriverFast đề xuất duyệt hoặc từ chối hồ sơ ứng tuyển tài xế dựa trên hồ sơ đã sàng lọc, điểm bài test, loại xe và số vi phạm. Đề xuất kinh doanh Ngày 9 còn muốn tự động từ chối hồ sơ có điểm dưới 0,2, khoảng 18% hồ sơ; đề xuất này khác với mô hình giảm thiểu v2 của Ngày 10 (ba đặc trưng, không tự động từ chối).
- Ai dùng kết quả, có người duyệt trước không: Phòng Tuyển dụng tài xế dùng kết quả; với nhóm điểm thấp, đề xuất tự động từ chối bỏ bước nhân viên tuyển dụng quyết định cuối. Ủy ban Quản trị AI phải phê duyệt CAP_3 sau khi có kiểm định độc lập, AIIA, Pháp chế và thiết kế giám sát con người.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Ứng viên tài xế ở Việt Nam và dự kiến Ba Lan từ tháng 3/2027; dữ liệu huấn luyện hiện chỉ có 977 hồ sơ Việt Nam, chưa đại diện cho ứng viên Ba Lan. Người bị từ chối, người cần việc và hộ gia đình phụ thuộc vào thu nhập đều có thể bị ảnh hưởng.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Hồ sơ DPIA Ngày 6 gồm bản về FaceCheck và SafeScore (fork Ngày 6) và bản nháp về Gợi ý điểm đến (`capstone/dpia-nhap.md`), không có bản nào về DriverFast; vì vậy không lấy luồng dữ liệu hay cơ sở pháp lý cụ thể của các DPIA đó làm bằng chứng cho A10. Chỉ kế thừa phương pháp lập bản đồ dữ liệu, giới hạn mục đích, kiểm soát truy cập, thời hạn lưu giữ, quyền chủ thể và cách ghi nhận rủi ro để lập AIIA riêng cho DriverFast.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Cần lập riêng luồng hồ sơ ứng tuyển, điểm bài test, loại xe và số vi phạm; xác minh cơ sở pháp lý, quyền khiếu nại, giải thích điểm, người quyết định cuối, dữ liệu Ba Lan và nghĩa vụ Pháp chế trước khi mở dịch vụ. Nhãn lịch sử (kiểm định Ngày 7, 977 hồ sơ S1B_APP, chưa phải đầu ra mô hình): tỷ số duyệt theo giới 0,88, theo tuổi 0,77 và theo khu vực 0,66, với nhóm tỉnh lân cận có tỷ lệ duyệt 38% dù điểm test trung bình 73,0. Mô hình giảm thiểu v2 (kiểm định Ngày 10, `ket-qua/v2-cong-bang.md`): DI giới 0,99, tuổi 0,84, khu vực 0,96, nhưng EO tuổi 0,16 (nhóm từ 50 tuổi chỉ n = 40) và PP khu vực 0,23.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Ứng viên đủ năng lực bị từ chối nhầm, mất cơ hội việc làm và thu nhập | Ứng viên tài xế, đặc biệt người có hồ sơ khác với dữ liệu huấn luyện | 3 | 2 | MOT_PHAN |
| Mô hình hoạt động kém trên ứng viên Ba Lan hoặc nhóm tuổi chưa được kiểm định, tạo chênh lệch tỷ lệ duyệt | Ứng viên tại Ba Lan và các nhóm tuổi khác nhau | 3 | 2 | MOT_PHAN |
| Từ chối tự động không có giải thích hoặc kênh khiếu nại, khiến lỗi kéo dài và không được sửa | Ứng viên bị từ chối và hộ gia đình phụ thuộc vào thu nhập | 3 | 2 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền tiếp cận cơ hội việc làm và thu nhập; quyền không bị phân biệt đối xử theo tuổi, giới hoặc nhóm người; quyền được giải thích và được con người xem lại; quyền khiếu nại; quyền riêng tư đối với hồ sơ ứng tuyển và dữ liệu định danh.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Từ chối nhầm và mất cơ hội việc làm | Không bật tự động từ chối; nhân viên tuyển dụng xem xét hồ sơ; kiểm định độc lập trên tập đại diện; cho phép mở lại hồ sơ và khắc phục kết quả sai | Trưởng phòng Tuyển dụng tài xế |
| Chênh lệch giữa quốc gia, tuổi hoặc nhóm người | Trưởng phòng Tuyển dụng tài xế bổ sung dữ liệu đại diện và dừng phát hành nếu tỷ số duyệt theo giới, tuổi hoặc khu vực dưới 0,80; Nhóm Kiểm định mô hình chỉ kiểm tra độc lập kết quả, không sở hữu biện pháp hay phê duyệt | Trưởng phòng Tuyển dụng tài xế |
| Thiếu giải thích và khiếu nại | Thông báo lý do ở mức dễ hiểu, kênh khiếu nại, người xem xét độc lập và SLA xử lý; lưu nhật ký quyết định và thay đổi mô hình | Trưởng phòng Tuyển dụng tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Rủi ro cao còn lại vì quyết định ảnh hưởng trực tiếp tới cơ hội việc làm, dữ liệu Ba Lan chưa có trong tập huấn luyện và tác động của từ chối có thể chỉ đảo ngược một phần.
- Đề xuất: KHONG_CHAP_NHAN
- Điều kiện hoặc lý do: Không phê duyệt đề xuất tự động từ chối hồ sơ điểm dưới 0,2 ở trạng thái hiện tại. Chỉ xem xét lại sau khi có EV-AIIA cập nhật, EV-KD do Nhóm Kiểm định mô hình ký, EV-GS, EV-CN, EV-PC và dữ liệu kiểm định đại diện; Ủy ban Quản trị AI phải xác nhận việc không tự động từ chối và duy trì quyền con người quyết định cuối.
