# Bài 1 · Sơ đồ stakeholder và chiến lược

> Dự án: SC-19 Trợ lý cư dân Vinhomes Ocean Park 1 · Nhóm: Nguyễn Văn Ngọc Sơn, Đặng Việt Anh. Bối cảnh và nguồn số liệu: [bản đầy đủ](../Lab-Day25-Stakeholder-AI-team-SC19.md#bối-cảnh-dự-án).

Người quyết định agent có được dùng thật không là **nhân viên BQL tiếp nhận yêu cầu**, không phải lãnh đạo: họ dùng cổng BQL mỗi ngày và chịu cư dân phàn nàn khi agent trả lời sai. Thái độ dưới đây là dự đoán của nhóm, cần kiểm lại khi gặp từng người.

**Sơ đồ 4 nhóm stakeholder** (trục dọc: ảnh hưởng thấp → cao; trục ngang: mức quan tâm thấp → cao)

| | Quan tâm thấp | Quan tâm cao |
|---|---|---|
| **Ảnh hưởng cao** | **Giữ hài lòng** — báo ngắn ở mỗi mốc, không để bất ngờ<br>• Lãnh đạo doanh nghiệp X · Champion<br>• IT, bảo mật, pháp chế X · có thể chặn | **Quản lý chặt** — làm việc hằng tuần, mời cùng quyết định<br>• Trưởng BQL · Champion<br>• Nhân viên BQL tiếp nhận · thận trọng |
| **Ảnh hưởng thấp** | **Theo dõi** — thông báo chung, xem lại khi mở rộng<br>• BQL Ocean Park 2, 3 · trung lập | **Thông tin đầy đủ** — cập nhật 2 tuần/lần, lấy feedback<br>• Cư dân Ocean Park 1 · trung lập<br>• Kỹ thuật viên, người trực · thận trọng |

Hai người thận trọng nhất (nhân viên BQL, IT–bảo mật) đều nằm ở hàng ảnh hưởng cao: một người không dùng, một người không duyệt là dự án dừng.

| Stakeholder | Nhóm | Thái độ (dự đoán) | Được gì nếu thành công | Mất gì / lo gì |
| --- | --- | --- | --- | --- |
| Trưởng BQL Ocean Park 1 | Quản lý chặt | Ủng hộ có điều kiện (Champion) | Bớt việc lặp; lần đầu có số liệu đúng hạn | Bị đo SLA công khai; chịu trách nhiệm khi câu trả lời sai lệch nội quy |
| Nhân viên BQL tiếp nhận, CSKH | Quản lý chặt | Thận trọng | Bớt trả lời câu hỏi trùng lặp | Lo bị cắt giảm; thêm việc duyệt đăng ký, xử lý hàng đợi; bị cư dân trách khi agent sai |
| Lãnh đạo doanh nghiệp X (chủ đầu tư) | Giữ hài lòng | Ủng hộ (Champion) | Hình ảnh khu đô thị thông minh; giảm tải BQL | Rủi ro thương hiệu nếu chatbot trả lời sai trên diện rộng |
| IT, bảo mật, pháp chế của X | Giữ hài lòng | Có thể chặn | Ít lợi ích trực tiếp | Dữ liệu cư dân (họ tên, căn hộ, số điện thoại) gửi qua API ở nước ngoài; trách nhiệm theo Luật Bảo vệ dữ liệu cá nhân 91/2025 |
| Cư dân Ocean Park 1 | Thông tin đầy đủ | Trung lập | Hỏi được ngay, tự xem tiến độ phiếu | Bị trả lời sai phí, sai giờ; không gặp được người thật |
| Kỹ thuật viên, người trực khẩn cấp | Thông tin đầy đủ | Thận trọng | Phiếu đủ thông tin vị trí, hiện tượng | Báo nhầm khẩn cấp lúc nửa đêm, hoặc bỏ sót ca thật |
| BQL các khu khác (Ocean Park 2, 3) | Theo dõi | Trung lập | Dùng lại nếu khu 1 thành công | Hiện chưa bị tác động |

**Top 2 Champion:** Trưởng BQL, lãnh đạo X. **Top 2 người thận trọng / Blocker:** nhân viên BQL tiếp nhận, bộ phận IT–bảo mật.

| Người | Nhóm · thái độ | Mối lo chính | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- |
| Nhân viên BQL tiếp nhận | Quản lý chặt · thận trọng | Agent sai thì mình bị trách; sợ bị thay thế | Mời 2 nhân viên chấm 30 câu hỏi thật hay gặp và định nghĩa thế nào là trả lời đúng; giới thiệu agent là "lọc câu trùng", không thay người | Tuần này, trước 12/12 |
| IT, bảo mật của X | Giữ hài lòng · có thể chặn | Lộ dữ liệu cư dân, chuyển dữ liệu ra nước ngoài | Gửi sơ đồ luồng dữ liệu (dữ liệu nào ra OpenAI, cái gì ở Supabase), danh sách quyền truy cập, nhật ký; xin lịch thẩm định | Thứ Hai tới |
| Trưởng BQL | Quản lý chặt · Champion | Chịu trách nhiệm trước X | Họp 30 phút hằng tuần; xin số liệu hiện trạng (số cuộc gọi hỏi tiến độ mỗi tuần) để có mốc so sánh | Hằng tuần |
| Lãnh đạo X | Giữ hài lòng · Champion | Rủi ro thương hiệu | Báo cáo 1 trang ở mỗi mốc: phạm vi thử, số liệu, rủi ro, cần quyết định gì | Trước Demo Day 17/12 |

Xem lại sơ đồ ở 3 thời điểm: trước khi chạy thử với BQL thật, trước khi mở cho toàn bộ cư dân, sau sự cố đầu tiên.

