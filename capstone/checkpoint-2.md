# Checkpoint 2 · Khung quản trị AI v1 · Nhóm 3sum

> Rà soát bản hiện có ngày 11/12/2026. Hồ sơ học tập không thay thế chữ ký kiểm định hoặc phê duyệt vận hành.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Đã có 11 hệ thống AI và 4 quy tắc không phải AI; A10 có chủ nghiệp vụ Trưởng phòng Tuyển dụng tài xế, tác động CAO, quyết định HO_TRO. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Bản phân loại tình huống lab ghi A05, A08, A10 là CAO theo EU và THAP theo Việt Nam; cần Pháp chế xác nhận trước vận hành thực tế. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Đủ 11 hệ thống, 4 CAP_3 và 7 CAP_2, chính sách 9 mục; A10 CHO_PHE_DUYET, kiểm định kỹ thuật tháng 2026-12 nhưng chưa có `EV-KD` độc lập đã ký; A05 có kế hoạch khắc phục, chưa có bằng chứng hoàn tất. |
| DPIA (Ngày 6) | capstone/dpia-nhap.md; fork Ngày 6: ngay-06/dpia.md | Bản nháp tại chỗ đánh giá Gợi ý điểm đến, bản ở fork Ngày 6 đánh giá FaceCheck/SafeScore; chưa có DPIA riêng đã phê duyệt cho A10. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Ba tác hại có biện pháp cùng chủ nghiệp vụ; đã phân biệt đề xuất tự động từ chối Ngày 9 với mô hình giảm thiểu v2 Ngày 10, giữ KHONG_CHAP_NHAN. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md; ngay-10/lab-10-phan-b/tra-loi.md | v2 có DI từng chiều 0.99/0.84/0.96 nhưng giao thoa Nữ × NOI_THANH chỉ 0.78, KTC [0.54, 1.15]; Phần B đã điền, thẻ vai bổ sung sau thực nghiệm được ghi rõ. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đủ mười mục cùng bản cho ứng viên, cảnh báo n = 40, EO tuổi 0.16, PP khu vực 0.23; đề xuất TRA_LAI. |

## Soát chéo DriverFast (A10)

Các biểu mẫu có phạm vi khác nhau: danh mục ghi tác động, bảng phân loại ghi bậc pháp lý, sổ đăng ký bổ sung cấp nội bộ. CO xác nhận thông tin cùng phạm vi không mâu thuẫn, không có nghĩa đã được phê duyệt.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế, sở hữu ba biện pháp | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động CAO; HO_TRO; không có cột bậc pháp lý | EU CAO, VN THAP; không có cột cấp nội bộ | EU CAO, VN THAP, CAP_3; CHO_PHE_DUYET, kiểm định kỹ thuật 2026-12, chưa có EV-KD độc lập | EU CAO, VN THAP, CAP_3; rủi ro còn lại cao | EU CAO, VN THAP, CAP_3; CHO_PHE_DUYET | CO |
| Tác hại hay chỉ số công bằng chính | Ảnh hưởng cơ hội tuyển dụng, nhân viên quyết định cuối, chưa dùng kinh nghiệm theo Y5 | Sàng lọc ứng viên có rủi ro phân biệt đối xử | Đề xuất duyệt hoặc từ chối; chưa phê duyệt | Mất cơ hội việc làm, chênh lệch nhóm, thiếu giải thích; DI tối thiểu 0.80, kết quả v2 0.99/0.84/0.96; KHONG_CHAP_NHAN | DI chính >= 0.80, v2 0.99/0.84/0.96; EO tuổi 0.16, PP khu vực 0.23; TRA_LAI | CO |

## Điểm yếu nhất nhóm tự thấy

1. Nhãn 977 hồ sơ là quyết định tuyển dụng cũ, chưa chứng minh năng lực thực tế; nhóm từ 50 tuổi chỉ n = 40, kinh nghiệm thiếu lệch giới chưa đạt Y5. DI từng chiều vượt 0.80 chưa giải quyết giao thoa, EO và PP. Cần nhãn tốt hơn, mẫu bổ sung và kiểm thử độc lập.
2. Chưa có EV-DPIA riêng cho DriverFast, EV-KD có chữ ký độc lập và đầy đủ bằng chứng giám sát, con người quyết định cuối, thẩm định Pháp chế. Chưa có dữ liệu Ba Lan. Giữ A10 CHO_PHE_DUYET và đề xuất TRA_LAI; chưa tự động từ chối hoặc mở rộng thị trường.
3. A05 đang chạy nhưng chưa có kiểm định độc lập. Kế hoạch mục 8 chính sách chưa phải bằng chứng thực hiện; cần xác nhận chủ nghiệp vụ tuyến 1 và người kiểm định không có xung đột lợi ích. Hai cảnh báo tương ứng của labkit được giữ để theo dõi.
4. Hồ sơ Ngày 2–9 ngoài repo chỉ đối chiếu qua bộ tài liệu nền, không coi đường dẫn fork chưa truy cập được là bằng chứng tại chỗ. Viện dẫn pháp luật kế thừa là diễn giải học tập, chưa xác minh nguồn sơ cấp. Thẻ vai Phần B bổ sung sau khi có kết quả, không đáp ứng đăng ký trước. TEAM.md đã có đủ ba GitHub và bảng vai dự kiến; mục TV3 là bản nháp có hỗ trợ AI, cần thành viên xác nhận đóng góp thực tế. Nhóm đọc chéo chưa được phân công.
