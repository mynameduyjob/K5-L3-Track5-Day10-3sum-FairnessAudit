# Chính sách AI của CaseCo · bản phác thảo

> Tài liệu phác thảo nội bộ cho CaseCo (môi trường học tập/giả lập, không phải tư vấn pháp lý).
> Đồng bộ với quy tắc tiếp nhận và phân cấp AI, sổ đăng ký AI và Charter vận hành.

## 1. Mục đích và phạm vi

- Thiết lập chuẩn mực quản trị, phân cấp rủi ro, phê duyệt và giám sát cho toàn bộ hệ thống AI của CaseCo, bao gồm: hệ thống tự xây dựng, hệ thống mua ngoài/tích hợp API bên thứ ba, và việc nhân sự sử dụng công cụ AI tạo sinh công cộng cho công việc.
- **Định nghĩa hệ thống AI:** Là hệ thống dựa trên máy móc được thiết kế để vận hành với các mức độ tự chủ khác nhau, có khả năng thích nghi sau khi triển khai, và từ dữ liệu đầu vào suy luận ra cách tạo kết quả đầu ra (dự đoán, nội dung, khuyến nghị hoặc quyết định) có thể tác động đến môi trường thực hoặc số (tham chiếu Điều 3 EU AI Act và Luật Trí tuệ nhân tạo 134/2025/QH15).
- Áp dụng cho mọi đề xuất hệ thống AI mới và mọi thay đổi mục đích sử dụng của hệ thống hiện hữu trước khi triển khai; loại trừ phần mềm xử lý theo quy tắc cố định thuần túy không có thành phần suy luận AI.

## 2. Nguyên tắc

- **Sở hữu rủi ro rõ ràng:** Mọi hệ thống AI phải có một chủ sở hữu nghiệp vụ chịu trách nhiệm (kiểm được qua cột `chu_so_huu` trong sổ đăng ký không phải đơn vị IT hay Kỹ thuật dữ liệu).
- **Kiểm định độc lập & thách thức hiệu quả:** Mọi hệ thống `CAP_3` phải được kiểm định độc lập trước khi chạy chính thức (kiểm được qua báo cáo `EV-KD` do nhóm `KD` trực thuộc Giám đốc Rủi ro ký, tách biệt với khối phát triển).
- **Giám sát của con người đối với quyết định trọng yếu:** Không có quyết định tự động nào làm thay đổi thu nhập, thưởng phạt hoặc khóa tài khoản tài xế mà thiếu rà soát của con người (kiểm được qua tài liệu `EV-CN` và nhật ký rà soát trong 24 giờ).
- **Công bằng và không phân biệt đối xử:** Hệ thống AI không sử dụng biến nhạy cảm hoặc biến đại diện gây thiên kiến (kiểm được qua danh sách đặc trưng trong `EV-DS` và kiểm thử công bằng trong `EV-KD`).
- **Minh bạch và khả năng giải trình:** Người dùng và tài xế được thông báo khi tương tác với AI hoặc nội dung do AI tạo, và mọi quyết định rủi ro cao đều lưu nhật ký truy vết (kiểm được qua `EV-MB` và `EV-GS`).

## 3. Vai trò

- **Chủ hệ thống (`CHU_HT` - Tuyến 1):** Là chức danh quản lý nghiệp vụ sử dụng kết quả của hệ thống; chịu trách nhiệm sở hữu rủi ro, lập phiếu tiếp nhận, duy trì vận hành và thực hiện biện pháp giảm thiểu; không tự phê duyệt hệ thống `CAP_2` hoặc `CAP_3`.
- **Phòng Rủi ro AI (`RR_AI` - Tuyến 2):** Tiếp nhận phiếu, sàng lọc hành vi cấm, phân cấp rủi ro theo quy tắc, phê duyệt hệ thống `CAP_2`, lưu giữ sổ đăng ký AI và báo cáo cho Giám đốc Rủi ro (`CRO`).
- **Nhóm Kiểm định mô hình (`KD` - Tuyến 2 độc lập):** Đánh giá độc lập dữ liệu, hiệu năng, thiên kiến và độ bền vững; ký báo cáo kiểm định (`EV-KD`), báo cáo cho `CRO` (không báo cáo cho CTO) và không giữ quyền phê duyệt hệ thống.
- **Ủy ban Quản trị AI (`UB_AI`) & DPO:** `UB_AI` phê duyệt các hệ thống `CAP_3` dựa trên báo cáo của `KD` và phê duyệt ngoại lệ an toàn; `DPO` đồng phê duyệt đối với hệ thống xử lý dữ liệu cá nhân (`R2a`, `CAP_3` có dữ liệu cá nhân).
- **Kiểm toán nội bộ (Tuyến 3):** Định kỳ kiểm toán độc lập việc tuân thủ quy trình tiếp nhận, tính đầy đủ của sổ đăng ký AI và hiệu quả thực chất của hoạt động phê duyệt, kiểm định.

