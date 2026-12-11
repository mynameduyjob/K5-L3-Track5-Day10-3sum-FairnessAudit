# TEAM · Track 5 · Day 10

- **Tên nhóm** 3sum
- **Lớp** L3 - Track 5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:** Chưa được phân công; không tự xác nhận đã có đọc chéo bên ngoài.

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenhung1901 | | | TV1: Chu trình 1 soát F01–F10; xây dựng và kiểm định mô hình DriverFast v1/v2, chọn chỉ số công bằng trước giảm thiểu, ghi báo cáo kiem-dinh.md và bàn giao kết quả cho TV2–TV3. |
| 2 | mynameduyjob | Phạm Duy Đức | 2A202603611 | TV2: Chu trình 2 tính tay 20 ứng viên (`tinh-tay.md`); Chu trình 3 viết thư từ chối H01232 (`thu-tu-choi.md`); hoàn thiện `lab-10.md`, `model-card.md` đủ 10 mục cho DriverFast v2, đối chiếu và hợp nhất các mục Ngày 2–10 của `charter-v0.md` và phiếu soát chéo `checkpoint-2.md`. |
| 3 | buiquyanh9-ai | | | TV3: Phụ trách Lab 10 Phần B (giao thoa, Rashomon, khiếu nại, thiếu nhân khẩu học, rà soát báo cáo nhà cung cấp và kiểm định LLM); kế thừa hồ sơ Capstone Ngày 9 và DPIA Ngày 6, đối chiếu A10 với model card và Checkpoint 2. |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

Bảng dưới là phân công dự kiến theo kế hoạch ba thành viên, không xác nhận lại hoạt động đã diễn ra trên lớp. Người trình bày Checkpoint 2 dự kiến: `nguyenhung1901`.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | nguyenhung1901 | mynameduyjob | buiquyanh9-ai |
| Chu trình 2 · Đo công bằng | mynameduyjob | buiquyanh9-ai | nguyenhung1901 |
| Chu trình 3 · Thư từ chối | buiquyanh9-ai | nguyenhung1901 | mynameduyjob |
| Lab 10 | nguyenhung1901 | buiquyanh9-ai | mynameduyjob |
| Checkpoint 2 | mynameduyjob | buiquyanh9-ai | nguyenhung1901 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @buiquyanh9-ai

- Việc đã làm: Hoàn thiện tờ trả lời Phần B từ bảy đầu ra JSON; đối chiếu giao thoa, Rashomon, gánh nặng khiếu nại, cận DI khi thiếu nhân khẩu học và kiểm định LLM. Rà soát hồ sơ Capstone kế thừa, cập nhật soát chéo A10 và kế hoạch xử lý cảnh báo A05. Bảy đầu ra JSON đã được trợ lý chạy lại và đối chiếu giống từng byte; thẻ vai Phần B bổ sung sau khi có kết quả nên không nhận là đăng ký trước thực nghiệm.
- Điều học được: DI từng chiều đạt không bảo đảm mọi nhóm giao thoa đều đạt: Nữ × NOI_THANH có impact ratio 0.78 với KTC [0.54, 1.15]. Có 119/977 hồ sơ đổi quyết định giữa các mô hình gần cùng độ chính xác, cho thấy cần xem xét tính ổn định của từng quyết định và duy trì quyền con người xem lại. Kiểm tra kỹ thuật đạt không thay thế kiểm định độc lập và phê duyệt nghiệp vụ.

### @nguyenhung1901

- Việc đã làm: Soát F01–F10 trong `ngay-10/bien-dai-dien.csv`, kiểm tra biến đại diện từ Cramér’s V và quyết định loại đặc trưng không phù hợp. Huấn luyện, kiểm định chéo DriverFast v1/v2 trên 977 hồ sơ, chọn DI và ngưỡng 0.80 trước khi giảm thiểu, loại các biến nhạy cảm và viết `ngay-10/kiem-dinh.md` từ kết quả thực chạy.
- Điều học được: Bỏ cột nhạy cảm có thể cải thiện DI nhưng không chứng minh mô hình công bằng toàn diện. Độ chính xác so với quyết định tuyển dụng lịch sử có thể chỉ phản ánh việc học lại thiên lệch cũ. Sau giảm thiểu vẫn phải kiểm tra EO, PP và độ chắc chắn của nhóm ít hồ sơ.

### @mynameduyjob

- Việc đã làm: Tính tay bảng số đếm, tỷ lệ duyệt và TPR cho 20 ứng viên trong `ngay-10/tinh-tay.md`; soạn thư từ chối bằng lời thường cho hồ sơ H01232 từ giải thích SHAP của v1 và báo cáo tác động khu vực sống cho Ủy ban trong `ngay-10/thu-tu-choi.md`; tổng hợp 3 câu ghi chép kèm nguồn kiểm chứng trong `ngay-10/lab-10.md`; biên soạn đủ 10 mục `capstone/khung-ai/model-card.md` từ `ket-qua/v2-*`, đối chiếu bộ tài liệu nền Ngày 6–9 để hợp nhất các mục Ngày 2–10 trong `capstone/van-hanh/charter-v0.md` và lập phiếu tự kiểm, soát chéo A10 trung thực trong `capstone/checkpoint-2.md`.
- Điều học được: Cùng một mô hình có thể công bằng theo tỷ lệ duyệt ngang nhau (DP/DI) nhưng vẫn bất công lớn về cơ hội ngang nhau (TPR) khi tỷ lệ đủ điều kiện gốc giữa các nhóm khác nhau. Nếu yếu tố kéo quyết định về phía từ chối mạnh nhất (như khu vực sống ở tỉnh lân cận) không thể viết minh bạch vào thư gửi ứng viên thì đó là dấu hiệu mô hình đang dùng đặc trưng không chính đáng; đồng thời model card bắt buộc phải công khai cả chỉ số xấu đi sau giảm thiểu, cảnh báo cỡ mẫu nhỏ (n = 40) và giải thích đời thường kèm quyền khiếu nại cho người chịu tác động.
