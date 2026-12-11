# Bài 3 · Thiết kế AI team

> Dự án: SC-19 Trợ lý cư dân Vinhomes Ocean Park 1 · Nhóm: Nguyễn Văn Ngọc Sơn, Đặng Việt Anh. Bối cảnh và nguồn số liệu: [bản đầy đủ](../Lab-Day25-Stakeholder-AI-team-SC19.md#bối-cảnh-dự-án).

Team là **một Stream-aligned team 2 người** theo Team Topologies, sở hữu trọn mục tiêu "cư dân được trả lời và yêu cầu được chuyển đúng bộ phận ngay trong chat". 2 người còn dưới mức MVP của slide (3–5 người), nên mỗi người kiêm nhiều vai và cả team là một nhóm chung; chưa cần tách tập trung hay nhúng. Khi mở rộng sang Ocean Park 2, 3, phần dùng chung (nạp tài liệu RAG, bộ eval, giám sát, luật khẩn cấp) nên gom thành một nhóm Platform nhỏ, còn mỗi khu có một người triển khai riêng (mô hình kết hợp).

| Vai trò | Ai đang giữ | Việc chính | Cần thêm |
| --- | --- | --- | --- |
| AI PM | Việt Anh | Phạm vi của agent, chỉ số, PRD, làm việc với BQL |  |
| AI Engineer | Sơn | Agent LangGraph, RAG hybrid, guardrail, luật khẩn cấp |  |
| Backend và frontend | Sơn kiêm | FastAPI, phân quyền theo hộ, Supabase; Next.js cho cổng cư dân và BQL | Người thứ 3 khi lên đủ MVP |
| Eval / QA | Việt Anh kiêm | Bộ 151 câu, LLM judge, kiểm thử thủ công | Tách thành vai riêng khi lên Growth |
| Kỹ sư triển khai tại BQL (FDE) | Chưa có | Ngồi cùng nhân viên BQL, thu câu hỏi thật, sửa ngay | Bây giờ |
| Cố vấn nghiệp vụ BQL | Chưa có | Hiểu quy trình tiếp nhận, phí, SLA thật | Bây giờ |
| Bảo mật & tuân thủ dữ liệu | Chưa có | Hồ sơ dữ liệu cá nhân, luồng dữ liệu ra nước ngoài | Bây giờ, bán thời gian |
| Data Engineer, UX cho AI | Chưa có | Nạp tài liệu nhiều khu; thiết kế lại luồng duyệt cho BQL | 6 tháng tới, khi mở rộng |

**Thứ tự tuyển 3 vị trí**

| Thứ tự | Vị trí | Cách có | Vì sao |
| --- | --- | --- | --- |
| 1 | Kỹ sư triển khai tại BQL (FDE) | Tự tuyển | Nghẽn hiện tại không ở model (150/151 câu đạt) mà ở chỗ chưa ai làm việc cùng nhân viên BQL với câu hỏi thật; chỉ số kinh doanh còn chưa có số liệu |
| 2 | Cố vấn nghiệp vụ từng làm CSKH ở BQL | Hợp tác, bán thời gian | Tài liệu quy định và SLA hiện do nhóm tự soạn; cần người biết quy trình thật để sửa bộ test và luật chuyển bộ phận |
| 3 | Chuyên gia bảo mật, tuân thủ dữ liệu cá nhân | Thuê ngoài theo đợt | Bộ phận IT–bảo mật của X có thể chặn; cần hồ sơ theo Luật 91/2025 trước khi xử lý dữ liệu cư dân thật |