## 4. Phân cấp rủi ro

- **Mức `CAM` (Quy tắc `R0`):** Hệ thống vi phạm một trong các hành vi bị cấm (`CM1`–`CM5`); từ chối ngay tại bước tiếp nhận và không đưa vào vận hành.
- **Mức `CAP_3` (Rủi ro cao - Quy tắc `R3a`, `R3b`, `R3c`):** Hệ thống thuộc nhóm rủi ro cao theo EU AI Act hoặc Danh mục tại QĐ 33/2026/QĐ-TTg của Việt Nam (`R3a`), ra/hỗ trợ quyết định về việc làm, thu nhập, khóa tài khoản hoặc quyền dùng dịch vụ của cá nhân (`R3b`), hoặc xử lý dữ liệu sinh trắc học (`R3c`).
- **Mức `CAP_2` (Rủi ro trung bình - Quy tắc `R2a`, `R2b`, `R2c`):** Không thuộc `CAP_3`, nhưng có xử lý dữ liệu cá nhân (`R2a`), tương tác trực tiếp hoặc hiển thị nội dung AI tạo cho khách hàng/tài xế theo NĐ 142/2026 Điều 9 (`R2b`), hoặc sử dụng mô hình/dịch vụ AI bên thứ ba (`R2c`).
- **Mức `CAP_1` (Rủi ro thấp - Quy tắc `R1`):** Các hệ thống AI nội bộ không khớp bất kỳ tiêu chí nào ở trên.
- Khi phân cấp, xét từ cấp cao xuống và ghi đầy đủ mọi quy tắc khớp (phân cách bằng `;`). Quy định nội bộ của CaseCo áp dụng mức chặt hơn luật địa phương nếu hệ thống tác động trực tiếp đến thu nhập hoặc cơ hội làm việc của tài xế.

## 5. Phê duyệt và bằng chứng

- **`CAP_3`:** Do `UB_AI` phê duyệt sau khi `KD` ký báo cáo kiểm định (bổ sung `DPO` nếu có dữ liệu cá nhân). Bằng chứng tối thiểu gồm: `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC`; thêm `EV-DPIA` nếu có dữ liệu cá nhân và `EV-NCC` nếu dùng nhà cung cấp bên thứ ba.
- **`CAP_2`:** Do `RR_AI` phê duyệt (bổ sung `DPO` nếu khớp `R2a`). Bằng chứng tối thiểu gồm: `EV-HS`, `EV-TDG`; thêm `EV-DPIA` nếu khớp `R2a`, `EV-MB` nếu khớp `R2b`, và `EV-NCC` nếu khớp `R2c`.
- **`CAP_1`:** Do `CHU_HT` phê duyệt với bằng chứng tối thiểu gồm `EV-HS` và `EV-TDG`.
- **`CAM` và trả lại hồ sơ:** Đề xuất bị cấm nhận kết quả `TU_CHOI`, `RR_AI` ghi nhận kèm `EV-HS` và báo cáo `UB_AI`; hồ sơ thiếu thông tin phân cấp nhận kết quả `BO_SUNG` và trả lại người đề xuất kèm yêu cầu bổ sung cụ thể.

## 6. Sử dụng bị cấm

