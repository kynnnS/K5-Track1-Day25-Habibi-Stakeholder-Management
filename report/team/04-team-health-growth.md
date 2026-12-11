# Bài 4 · Team Health & Growth Plan

> Dự án: SC-19 Trợ lý cư dân Vinhomes Ocean Park 1 · Nhóm: Nguyễn Văn Ngọc Sơn, Đặng Việt Anh. Bối cảnh và nguồn số liệu: [bản đầy đủ](../Lab-Day25-Stakeholder-AI-team-SC19.md#bối-cảnh-dự-án).

Điểm thấp nhất là **tiến độ (3/5)**, vì chưa có lịch làm việc với BQL thật và chưa đo được giá trị trên người dùng thật. Hai người chỉ lệch nhau ở **tinh thần team** (Sơn 5, Việt Anh 4), nên đây là chỗ bàn trước: điều gì khiến Việt Anh chấm thấp hơn một điểm.

| Khía cạnh | Sơn | Việt Anh | Điểm TB | Thấp – cao | Căn cứ |
| --- | --- | --- | --- | --- | --- |
| Chất lượng AI | 4 | 4 | 4,0 | 4 – 4 | 150/151 câu đạt, khẩn cấp 39/39; nhưng LLM chấm "không bịa và đúng trọng tâm" chỉ đạt 135/151 (89%), và tài liệu do nhóm tự soạn |
| Tiến độ | 3 | 3 | 3,0 | 3 – 3 | Chưa có lịch với BQL thật; P2 (Digital Twin) thêm vào từ 23/11, sát mốc khóa bản 12/12 |
| Tinh thần team | 5 | 4 | 4,5 | 4 – 5 | Hai người tự đánh giá: dám nói vấn đề, dám nhận sai, không ai quá tải; lệch 1 điểm, cần bàn |
| Tốc độ ra sản phẩm | 4 | 4 | 4,0 | 4 – 4 | Deploy một lệnh, có test và eval tự động; chưa đo được vòng phản hồi từ người dùng |

**Kế hoạch 30 ngày (12/12/2026 – 10/01/2027)**

- **Hiện trạng:** agent đạt chuẩn trên bộ test; chỉ số kinh doanh chưa có số liệu; chưa có người làm việc trực tiếp với BQL.
- **Cần cải thiện:**
  1. Đo trên dữ liệu thật: tỷ lệ câu trả lời nhân viên BQL chấm đúng, số câu agent chuyển cho BQL mỗi tuần.
  2. Có mốc so sánh: số cuộc gọi hỏi tiến độ mỗi tuần trước và trong đợt thử.
  3. Một người chịu trách nhiệm việc tạm dừng agent, đủ năng lực Governance.

| Việc trong 30 ngày | Ai | Xong khi |
| --- | --- | --- |
| Chạy thử 4 tuần, hỏi đáp nội quy và báo hỏng, sau khi Trưởng BQL đồng ý | Việt Anh + Sơn | Có báo cáo tuần 1 và tuần 4 trên câu hỏi thật |
| Việt Anh lên **Business L2**: học đo tỷ lệ dùng thật, lấy số liệu hiện trạng từ BQL | Việt Anh | Có số cuộc gọi hỏi tiến độ trước đợt thử |
| Sơn lên **Governance L2**: viết quy trình tạm dừng, đọc Luật 91/2025 phần xử lý dữ liệu bằng AI | Sơn | Có quy trình tạm dừng một trang, đã diễn tập một lần |
| Tìm người thứ 3 làm kỹ sư triển khai tại BQL (FDE); trong lúc chờ, Việt Anh ngồi cùng BQL | Việt Anh | Có người ngồi cùng BQL ít nhất 2 buổi mỗi tuần |

Nhóm: Nguyễn Văn Ngọc Sơn, Đặng Việt Anh · Sản phẩm: SC-19 Trợ lý cư dân Vinhomes Ocean Park 1 · Nguồn số liệu: repo P-001 (README, eval/results/report.md, docs/prd.md).
