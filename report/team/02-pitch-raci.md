# Bài 2 · Pitch kết luận trước và RACI

> Dự án: SC-19 Trợ lý cư dân Vinhomes Ocean Park 1 · Nhóm: Nguyễn Văn Ngọc Sơn, Đặng Việt Anh. Bối cảnh và nguồn số liệu: [bản đầy đủ](../Lab-Day25-Stakeholder-AI-team-SC19.md#bối-cảnh-dự-án).

Stakeholder chính là **Trưởng BQL**, người cho phép chạy thử với cư dân thật. Mối lo của họ: chatbot trả lời sai nội quy hay phí thì cư dân khiếu nại BQL, và chính Trưởng BQL phải giải trình với doanh nghiệp X.

**Pitch gửi Trưởng BQL (tối đa nửa trang)**

- **Kết luận:** đề xuất chạy thử trợ lý 4 tuần, chỉ cho hỏi đáp nội quy và báo hỏng. Agent chỉ trả lời khi có trích dẫn văn bản BQL; mọi phiếu và mọi việc có chi phí vẫn do BQL duyệt.
- **Lý do:** cư dân được trả lời ngay thay vì chờ tới 4 ngày làm việc theo quy trình hiện tại; nhân viên chỉ còn xử lý câu agent không có nguồn và các phiếu cần điều động.
- **Bằng chứng:** trên bộ 151 câu thử, 150 câu đạt; trích dẫn đúng nguồn 56/56; khi tài liệu không có thì agent nói chưa có và đưa hotline (4/4); nhận diện khẩn cấp 39/39. Các số này đo trên tài liệu do nhóm soạn, nên đợt thử chính là để đo trên câu hỏi thật của cư dân.
- **Cần BQL quyết định trước khi chạy thử:** giao 1 nhân viên làm người duyệt và chấm câu trả lời hằng tuần; gửi bộ văn bản quy định chính thức; cung cấp số cuộc gọi hỏi tiến độ mỗi tuần hiện nay để làm mốc so sánh.

**Phản biện có khả năng nhất** (Trưởng BQL): "Chatbot trả lời sai nội quy thì BQL chịu tiếng." Mối lo phía sau là trách nhiệm, nên cách trả lời là **mời tham gia**: BQL duyệt từng văn bản trước khi agent được dùng; nhân viên BQL chấm bộ câu hỏi thật trước khi mở; câu nào không có nguồn thì agent không trả lời mà chuyển cho BQL. Thêm một nút để BQL tạm dừng chatbot bất cứ lúc nào.

**Pitch 3 câu của Sơn, gửi bộ phận IT–bảo mật của X**

> Trợ lý chỉ gửi nội dung câu hỏi và đoạn nội quy liên quan sang OpenAI; họ tên, căn hộ và số điện thoại cư dân nằm trong cơ sở dữ liệu của hệ thống, phân quyền theo hộ. Nhóm gửi kèm sơ đồ luồng dữ liệu, danh sách ai được truy cập và nhật ký truy cập để anh chị kiểm tra. Nhóm cần anh chị cho ý kiến trước ngày chạy thử về việc xử lý dữ liệu qua API đặt ở nước ngoài.

**Pitch 3 câu của Việt Anh, gửi nhân viên BQL tiếp nhận**

> Trợ lý giúp anh chị bớt phải trả lời lặp lại các câu hỏi nội quy và phí, còn việc duyệt phiếu và mọi việc có chi phí vẫn do anh chị quyết định, trợ lý không thay người. Trên bộ 151 câu nhóm soạn, trợ lý trả lời đúng 150 câu, câu nào cũng trích dẫn văn bản BQL, và khi không có nguồn thì nói chưa có rồi đưa hotline chứ không đoán. Nhóm mời 2 anh chị chấm 30 câu hỏi cư dân hay hỏi nhất và cho biết thế nào là câu trả lời đúng, vì 150/151 chưa phải số đo trên câu hỏi thật.

Thứ tự: kết luận, bằng chứng, việc cần họ làm. Câu đầu trả lời mối lo bị thay thế, câu hai trả lời mối lo bị trách khi agent sai, câu cuối khớp hành động đã ghi ở Bài 1.

**RACI** (R người làm · A chịu trách nhiệm cuối, mỗi dòng đúng một người · C hỏi ý kiến trước · I báo sau)

| Việc / quyết định | Việt Anh (AI PM) | Sơn (AI Engineer, fullstack) | Nhân viên BQL | Trưởng BQL | IT–bảo mật X | Lãnh đạo X |
| --- | --- | --- | --- | --- | --- | --- |
| Định nghĩa thế nào là câu trả lời đúng | A, R | C | C | I |  |  |
| Xây bộ test từ câu hỏi thật của cư dân | A | R | C |  |  |  |
| Chuẩn bị hồ sơ luồng dữ liệu và bảo mật | A | R |  |  | C |  |
| Theo dõi chất lượng, báo cáo hằng tuần | R | A | C | I |  |  |
| Tạm dừng agent khi phát hiện trả lời sai | I | A, R | I | I |  | I |
| Cho phép xử lý dữ liệu cư dân qua API nước ngoài \* | R | C |  | C | A |  |
| Quyết định chạy thử và dùng chính thức \* | R | C | C | A | C | I |

Năm dòng đầu là việc của team, nên R và A đều là Việt Anh hoặc Sơn. Dòng có \* là quyết định thuộc thẩm quyền bên X: team chuẩn bị đề xuất (R), người có quyền xác nhận (A). AI không là A ở dòng nào. Team chỉ 2 người nên có dòng một người vừa R vừa A; A được chia để không cột nào toàn A: Việt Anh chịu phần yêu cầu và hồ sơ, Sơn chịu phần chất lượng và quyền tạm dừng agent.