- Nghiêm cấm tuyệt đối các hành vi thuộc nhóm `CM1`–`CM5` (đi xa hơn mức sàn của EU AI Act Điều 5 và Luật 134/2025 Điều 7); mọi đề xuất vi phạm bị từ chối ngay ở bước tiếp nhận (`TU_CHOI`) và ghi sổ với `tham_dinh_lai = KHONG`.
- **Cấm 1 – Suy luận cảm xúc và thái độ (CM1):** Không dùng dữ liệu khuôn mặt, giọng nói hoặc dữ liệu sinh trắc học để suy luận cảm xúc, thái độ, mức độ bực bội hay hài lòng của tài xế và nhân viên (như `MoodCam`, `GiongNoi`), trừ ngoại lệ phát hiện buồn ngủ, mất tập trung vì an toàn đã được `UB_AI` duyệt riêng. Kiểm tra qua mục đích/biến đầu vào trên `EV-HS`, kiểm thử đặc trưng trong `EV-KD` và rà soát nhật ký định kỳ bởi Kiểm toán nội bộ.
- **Cấm 2 – Biến nhạy cảm và biến đại diện trong quyết định nhân sự, thu nhập (CM2):** Không đưa dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho chúng (như quê quán, họ, nơi sinh) vào bất kỳ mô hình nào ra quyết định tuyển dụng, thưởng, kỷ luật hay khóa tài khoản tài xế (như `DriverFast`, `SafeScore`, `BonusFit`). Kiểm tra qua danh sách biến và kiểm thử công bằng trong `EV-DS`, `EV-KD` trước phê duyệt và đối chiếu `EV-HS`, nhật ký dữ liệu huấn luyện.
- **Cấm 3 – Chấm điểm hành vi ngoài nền tảng và khóa tài khoản tự động thiếu rà soát con người (CM3):** Không dùng dữ liệu hành vi ngoài nền tảng CaseCo (như mạng xã hội, danh bạ điện thoại) để chấm điểm quyền dùng dịch vụ hoặc nhận việc của tài xế và khách hàng, và không dùng điểm mô hình (`SafeScore`, phát hiện gian lận) để tự động khóa tài khoản tài xế mà không có con người xem lại trong 24 giờ. Kiểm tra qua luồng dữ liệu và thiết kế giám sát con người (`EV-CN`) trên phiếu tiếp nhận, sổ đăng ký AI và đối chiếu nhật ký khóa tài khoản, khiếu nại hàng quý.
- **Các hành vi cấm bổ sung trong quy tắc tiếp nhận:** Không thu thập ảnh khuôn mặt không chọn lọc từ internet hoặc camera để xây dựng tập dữ liệu nhận dạng (`CM4`); không thao túng người dùng bằng kỹ thuật ngầm gây hại cho chính họ như thúc đẩy nhận cuốc khi đã quá giờ lái an toàn (`CM5`).

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới và mọi thay đổi mục đích sử dụng của hệ thống cũ đều phải nộp phiếu tiếp nhận cho `RR_AI` trước khi xây dựng, mua sắm hoặc triển khai.
- Tất cả hệ thống AI của CaseCo (bao gồm hệ thống hiện hữu kế thừa từ danh mục AI) phải được ghi nhận vào `capstone/khung-ai/so-dang-ky-ai.csv` do `RR_AI` quản lý.
- Các trường bắt buộc trong sổ đăng ký gồm: `ma`, `he_thong`, `muc_dich`, `chu_so_huu` (chức danh nghiệp vụ), `bac_eu`, `muc_vn`, `cap_noi_bo`, `quy_tac`, `nguoi_phe_duyet`, `trang_thai`, `kiem_dinh_gan_nhat` (`YYYY-MM` hoặc `CHUA`) và `tham_dinh_lai` (`YYYY-MM` hoặc `KHI_DOI_MUC_DICH`).
- Hệ thống phát hiện vận hành ngoài sổ (shadow AI) phải bị tạm dừng mở rộng, lập phiếu tiếp nhận bổ sung và đánh giá phân cấp ngay khi phát hiện.

