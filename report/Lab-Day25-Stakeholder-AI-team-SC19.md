# Lab Day 25 · Stakeholder & AI team · SC-19 Trợ lý cư dân Vinhomes Ocean Park 1

11/12/2026 · Nguyễn Văn Ngọc Sơn, Đặng Việt Anh

## Bối cảnh dự án

SC-19 là chatbot cho cư dân và Ban quản lý (BQL) Vinhomes Ocean Park 1. Agent đã đạt chuẩn kỹ thuật trên bộ test, nhưng **chưa chạy với BQL và cư dân thật**. Nút thắt bây giờ là con người: ai cho dùng thật, ai dùng hằng ngày, ai chịu trách nhiệm khi agent sai.

| Mục | Hiện trạng (nguồn: repo P-001) |
| --- | --- |
| Sản phẩm làm gì | Hỏi đáp nội quy, phí có trích dẫn; đặt tiện ích; báo hỏng, phản ánh thành phiếu; nhận diện khẩn cấp; cổng BQL duyệt đăng ký, hàng đợi phiếu |
| Nguyên tắc | Agent chỉ đề xuất; cư dân bấm Xác nhận mới đặt chỗ hay gửi phiếu; mọi việc có chi phí hoặc cần điều động do người duyệt |
| Chất lượng trên bộ test | 150/151 câu đạt (99%); khẩn cấp 39/39; LLM chấm không bịa và đúng trọng tâm 135/151 (89%) |
| Chỉ số kinh doanh | Chưa có số liệu hiện trạng (cuộc gọi hỏi tiến độ, điểm hài lòng, tỷ lệ đúng hạn), chờ BQL cung cấp |
| Giai đoạn | Thử nghiệm: khóa bản 12/12, Demo Day 17/12/2026 |

**Thông tin nhóm và giả định**:

- Team lab hôm nay có 2 người: Nguyễn Văn Ngọc Sơn và Đặng Việt Anh. Việt Anh làm AI PM, Sơn làm AI Engineer kiêm fullstack.
- "Doanh nghiệp X" là chủ đầu tư, BQL thuộc X. Số 90% hay 99% đo trên tài liệu mẫu nhóm tự soạn, chưa phải dữ liệu BQL thật.
- Mọi số liệu trong bài lấy từ repo; chỗ nào là suy luận thì ghi rõ.

## Bài 1 · Sơ đồ stakeholder và chiến lược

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

## Bài 2 · Pitch kết luận trước và RACI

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

## Bài 3 · Thiết kế AI team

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

## Bài 4 · Team Health & Growth Plan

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