## 8. Giám sát, thẩm định lại, ngoại lệ

- **Kế hoạch đề xuất riêng A05, ngày 11/12/2026:** Sổ, danh mục và bảng phân loại đều ghi chủ là Trưởng phòng Quản lý rủi ro và Gian lận, một chức danh thuộc chức năng rủi ro. Trước 18/12/2026, COO trình UB_AI xác nhận chủ nghiệp vụ tuyến 1 chịu trách nhiệm tạm giữ tiền và thống nhất chức danh; không tự coi tuyến 2 là chủ quyết định nghiệp vụ. UB_AI cần chỉ định kiểm định viên ngoài chức năng sở hữu/phát triển A05, không cho chủ hệ thống tự ký EV-KD; Kiểm toán nội bộ kiểm tra xung đột lợi ích và báo cáo cấp giám sát độc lập. Hạn đề xuất hoàn tất EV-KD và trình UB_AI: 11/03/2027 (90 ngày từ ngày lập kế hoạch), gồm kiểm định sai lệch, tỷ lệ giữ tiền sai theo nhóm và rà soát 24 giờ. Trong thời gian chờ, đề xuất quyết định giữ tiền phải có người ký trong 24 giờ và không mở rộng phạm vi; nếu quá hạn hoặc không bố trí được kiểm định viên độc lập thì chuyển duyệt thủ công và trình tạm dừng. Kế hoạch chưa được phê duyệt; giữ DANG_CHAY và CHUA trong sổ để phản ánh bằng chứng hiện có.
- **Chu kỳ thẩm định lại:** Hệ thống `CAP_3` thẩm định lại sau 12 tháng kể từ khi vận hành hoặc ngay khi thay đổi mục đích; `CAP_2` thẩm định lại sau 24 tháng hoặc khi thay đổi mục đích; `CAP_1` thẩm định lại khi thay đổi mục đích (`KHI_DOI_MUC_DICH`).
- **Kế hoạch khắc phục hệ thống hiện hữu:** Đối với các hệ thống `CAP_3` đang chạy (`DANG_CHAY`) từ giai đoạn trước nhưng chưa có kiểm định độc lập (`kiem_dinh_gan_nhat = CHUA`), chủ hệ thống và nhóm `KD` phải hoàn tất kiểm định độc lập bù và trình `UB_AI` rà soát chậm nhất trong vòng 90 ngày kể từ ngày ban hành chính sách (trước hết Quý 1/2027).
- **Giám sát vận hành & ứng phó sự cố:** `CHU_HT` theo dõi liên tục độ chính xác, độ trôi lệch dữ liệu và khiếu nại; kích hoạt quy trình dừng khẩn cấp hoặc chuyển sang xử lý thủ công khi vượt ngưỡng cảnh báo.
- **Quy trình ngoại lệ:** Mọi đề nghị ngoại lệ (như tính năng an toàn phát hiện buồn ngủ) phải nêu rõ phạm vi, lý do, biện pháp kiểm soát bù đắp, thời hạn hiệu lực tối đa 12 tháng, được `UB_AI` phê duyệt bằng văn bản và ghi chú công khai trong sổ đăng ký AI; không cấp ngoại lệ cho các hành vi phân biệt đối xử (`CM2`) hoặc chấm điểm xã hội (`CM3`).

## 9. Chủ sở hữu chính sách

- **Chủ sở hữu chính sách:** Trưởng phòng Rủi ro AI (`RR_AI`) phối hợp cùng Giám đốc Rủi ro (`CRO`) và Cán bộ Bảo vệ Dữ liệu (`DPO`).
- **Cơ quan phê duyệt:** Ủy ban Quản trị AI (`UB_AI`) của CaseCo.
- **Chu kỳ rà soát:** Rà soát định kỳ 12 tháng/lần (kỳ rà soát tiếp theo: tháng 12/2027) hoặc rà soát đột xuất khi có thay đổi về pháp luật Việt Nam/EU, sự cố AI nghiêm trọng hoặc thay đổi cơ cấu tổ chức của CaseCo.
