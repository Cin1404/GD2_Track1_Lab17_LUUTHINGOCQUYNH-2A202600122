# Day 17 Submission

**Student:** Lưu Thị Ngọc Quỳnh  
**Date:** 24 - 04 - 2026  
**Product idea:** AI hỗ trợ điều phối tồn kho giữa các cửa hàng trong chuỗi bán lẻ

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Người vận hành chuỗi bán lẻ sẽ tin tưởng, hiểu được lý do, và thật sự dùng gợi ý điều chuyển tồn kho của AI để ra quyết định trong công việc hằng ngày, thay vì tiếp tục dựa chủ yếu vào Excel, kinh nghiệm cá nhân hoặc các báo cáo ERP/POS rời rạc.

**Vì sao đây là giả định rủi ro nhất:**  
Trong bài toán điều phối tồn kho, giá trị của sản phẩm không nằm ở việc hệ thống có thể tạo ra bao nhiêu cảnh báo hoặc bao nhiêu biểu đồ, mà nằm ở việc người dùng có thật sự thay đổi hành vi ra quyết định hay không. Nếu người dùng chỉ xem recommendation nhưng không accept, không edit, không sử dụng làm căn cứ trao đổi với cửa hàng, hoặc vẫn phải mở Excel để kiểm tra lại từ đầu, thì MVP chưa chứng minh được giá trị cốt lõi. Khi đó, dù mô hình forecast có vẻ chính xác trên dữ liệu lịch sử, sản phẩm vẫn chưa tạo ra tác động vận hành thực tế.

MVP vì vậy cần kiểm chứng ba lớp rủi ro quan trọng. Thứ nhất là **trust risk**: người dùng có tin recommendation của AI đủ để cân nhắc hành động hay không. Thứ hai là **explanation risk**: người dùng có hiểu vì sao hệ thống đề xuất điều chuyển từ cửa hàng A sang cửa hàng B hay không. Thứ ba là **workflow risk**: recommendation có phù hợp với cách người vận hành làm việc hằng ngày hay không. Nếu một trong ba lớp rủi ro này thất bại, sản phẩm sẽ dễ trở thành một dashboard tham khảo, thay vì một decision copilot có khả năng tạo giá trị kinh doanh.

---

### In-Scope (tối đa 3)

- **Phát hiện sớm nguy cơ thiếu hàng / dư hàng**
  - Mô tả: Hệ thống phát hiện các SKU có nguy cơ stockout hoặc overstock trong 3-7 ngày tới dựa trên lịch sử bán hàng, tồn kho hiện tại, tốc độ bán trung bình, forecast demand ngắn hạn và ngưỡng tồn kho an toàn. Thay vì chỉ hiển thị số lượng tồn kho hiện tại, hệ thống cần chuyển dữ liệu thô thành tín hiệu hành động: SKU nào đang có rủi ro, rủi ro xảy ra ở cửa hàng nào, mức độ nghiêm trọng ra sao và cần xử lý trong bao lâu.
  - Logic phát hiện tối thiểu:
    - Hệ thống tính **Average Daily Sales** dựa trên doanh số bán trung bình 7 ngày hoặc 14 ngày gần nhất.
    - Hệ thống tính **Days of Cover (DOC)** để ước lượng số ngày cửa hàng còn đủ hàng nếu tốc độ bán hiện tại tiếp tục duy trì.
    - Công thức cơ bản:
      ```text
      Days of Cover = Current Inventory / Average Daily Sales
      ```
    - SKU được đánh dấu nguy cơ thiếu hàng nếu DOC thấp hơn ngưỡng an toàn, ví dụ dưới 3 ngày, hoặc forecast demand trong 3-7 ngày tới cao hơn tồn kho hiện tại.
    - SKU được đánh dấu nguy cơ dư hàng nếu DOC cao hơn ngưỡng tối đa, ví dụ trên 21 ngày, hoặc lượng tồn kho cao hơn nhiều so với forecast demand trong 14 ngày tới.
  - Output tối thiểu: danh sách SKU rủi ro theo từng cửa hàng, loại rủi ro (stockout hoặc overstock), mức độ ưu tiên, số ngày còn lại trước khi thiếu hàng hoặc số ngày tồn kho dư, cùng lý do ngắn gọn để người dùng hiểu tại sao SKU đó được đưa vào danh sách.
  - Ví dụ output:
    - SKU X tại Store B có DOC = 2.1 ngày, tốc độ bán 12 sản phẩm/ngày, tồn kho hiện tại 25 sản phẩm, nên được gắn nhãn “High stockout risk”.
    - SKU Y tại Store A có DOC = 28 ngày, tốc độ bán thấp hơn trung bình hệ thống, nên được gắn nhãn “Potential overstock”.
  - Test giả định: AI có giúp người dùng nhận ra vấn đề sớm hơn, rõ ràng hơn và ít tốn công hơn so với cách kiểm tra thủ công bằng Excel hay không?

- **Gợi ý điều chuyển tồn kho giữa các cửa hàng (Core Feature)**
  - Mô tả: Hệ thống đề xuất cụ thể: chuyển từ cửa hàng nào → đến cửa hàng nào → số lượng bao nhiêu → trước ngày nào. Đây là core feature vì nó biến cảnh báo tồn kho thành một hành động vận hành có thể thực thi. Nếu chỉ phát hiện thiếu hàng mà không đề xuất hành động tiếp theo, sản phẩm vẫn mới dừng ở mức dashboard cảnh báo.
  - Logic recommendation tối thiểu:
    - Bước 1: Xác định cửa hàng nhận hàng (receiver) dựa trên mức độ thiếu hàng, forecast demand và số ngày còn hàng.
    - Bước 2: Xác định cửa hàng gửi hàng (sender) dựa trên tồn kho dư, tốc độ bán chậm hơn, và điều kiện không làm cửa hàng gửi rơi vào rủi ro thiếu hàng sau khi chuyển.
    - Bước 3: Tính số lượng đề xuất điều chuyển dựa trên ba giới hạn:
      ```text
      Transfer Quantity = min(
          Shortage quantity của cửa hàng nhận,
          Surplus quantity của cửa hàng gửi,
          Safety buffer constraint của cửa hàng gửi
      )
      ```
    - Bước 4: Kiểm tra điều kiện an toàn:
      ```text
      DOC của cửa hàng gửi sau điều chuyển >= ngưỡng an toàn tối thiểu
      ```
    - Bước 5: Ưu tiên recommendation dựa trên urgency, expected impact, confidence và mức độ dễ thực hiện.
  - Output tối thiểu: đề xuất điều chuyển có lý do rõ ràng, ví dụ: “Chuyển 25 sản phẩm SKU X từ Store A sang Store B trước ngày 28/04 vì Store B có nguy cơ thiếu trong 2 ngày tới, trong khi Store A vẫn còn đủ hàng cho 18 ngày sau khi chuyển.”
  - Expected impact nên hiển thị:
    - Số đơn hàng có thể cứu được.
    - Số ngày stockout có thể tránh.
    - Doanh thu ước tính có thể bảo vệ.
    - Rủi ro còn lại sau khi điều chuyển.
  - Ví dụ impact:
    ```text
    Saved Orders = min(Transfer Quantity, Predicted Shortage)
    Revenue Saved = Saved Orders x Average Selling Price
    ```
  - Test giả định: Người dùng có sử dụng recommendation của AI để ra quyết định hay không, hay họ vẫn phải tự phân tích lại từ đầu bằng Excel?

- **Decision Interface (Accept / Reject recommendation)**
  - Mô tả: UI cho phép người dùng chấp nhận, từ chối, chỉnh sửa hoặc bỏ qua từng recommendation, kèm lý do, mức độ ưu tiên và ghi chú vận hành. Đây là phần bắt buộc trong MVP vì hệ thống cần đo hành vi thật của người dùng, không chỉ đo việc họ có mở dashboard hay không.
  - Output tối thiểu: mỗi recommendation có trạng thái Accepted, Rejected, Edited hoặc Ignored để đo hành vi thật. Nếu user chỉnh sửa số lượng điều chuyển, hệ thống cần ghi nhận mức độ chỉnh sửa để biết recommendation ban đầu lệch nhiều hay ít so với phán đoán của người vận hành.
  - Dữ liệu hành vi cần track:
    - Recommendation được hiển thị lúc nào.
    - Người dùng có mở chi tiết recommendation hay không.
    - Người dùng Accept, Reject, Edit hay Ignore.
    - Nếu Reject, lý do là gì: dữ liệu sai, đề xuất không hợp lý, không đủ quyền quyết định, chi phí vận chuyển cao, hoặc cửa hàng không thể nhận hàng.
    - Nếu Edit, người dùng chỉnh sửa số lượng, cửa hàng gửi hay cửa hàng nhận.
    - Thời gian từ lúc xem recommendation đến lúc ra quyết định.
  - Lý do đưa vào MVP: Decision Interface tạo ra feedback loop để cải thiện hệ thống. Nếu nhiều recommendation bị reject vì “store gửi không thực sự dư hàng”, vấn đề có thể nằm ở inventory data. Nếu nhiều recommendation bị edit giảm số lượng, vấn đề có thể nằm ở safety buffer. Nếu user ignore nhiều recommendation, vấn đề có thể là recommendation chưa đúng workflow hoặc chưa đủ cấp bách.
  - Test giả định: Người dùng có thực sự hành động trên suggestion hay chỉ xem cho biết? Họ có coi AI là công cụ hỗ trợ quyết định hay chỉ là một dashboard tham khảo?

---

### Out-of-Scope

- **Optimization model nâng cao (LP, network flow)**
  - Lý do: Chưa cần tối ưu toàn cục để kiểm chứng giá trị cốt lõi. Ở giai đoạn MVP, mục tiêu không phải là tìm phương án tối ưu tuyệt đối cho toàn bộ mạng lưới, mà là kiểm chứng xem người vận hành có tin và sử dụng recommendation hay không. Một mô hình tối ưu phức tạp có thể cho kết quả tốt trên lý thuyết nhưng khó giải thích, khó debug và khó tạo trust trong giai đoạn đầu. MVP nên bắt đầu bằng rule-based hoặc heuristic recommendation đủ rõ ràng để người dùng hiểu.

- **Real-time data pipeline**
  - Lý do: Snapshot data theo ngày đủ để validate MVP vì quyết định điều chuyển trong bán lẻ thường không cần cập nhật theo từng phút. Việc xây real-time pipeline sẽ làm tăng chi phí kỹ thuật, tăng rủi ro tích hợp và kéo dài timeline, trong khi chưa trực tiếp kiểm chứng giả định quan trọng nhất là user có hành động theo recommendation hay không. MVP có thể chạy batch mỗi ngày trước ca làm việc của nhân viên vận hành.

- **Automation hoàn toàn (auto transfer)**
  - Lý do: Chưa có trust thì không thể tự động hóa. Recommendation có thể ảnh hưởng trực tiếp đến doanh thu, tồn kho và quan hệ giữa các cửa hàng. Nếu hệ thống tự động tạo lệnh điều chuyển sai, cửa hàng gửi có thể bị thiếu hàng hoặc cửa hàng nhận có thể nhận hàng không cần thiết. Giai đoạn đầu cần human-in-the-loop để người vận hành kiểm tra, chỉnh sửa và xác nhận trước khi hành động.

- **Advanced ML models (deep learning, transformer)**
  - Lý do: Overkill cho giai đoạn validate. Deep learning hoặc transformer có thể cải thiện accuracy trong một số điều kiện, nhưng thường khó giải thích hơn và cần dữ liệu lớn, sạch, ổn định. Với MVP, một mô hình dễ hiểu như moving average, regression-based forecast hoặc ARIMA đơn giản có thể phù hợp hơn vì người dùng vận hành cần hiểu tại sao hệ thống đưa ra gợi ý.

- **External data integration (weather, promotion, macro trend)**
  - Lý do: Tăng complexity nhưng chưa cần thiết. Các yếu tố như thời tiết, chiến dịch marketing, ngày lễ hoặc sự kiện địa phương có thể ảnh hưởng đến nhu cầu, nhưng việc tích hợp ngay từ MVP sẽ làm scope phình to. Những yếu tố này chỉ nên bổ sung sau khi MVP chứng minh được repeat usage và người dùng thật sự cần độ chính xác cao hơn ở các tình huống đặc biệt.

---

### Non-Goals

- Không thay thế hoàn toàn con người trong việc ra quyết định.
- Không xây dựng lại hệ thống ERP/POS.
- Không giải toàn bộ bài toán supply chain end-to-end.
- Không tối ưu toàn hệ thống ngay từ MVP.
- Không đảm bảo độ chính xác tuyệt đối của forecast.
- Không tự động tạo lệnh điều chuyển nếu người dùng chưa xác nhận.
- Không xử lý đầy đủ tất cả trường hợp ngoại lệ như promotion lớn, sự kiện địa phương, lỗi kiểm kê hoặc thay đổi giá đột ngột trong giai đoạn MVP.
- Không đưa recommendation cho mọi SKU nếu dữ liệu không đủ tin cậy; hệ thống cần biết khi nào nên từ chối đưa ra gợi ý định lượng.
- Không thay thế trách nhiệm phê duyệt cuối cùng của operations manager hoặc người có quyền điều phối hàng hóa.

---

## 2. PRD Skeleton

### Problem Statement

> Nhân viên vận hành chuỗi bán lẻ đang ra quyết định điều chuyển tồn kho chậm, thiếu nhất quán và phụ thuộc nhiều vào kinh nghiệm cá nhân do dữ liệu bán hàng, tồn kho và nhu cầu từng cửa hàng bị phân tán. Điều này dẫn đến mất doanh thu từ stockout, tăng chi phí tồn kho dư và tạo ra nhiều quyết định điều chuyển phản ứng muộn.

Trong quy trình hiện tại, nhân viên vận hành thường phải mở nhiều nguồn dữ liệu khác nhau như Excel export từ POS, báo cáo ERP, dashboard tồn kho hoặc báo cáo bán hàng từng cửa hàng. Họ phải tự so sánh tốc độ bán, lượng tồn hiện tại và tình trạng thiếu/dư giữa các cửa hàng. Việc này không chỉ mất thời gian mà còn dễ tạo ra quyết định không nhất quán giữa các nhân viên khác nhau. Một người có kinh nghiệm có thể nhận ra vấn đề nhanh hơn, nhưng người mới hoặc người quản lý nhiều SKU có thể bỏ sót các SKU đang có rủi ro cao.

Vấn đề nghiêm trọng hơn là các quyết định điều chuyển thường mang tính phản ứng muộn. Khi cửa hàng báo thiếu hàng, cơ hội bán hàng có thể đã bị mất. Trong khi đó, một cửa hàng khác trong cùng khu vực có thể đang dư hàng nhưng không được phát hiện kịp thời. Sự thiếu kết nối giữa forecast demand, inventory snapshot và quyết định điều chuyển khiến doanh nghiệp vừa mất doanh thu từ stockout, vừa chịu chi phí tồn kho dư ở các điểm bán khác.

**Tác động kinh doanh cần giải quyết:**
- Giảm số trường hợp cửa hàng thiếu hàng trong khi cửa hàng khác vẫn còn dư hàng.
- Giảm thời gian phân tích thủ công bằng Excel hoặc dashboard rời rạc.
- Tăng tính nhất quán của quyết định điều chuyển giữa các nhân viên vận hành.
- Giúp nhân viên ưu tiên đúng SKU cần xử lý trước, thay vì phải tự đọc toàn bộ báo cáo.
- Tạo bằng chứng rõ ràng cho từng quyết định điều chuyển: vì sao chuyển, chuyển bao nhiêu, tác động dự kiến là gì.
- Giảm rủi ro quyết định cảm tính bằng cách cung cấp forecast, confidence score và explanation có thể kiểm tra.

---

### Target User

> Nhân viên vận hành chuỗi bán lẻ, chịu trách nhiệm theo dõi tồn kho và ra quyết định điều chuyển hàng hóa giữa nhiều cửa hàng trong hệ thống.

**User profile cụ thể:**
- Quản lý 10-50 cửa hàng hoặc một nhóm cửa hàng theo khu vực.
- Theo dõi hàng trăm đến hàng nghìn SKU, trong đó có nhiều SKU có tốc độ bán và mức độ ưu tiên khác nhau.
- Đang dùng Excel, POS export, ERP report hoặc dashboard nội bộ để kiểm tra tồn kho.
- Có quyền đề xuất hoặc phê duyệt điều chuyển hàng, nhưng vẫn cần lý do rõ ràng để hành động.
- Thường phải phối hợp với cửa hàng gửi, cửa hàng nhận, kho trung tâm hoặc area manager trước khi thực hiện điều chuyển.
- Cần ra quyết định nhanh trong một khoảng thời gian nhất định, ví dụ đầu ngày hoặc trước thời điểm giao hàng nội bộ.

**Nhóm user liên quan:**
- **Operations staff:** người dùng chính, sử dụng hệ thống hằng ngày để xem cảnh báo và recommendation.
- **Area manager:** người giám sát nhiều cửa hàng, cần xem lý do và impact để phê duyệt hoặc điều chỉnh.
- **Store manager:** người thực hiện ở cấp cửa hàng, cần hiểu vì sao cửa hàng mình gửi hoặc nhận hàng.
- **Supply chain / inventory planning team:** nhóm có thể dùng dữ liệu feedback để cải thiện policy tồn kho và rule điều chuyển.

**Pain points chính:**
- Khó biết SKU nào cần ưu tiên xử lý trước khi có quá nhiều SKU và cửa hàng.
- Mất nhiều thời gian so sánh tồn kho giữa các cửa hàng.
- Không chắc nên chuyển bao nhiêu để tránh tạo thiếu hàng ở cửa hàng gửi.
- Thiếu bằng chứng để tự tin thuyết phục quản lý hoặc cửa hàng thực hiện điều chuyển.
- Dữ liệu bán hàng và tồn kho có thể không đồng bộ, khiến người dùng phải kiểm tra lại nhiều lần.
- Không có cách ghi nhận có hệ thống lý do vì sao một recommendation được chấp nhận, từ chối hoặc chỉnh sửa.
- Các quyết định phụ thuộc vào kinh nghiệm cá nhân nên khó chuẩn hóa khi mở rộng quy mô chuỗi.

---

### User Stories

**User Story 1:**
> As a nhân viên vận hành chuỗi bán lẻ,  
> I want phát hiện sớm các SKU có nguy cơ thiếu hoặc dư hàng và nhận được gợi ý điều chuyển cụ thể,  
> so that tôi có thể ra quyết định nhanh hơn và tránh mất doanh thu do stockout hoặc tồn kho dư thừa.

**Acceptance criteria:**
- Người dùng thấy danh sách SKU rủi ro được sắp xếp theo mức độ ưu tiên, không phải tự dò toàn bộ bảng tồn kho.
- Mỗi SKU có lý do rủi ro rõ ràng: tốc độ bán, tồn kho hiện tại, forecast demand, DOC và số ngày dự kiến còn hàng.
- Người dùng có thể lọc theo cửa hàng, SKU, category, mức độ rủi ro và thời gian cần xử lý.
- Hệ thống phân biệt rõ rủi ro stockout và overstock, tránh gom chung thành một cảnh báo mơ hồ.
- Mỗi cảnh báo cần có timestamp của dữ liệu để người dùng biết dữ liệu đang dùng là snapshot của thời điểm nào.
- Nếu dữ liệu không đủ tin cậy, hệ thống phải hiển thị confidence thấp hoặc fallback message thay vì đưa ra recommendation chắc chắn.

**User Story 2:**
> As a nhân viên vận hành chuỗi bán lẻ,  
> I want hiểu rõ tác động của từng phương án điều chuyển, ví dụ nếu không chuyển sẽ mất bao nhiêu đơn hàng hoặc doanh thu,  
> so that tôi có thể tự tin ra quyết định thay vì dựa vào cảm tính hoặc kinh nghiệm cá nhân.

**Acceptance criteria:**
- Mỗi recommendation hiển thị expected impact: số đơn có thể cứu, số ngày stockout có thể tránh, hoặc lượng tồn dư có thể giảm.
- Người dùng có thể xem lý do recommendation bằng ngôn ngữ dễ hiểu, ví dụ: “Store B bán nhanh hơn Store A 3 lần và chỉ còn đủ hàng trong 2 ngày.”
- Người dùng có thể Accept, Reject hoặc Edit số lượng điều chuyển.
- Khi Reject, hệ thống ghi nhận lý do để cải thiện recommendation sau này.
- Khi Edit, hệ thống ghi nhận sự khác biệt giữa recommendation gốc và quyết định cuối cùng của người dùng.
- Người dùng có thể xem rủi ro sau khi điều chuyển, ví dụ cửa hàng gửi còn đủ hàng trong bao nhiêu ngày sau khi chuyển.
- Recommendation không được chỉ đưa ra con số, mà phải cung cấp đủ context để người dùng kiểm tra nhanh mà không cần mở Excel lại từ đầu.

**User Story 3:**
> As a nhân viên vận hành chuỗi bán lẻ,  
> I want có thể kiểm tra nhanh các dữ liệu nền phía sau recommendation,  
> so that tôi biết recommendation có đáng tin cậy hay không trước khi hành động.

**Acceptance criteria:**
- Người dùng có thể xem sales trend 7 ngày hoặc 14 ngày gần nhất.
- Người dùng có thể xem inventory hiện tại, forecast demand và confidence score.
- Hệ thống hiển thị các warning nếu SKU có dữ liệu bất thường, tồn kho âm, sales spike hoặc dữ liệu thiếu.
- Người dùng có thể mở phần explanation để xem các yếu tố chính ảnh hưởng đến recommendation.
- Nếu confidence thấp, hệ thống không được ép người dùng accept mà phải gợi ý kiểm tra thủ công.

**User Story 4:**
> As an operations manager,  
> I want xem tổng quan các recommendation đã được accept, reject hoặc edit,  
> so that tôi có thể đánh giá chất lượng recommendation và cải thiện quy trình điều phối tồn kho.

**Acceptance criteria:**
- Manager thấy được tổng số recommendation được tạo, tỷ lệ accept, reject, edit và ignore.
- Manager xem được lý do reject phổ biến.
- Manager xem được recommendation nào tạo ra expected impact cao nhất.
- Manager xem được store hoặc SKU nào thường xuyên xuất hiện trong cảnh báo.
- Hệ thống có thể export log để phục vụ review pilot.

---

### AI-Specific

#### Model Selection

- **Model:**  
  - Time-series forecasting đơn giản cho demand trong ngắn hạn, ví dụ moving average, ARIMA hoặc regression-based forecast.  
  - Rule-based + heuristic recommendation để chọn cửa hàng gửi, cửa hàng nhận và số lượng điều chuyển.  
  - Confidence scoring dựa trên độ ổn định của sales history, độ lệch tồn kho, độ đầy đủ của dữ liệu và sai số dự báo trong quá khứ.

- **Pipeline đề xuất cho MVP:**
  ```text
  Sales history + Inventory snapshot
      → Data quality checks
      → Feature engineering
      → Short-term demand forecast
      → Risk detection
      → Transfer recommendation
      → Confidence scoring
      → Decision interface
      → User feedback log
  ```

- **Forecasting logic:**
  - Với SKU có lịch sử ổn định, có thể dùng moving average 7 ngày hoặc 14 ngày.
  - Với SKU có pattern theo ngày trong tuần, có thể dùng regression-based forecast với calendar features.
  - Với SKU mới hoặc dữ liệu quá ít, hệ thống không nên đưa forecast tự tin cao.
  - Forecast nên phục vụ decision support, không cần tối ưu tuyệt đối ngay từ MVP.

- **Recommendation logic:**
  - Receiver là store có nguy cơ stockout cao.
  - Sender là store có surplus sau khi giữ lại safety buffer.
  - Số lượng điều chuyển không được làm sender rơi vào trạng thái rủi ro.
  - Recommendation cần được rank theo urgency, impact và confidence.
  - Các recommendation có confidence thấp nên được đưa vào trạng thái “needs review”, không nên hiển thị như gợi ý chắc chắn.

- **Lý do chọn:**
  - Dễ triển khai trong MVP và phù hợp timeline 4-6 tuần.
  - Có thể giải thích cho người dùng vận hành: “vì cửa hàng A bán chậm, cửa hàng B bán nhanh, và Store A vẫn còn đủ hàng sau khi chuyển.”
  - Không yêu cầu lượng dữ liệu lớn như deep learning.
  - Dễ kiểm thử bằng dữ liệu lịch sử và dễ điều chỉnh rule khi nhận feedback.
  - Phù hợp với mục tiêu kiểm chứng trust và adoption hơn là tối ưu accuracy tuyệt đối.

- **Trade-offs chấp nhận:**
  - Độ chính xác chưa tối ưu trong các trường hợp nhu cầu biến động mạnh.
  - Không capture được pattern phức tạp như promotion, mùa vụ đặc biệt hoặc sự kiện địa phương.
  - Recommendation có thể chưa tối ưu toàn cục, nhưng vẫn đủ để kiểm chứng hành vi sử dụng.
  - Một số recommendation có thể bị người dùng edit, nhưng chính feedback đó giúp cải thiện rule.
  - Hệ thống có thể bỏ qua một số SKU dữ liệu yếu để tránh đưa ra gợi ý thiếu tin cậy.

- **Trade-offs không chấp nhận:**
  - Gợi ý không giải thích được.
  - Latency cao làm chậm quyết định.
  - Đưa ra recommendation khi dữ liệu thiếu hoặc độ tin cậy thấp mà không cảnh báo.
  - Tự động điều chuyển hàng khi người dùng chưa xác nhận.
  - Làm cửa hàng gửi bị thiếu hàng sau khi thực hiện điều chuyển.
  - Không ghi nhận lý do reject/edit, khiến hệ thống không học được từ phản hồi người dùng.

---

#### Data Requirements

- **Nguồn dữ liệu:**
  - Sales history theo SKU, cửa hàng và ngày.
  - Inventory snapshot hiện tại theo SKU và cửa hàng.
  - Store master data: vị trí, khu vực, nhóm cửa hàng, sức chứa hoặc giới hạn tồn kho nếu có.
  - Product master data: SKU, category, giá bán, lead time nội bộ nếu có.
  - Transfer history nếu doanh nghiệp đã có dữ liệu điều chuyển trước đây.
  - Optional sau MVP: promotion calendar, holiday calendar, weather hoặc local event data.

- **Owner:**
  - Doanh nghiệp bán lẻ, cụ thể là team vận hành, supply chain hoặc IT/data.
  - Team vận hành chịu trách nhiệm xác nhận business rule.
  - Team IT/data chịu trách nhiệm đảm bảo dữ liệu được trích xuất đúng định dạng.
  - Product team chịu trách nhiệm định nghĩa metric, event log và pilot design.

- **Update frequency:**
  - Daily batch là đủ cho MVP.
  - Dữ liệu nên được cập nhật trước giờ người vận hành bắt đầu ra quyết định trong ngày.
  - Nếu chuỗi có nhiều ca giao hàng trong ngày, có thể cân nhắc update 2 lần/ngày ở phase sau.
  - Không cần real-time trong MVP vì mục tiêu là kiểm chứng decision adoption, không phải tối ưu vận hành theo phút.

- **Feature engineering tối thiểu:**
  - Lag features:
    - `lag_1`: sales ngày trước đó.
    - `lag_7`: sales cùng ngày tuần trước.
    - `lag_14`: sales cùng ngày cách 2 tuần.
  - Rolling features:
    - rolling mean 7 ngày.
    - rolling mean 14 ngày.
    - rolling std 7 hoặc 14 ngày để đo biến động.
  - Calendar features:
    - day of week.
    - is weekend.
    - week of year.
  - Inventory features:
    - current inventory.
    - DOC.
    - stockout flag nếu inventory bằng 0.
    - surplus quantity so với safety stock.
  - Store/SKU features:
    - category.
    - region.
    - average sales velocity.
    - price hoặc revenue contribution.

- **Rủi ro về data quality:**
  - Thiếu dữ liệu lịch sử hoặc dữ liệu không đủ dài.
  - Sai lệch tồn kho do kiểm kê chậm, mất hàng hoặc giao dịch POS chưa đồng bộ.
  - SKU mới không đủ data để forecast.
  - Dữ liệu promotion không có, khiến nhu cầu tăng đột biến bị hiểu sai.
  - Cửa hàng có hành vi bán bất thường do sự kiện địa phương.
  - Sales bằng 0 có thể là do không có nhu cầu thật hoặc do stockout, nếu không phân biệt được sẽ gây under-forecast.
  - Store ID hoặc SKU ID không nhất quán giữa POS, ERP và inventory system.
  - Inventory snapshot không cùng thời điểm với sales data, gây sai lệch khi tính DOC.

- **Data quality check tối thiểu:**
  - Loại bỏ SKU có sales history quá ngắn khỏi recommendation tự tin cao.
  - Flag cửa hàng có tồn kho âm hoặc tồn kho thay đổi bất thường.
  - Hiển thị confidence thấp khi dữ liệu không đủ hoặc không ổn định.
  - Kiểm tra missing value ở sales, inventory, SKU ID và store ID.
  - Kiểm tra outlier khi sales tăng/giảm bất thường so với rolling average.
  - Kiểm tra trường hợp inventory = 0 nhưng sales cũng = 0 trong nhiều ngày để tránh nhầm lẫn giữa “không có nhu cầu” và “không có hàng để bán”.
  - Gắn nhãn “needs manual review” cho SKU có dữ liệu bất thường nhưng impact cao.

---

#### Fallback UX

- **Chiến lược:**
  - Expectation Management.
  - Human-in-the-loop.
  - Progressive trust: chỉ tăng mức tự động hóa khi có bằng chứng người dùng tin và kết quả tốt.
  - Fail-safe UX: khi AI không chắc chắn, hệ thống phải nói rõ thay vì đưa gợi ý như thể chắc chắn.
  - Explainability-first: mọi recommendation quan trọng cần có lý do dễ hiểu và dữ liệu nền để kiểm chứng.

- **Trigger:**
  - Confidence score < 70%.
  - Thiếu dữ liệu lịch sử.
  - Pattern bán hàng bất thường.
  - Tồn kho hiện tại có dấu hiệu sai lệch hoặc âm.
  - SKU mới, SKU đang chạy promotion hoặc SKU có nhu cầu tăng đột biến.
  - Forecast demand có sai số cao trong các lần dự báo gần nhất.
  - Cửa hàng gửi sau điều chuyển có nguy cơ DOC thấp hơn ngưỡng an toàn.
  - Số lượng điều chuyển đề xuất quá lớn so với mức bán trung bình của cửa hàng nhận.

- **Hành động hệ thống:**
  - Hiển thị: “Không đủ dữ liệu để đưa ra gợi ý đáng tin cậy”.
  - Highlight SKU có biến động mạnh để người dùng tự kiểm tra.
  - Cho phép người dùng xem dữ liệu nền: sales trend, tồn kho hiện tại, số ngày còn hàng.
  - Không đưa recommendation định lượng nếu confidence quá thấp; chỉ đưa cảnh báo cần kiểm tra.
  - Nếu confidence medium, vẫn hiển thị recommendation nhưng kèm warning và yêu cầu review.
  - Nếu confidence high, hiển thị recommendation đầy đủ kèm expected impact và explanation.
  - Luôn cho phép người dùng chỉnh sửa trước khi accept.

- **User options:**
  - Accept recommendation.
  - Reject recommendation và chọn lý do.
  - Edit số lượng hoặc cửa hàng nhận/gửi trước khi chấp nhận.
  - Tự ra quyết định khi AI không đủ tự tin.
  - Bỏ qua suggestion.
  - Đánh dấu “data issue” nếu người dùng phát hiện tồn kho hoặc doanh số không đúng.
  - Thêm ghi chú vận hành, ví dụ “Store A không thể gửi vì đang chuẩn bị campaign cuối tuần”.

- **Confidence levels đề xuất:**
  - **High confidence:** dữ liệu đầy đủ, sales ổn định, forecast error thấp, recommendation không vi phạm safety buffer. Hệ thống hiển thị recommendation đầy đủ.
  - **Medium confidence:** dữ liệu đủ nhưng có biến động hoặc một số yếu tố chưa chắc chắn. Hệ thống hiển thị recommendation kèm cảnh báo cần kiểm tra.
  - **Low confidence:** dữ liệu thiếu, tồn kho bất thường hoặc SKU mới. Hệ thống không đưa số lượng điều chuyển cụ thể, chỉ cảnh báo cần review thủ công.

- **Nguyên tắc thiết kế:**
  > AI không được “im lặng sai” - phải thể hiện rõ mức độ tự tin, lý do đưa ra gợi ý và trường hợp nào không nên tin vào gợi ý.

---

### Success Metrics

- **Primary metric:**
  > % user accept ≥ 2 recommendations trong 7 ngày.

- **Ngưỡng thành công:**
  > ≥ 30% user đạt trong pilot đầu tiên.

- **Timeframe:**
  > 4-8 tuần sau pilot.

- **Vì sao chọn primary metric này:**  
  Metric này đo hành vi ra quyết định thật, không chỉ đo engagement bề mặt. Nếu người dùng accept ít nhất 2 recommendation trong 7 ngày, điều đó cho thấy họ không chỉ tò mò mở dashboard một lần, mà đã bắt đầu đưa AI vào workflow vận hành. Repeat accept cũng là tín hiệu mạnh hơn single accept vì nó phản ánh khả năng sản phẩm tạo giá trị lặp lại.

- **Supporting metrics:**
  - Median time-to-decision giảm ít nhất 30% so với quy trình hiện tại.
  - ≥ 60% accepted recommendations được người dùng đánh giá là “hợp lý” sau khi xem.
  - ≥ 50% rejected recommendations có lý do được ghi nhận để học từ feedback.
  - Số SKU có nguy cơ stockout được phát hiện trước ít nhất 2 ngày tăng so với baseline.
  - Tỷ lệ recommendation được mở chi tiết trước khi quyết định, để đo người dùng có đọc explanation hay không.
  - Tỷ lệ recommendation bị edit, để hiểu AI đang đúng một phần hay lệch nhiều.
  - Tỷ lệ recommendation bị ignore, để đánh giá mức độ phù hợp với workflow thực tế.

- **Business impact metrics:**
  - Estimated revenue saved từ các recommendation được accept.
  - Số ngày stockout tránh được.
  - Lượng tồn kho dư giảm ở các store dư.
  - Số trường hợp store thiếu hàng trong khi store khác dư hàng giảm theo tuần.
  - Số giờ phân tích thủ công tiết kiệm được cho team vận hành.

- **Guardrail metrics:**
  - Tỷ lệ recommendation bị reject vì “dữ liệu sai” không vượt quá 20%.
  - Không tăng số trường hợp cửa hàng gửi bị thiếu hàng sau điều chuyển.
  - Không làm người dùng mất thêm thời gian so với quy trình cũ trong tuần pilot đầu tiên.
  - Không đưa recommendation high-confidence cho SKU có dữ liệu thiếu hoặc bất thường.
  - Không tạo ra quá nhiều cảnh báo khiến người dùng bị quá tải.
  - Tỷ lệ complaint từ store manager về recommendation không hợp lý cần được theo dõi riêng.

---

### Dependencies & Constraints

- Access dữ liệu bán hàng và tồn kho tối thiểu 3-6 tháng.
- Cần định nghĩa SKU, store ID và inventory snapshot nhất quán giữa các hệ thống.
- Không có real-time system trong MVP.
- Timeline: MVP trong 4-6 tuần.
- Cần ít nhất 5-10 người dùng pilot để quan sát hành vi accept/reject.
- Không có constraint pháp lý đặc biệt, nhưng cần bảo mật dữ liệu kinh doanh nội bộ.
- Cần sự tham gia của operations manager để xác nhận recommendation có hợp lý về mặt thực tế hay không.
- Cần baseline quy trình hiện tại để so sánh time-to-decision và chất lượng quyết định.
- Cần thống nhất ngưỡng safety stock, DOC tối thiểu và logic surplus với team vận hành.
- Cần xác định rõ ai có quyền approve recommendation nếu điều chuyển ảnh hưởng đến nhiều cửa hàng hoặc nhiều khu vực.
- Cần cơ chế ghi nhận feedback sau khi recommendation được thực hiện, ví dụ hàng có được chuyển thật không và kết quả sau chuyển như thế nào.

---

## 3. Hypothesis Table

| Hypothesis | Riskiest assumption | Cheapest test | Success signal | Failure signal |
|---|---|---|---|---|
| H1: Recommendation giúp user ra quyết định nhanh hơn | User tin và hành động theo gợi ý | Wizard-of-Oz với recommendation do rule/manual tạo ra | ≥30% user accept ít nhất 2 gợi ý trong 7 ngày và median time-to-decision giảm ≥30% | User chỉ xem nhưng không accept, hoặc vẫn quay lại Excel để phân tích lại từ đầu |
| H2: Explanation làm tăng trust | User cần hiểu lý do trước khi accept | A/B test: recommendation có explanation vs recommendation chỉ có số lượng chuyển | Tỷ lệ accept của bản có explanation cao hơn ít nhất 15%, reject vì “không hiểu lý do” giảm | User vẫn reject vì không tin, không hiểu hoặc thấy explanation không đủ liên quan |
| H3: Confidence score và fallback giúp tránh mất trust | User đánh giá cao sự minh bạch của AI khi không chắc chắn | Prototype có confidence level, warning và fallback message | User ít phàn nàn về gợi ý sai, hiểu khi nào nên kiểm tra thủ công | User thấy AI thiếu chắc chắn, mất niềm tin và bỏ qua toàn bộ hệ thống |
| H4: Expected impact giúp tăng khả năng hành động | User cần thấy business impact để ưu tiên recommendation | A/B test: recommendation có impact vs không có impact | Recommendation có impact được mở chi tiết và accept nhiều hơn | User không quan tâm impact hoặc vẫn cần dữ liệu khác để quyết định |
| H5: Edit option làm tăng adoption | User muốn kiểm soát recommendation trước khi hành động | Prototype cho phép edit số lượng/cửa hàng trước khi accept | Nhiều user edit rồi accept thay vì reject thẳng | User vẫn reject vì recommendation sai logic nền |

### Hypothesis 1

> “Chúng tôi tin rằng việc cung cấp gợi ý điều chuyển tồn kho có giải thích rõ ràng sẽ giúp nhân viên vận hành chuỗi bán lẻ ra quyết định nhanh hơn và giảm tình trạng thiếu hàng.  
> Chúng tôi sẽ biết mình đúng khi thấy ≥30% user accept ít nhất 2 gợi ý trong vòng 7 ngày, và median time-to-decision giảm ít nhất 30% so với quy trình hiện tại.”

---

**Riskiest assumption:**
> User sẽ tin tưởng và hành động theo recommendation của AI khi recommendation có lý do rõ ràng, confidence score và tác động kinh doanh cụ thể.

Giả định này rủi ro vì người vận hành không chỉ cần một con số đúng về mặt mô hình. Họ cần biết recommendation có khả thi trong thực tế hay không. Ví dụ, Store A có thể dư hàng trên hệ thống nhưng thực tế đang chuẩn bị chạy một chương trình bán hàng cuối tuần. Hoặc Store B có thể thiếu hàng nhưng không còn không gian trưng bày để nhận thêm. Vì vậy, recommendation cần đủ giải thích để người dùng kiểm tra nhanh và đủ linh hoạt để họ chỉnh sửa trước khi accept.

---

**Cách test cheapest:**

- Sử dụng **Wizard-of-Oz MVP**
  - Backend: rule-based hoặc manual recommendation do người trong team chuẩn bị.
  - Frontend: hiển thị như AI decision copilot.
  - Dữ liệu: dùng sales history và inventory snapshot thật hoặc dữ liệu pilot đã ẩn thông tin nhạy cảm.
  - Phạm vi: chọn một số category có tốc độ bán tương đối ổn định để giảm nhiễu ở giai đoạn đầu.
  - Tần suất: gửi recommendation daily trong 7-14 ngày để đo repeat usage.

- Thiết kế test:
  - Nhóm user pilot nhận danh sách recommendation mỗi ngày.
  - Mỗi recommendation có explanation, confidence và expected impact.
  - User có thể Accept, Reject, Edit hoặc Ignore.
  - Sau mỗi phiên, hệ thống ghi nhận hành vi và thời gian ra quyết định.
  - Cuối tuần, phỏng vấn nhanh user để hiểu lý do accept/reject.

- Quan sát:
  - User có accept suggestion không.
  - User có edit recommendation trước khi accept không.
  - User có quay lại dùng không.
  - User mất bao lâu để đưa ra quyết định so với cách cũ.
  - User có mở Excel để kiểm tra lại từ đầu không.
  - Lý do reject phổ biến là gì: không tin dữ liệu, không hợp lý vận hành, thiếu giải thích, chi phí điều chuyển, hoặc không đủ quyền quyết định.

- Bằng chứng cần thu thập:
  - Event log Accept / Reject / Edit / Ignore.
  - Time-to-decision theo từng recommendation.
  - Lý do reject/edit.
  - Interview ngắn sau phiên dùng thử.
  - So sánh với baseline từ quy trình Excel/dashboard hiện tại.
  - Case study của một số recommendation thành công và thất bại.

- Cách diễn giải kết quả:
  - Nếu accept rate cao nhưng edit rate cũng cao, AI có giá trị định hướng nhưng cần cải thiện quantity logic.
  - Nếu user mở recommendation nhưng không accept, có thể vấn đề nằm ở trust hoặc quyền quyết định.
  - Nếu user reject vì data sai, cần ưu tiên data quality trước khi cải thiện model.
  - Nếu user accept nhưng store gửi bị thiếu hàng sau đó, safety constraint chưa đủ tốt.
  - Nếu user nói recommendation giúp họ “biết cần kiểm tra gì trước”, sản phẩm đã tạo giá trị ngay cả khi chưa tự động hóa.

---

## 4. PMF Scorecard

### Aha Moment

> Người dùng lần đầu tiên nhận một gợi ý điều chuyển cụ thể, hiểu được lý do, thấy được tác động nếu không hành động, và chọn Accept hoặc Edit thay vì tự phân tích lại từ đầu bằng Excel.

Aha Moment của sản phẩm không phải là lúc người dùng mở dashboard hoặc nhìn thấy một biểu đồ đẹp. Aha Moment xảy ra khi người dùng nhận ra rằng hệ thống đã làm giúp họ phần việc khó nhất: xác định đúng vấn đề, đề xuất hành động cụ thể và cung cấp đủ lý do để họ tự tin ra quyết định. Nếu trước đây người dùng phải mất 20-30 phút để lọc file Excel, so sánh tồn kho giữa các cửa hàng và hỏi thêm thông tin từ store manager, thì Aha Moment xảy ra khi họ có thể đưa ra quyết định trong vài phút nhờ recommendation có cấu trúc.

**Dấu hiệu Aha Moment mạnh:**
- User nói recommendation “đúng thứ tôi đang cần kiểm tra”.
- User hỏi cách áp dụng cho nhiều SKU/cửa hàng hơn.
- User quay lại dùng trong các ngày tiếp theo mà không cần nhắc.
- User bắt đầu dùng explanation của AI để trao đổi với store manager hoặc area manager.
- User không mở Excel lại từ đầu, mà chỉ dùng dữ liệu nền trong hệ thống để kiểm tra nhanh.
- User edit nhẹ recommendation rồi accept, cho thấy họ coi AI là điểm khởi đầu hữu ích.
- User chủ động hỏi có thể thêm category hoặc store khác vào pilot không.

**Dấu hiệu Aha Moment yếu hoặc chưa xảy ra:**
- User chỉ mở dashboard nhưng không xem chi tiết recommendation.
- User luôn phải mở Excel để tính lại.
- User reject phần lớn recommendation vì không tin dữ liệu.
- User nói recommendation “có vẻ hay” nhưng không dùng trong quyết định thật.
- User không quay lại sau lần dùng đầu tiên.

---

### Actionable Metric

> % user accept recommendation ≥ 2 lần trong 7 ngày.

**Vì sao actionable:**  
Metric này đo hành vi ra quyết định thật, không chỉ đo việc user mở dashboard. Nếu user accept lặp lại, điều đó cho thấy sản phẩm có khả năng trở thành một phần trong workflow vận hành. Việc accept một lần có thể chỉ là tò mò hoặc thử nghiệm, nhưng accept từ hai lần trở lên trong một tuần cho thấy user bắt đầu nhìn nhận AI như một công cụ hỗ trợ quyết định có giá trị.

**Cách tính:**
> Activated user rate = số user accept ít nhất 2 recommendations trong 7 ngày / tổng số user active trong pilot.

**Định nghĩa user active trong pilot:**
- User được cấp quyền truy cập.
- User có ít nhất 1 phiên xem recommendation.
- User thuộc nhóm có quyền đề xuất hoặc phê duyệt điều chuyển.

**Vì sao không chọn forecast accuracy làm primary metric:**  
Forecast accuracy quan trọng nhưng không đủ để chứng minh product value. Một mô hình forecast tốt vẫn có thể thất bại nếu người dùng không hiểu, không tin hoặc không thể hành động dựa trên kết quả. Trong MVP này, mục tiêu chính là kiểm chứng decision adoption. Accuracy nên là supporting metric hoặc diagnostic metric, không phải PMF metric chính.

**Metric phụ cần đọc cùng actionable metric:**
- Accept rate theo user.
- Accept rate theo category.
- Edit rate sau recommendation.
- Reject reason distribution.
- Time-to-decision.
- Tỷ lệ user quay lại trong tuần tiếp theo.
- Tỷ lệ recommendation có expected impact cao nhưng vẫn bị reject.

---

### PMF Method

- **Aha Moment tracking:**  
  Theo dõi user có đi qua đủ chuỗi hành vi hay không: xem recommendation → mở explanation → xem impact → accept/edit. Nếu user chỉ xem danh sách cảnh báo nhưng không mở chi tiết hoặc không hành động, sản phẩm chưa tạo ra Aha Moment rõ ràng.

- **Cohort analysis theo tuần pilot:**  
  Chia user theo tuần bắt đầu pilot để xem nhóm user có tiếp tục accept recommendation trong tuần thứ 2, 3, 4 hay không. Nếu chỉ có tuần đầu cao do tò mò, sau đó giảm mạnh, sản phẩm có thể chưa đủ giá trị lặp lại. Nếu nhóm user tiếp tục dùng hoặc tăng usage theo thời gian, đó là tín hiệu tốt.

- **Qualitative interview với user đã accept và user đã reject:**  
  Không chỉ hỏi user có thích sản phẩm không, mà cần hỏi cụ thể:
  - Recommendation nào khiến họ tin?
  - Explanation nào hữu ích nhất?
  - Dữ liệu nào họ vẫn phải kiểm tra lại?
  - Lý do thật sự khiến họ reject là gì?
  - Họ có dùng recommendation để thuyết phục người khác không?
  - Họ muốn hệ thống thêm constraint vận hành nào?

- **So sánh workflow trước/sau:**  
  Đo thời gian ra quyết định, số bước thủ công, số file cần mở và mức độ tự tin của người dùng trước và sau khi dùng MVP. Nếu hệ thống không giảm thời gian hoặc không tăng sự tự tin, cần xem lại UX và explanation.

- **Recommendation quality review:**  
  Mỗi tuần chọn một mẫu recommendation đã accept, reject và edit để operations manager đánh giá. Điều này giúp phân biệt vấn đề do model, do data, do UX hay do constraint vận hành chưa được đưa vào hệ thống.

- **Ngưỡng thành công:**
  > ≥ 30% user đạt trong 7 ngày.

- **Tín hiệu mở rộng sau MVP:**
  > Nếu nhóm user đã accept tiếp tục dùng trong 3-4 tuần và chủ động yêu cầu thêm category/cửa hàng, đây là tín hiệu có thể mở rộng pilot.

- **Tín hiệu nên pivot hoặc chỉnh hướng:**
  - User chỉ dùng hệ thống như dashboard cảnh báo, không accept/edit.
  - Phần lớn reject đến từ data sai.
  - User nói recommendation đúng nhưng không có quyền hành động.
  - Recommendation quá nhiều, gây quá tải.
  - User cần constraint vận hành mà MVP chưa hỗ trợ, ví dụ khoảng cách, năng lực vận chuyển, sức chứa cửa hàng hoặc lịch campaign.

---

### Vanity Metrics tôi sẽ KHÔNG dùng

- Số lượt đăng ký.
- Số lượt mở dashboard.
- Tổng số user.
- Page views.
- Số recommendation được tạo ra nhưng không được đọc hoặc không được hành động.
- Forecast accuracy trung bình nếu không gắn với quyết định vận hành.
- Số cảnh báo được tạo ra mỗi ngày.
- Thời gian user ở lại dashboard nếu không dẫn đến quyết định.
- Số biểu đồ hoặc số insight được hiển thị.
- Số SKU được hệ thống phân tích nếu người dùng không dùng kết quả.
- Số lần user click vào filter nếu không dẫn đến accept/edit.

**Lý do không dùng các vanity metrics này:**  
Những metric này có thể tạo cảm giác sản phẩm đang được sử dụng, nhưng không chứng minh rằng hệ thống giúp người dùng ra quyết định tốt hơn. Một dashboard có nhiều lượt mở vẫn có thể không tạo giá trị nếu user chỉ xem rồi quay lại Excel. MVP này phải chứng minh rằng AI có thể đi vào workflow vận hành, vì vậy metric cần tập trung vào hành vi decision-making và outcome sau quyết định.

---

## 5. AI Critique Log

**Issue 1:** In-scope quá rộng  
→ Action: Accept → giảm xuống còn 3 feature cốt lõi: phát hiện rủi ro, gợi ý điều chuyển, và decision interface.  
→ Lý do: MVP cần test trust và hành vi accept/reject, không cần giải toàn bộ supply chain. Nếu đưa quá nhiều feature như real-time dashboard, advanced optimization, external data và automation vào MVP, team sẽ mất nhiều thời gian build nhưng vẫn chưa kiểm chứng được giả định quan trọng nhất. Việc giới hạn scope giúp MVP tập trung vào câu hỏi: “Người dùng có tin và hành động theo recommendation không?”

**Issue 2:** Metric chưa actionable  
→ Action: Accept → chuyển sang repeat usage và decision behavior.  
→ Lý do: Mở dashboard không chứng minh sản phẩm tạo giá trị; accept recommendation lặp lại là tín hiệu mạnh hơn. Metric mới đo đúng hành vi cốt lõi: user có dùng AI để ra quyết định hay không. Ngoài ra, việc đo edit/reject reason giúp phân tích sâu hơn thay vì chỉ biết user có click hay không.

**Issue 3:** Fallback UX mơ hồ  
→ Action: Accept → thêm trigger cụ thể như confidence < 70%, thiếu data, tồn kho bất thường, SKU mới hoặc pattern đột biến.  
→ Lý do: AI trong bài toán vận hành phải minh bạch khi không đủ chắc chắn. Nếu hệ thống đưa recommendation định lượng trong trường hợp dữ liệu yếu, user có thể mất niềm tin rất nhanh. Fallback UX giúp bảo vệ trust bằng cách nói rõ khi nào AI không nên được dùng như nguồn quyết định chính.

**Issue 4:** Chưa làm rõ vì sao không dùng model phức tạp  
→ Action: Accept → bổ sung trade-off giữa interpretability, tốc độ triển khai và accuracy.  
→ Lý do: Với MVP, model dễ giải thích quan trọng hơn model phức tạp nhưng khó được người dùng tin. Recommendation trong vận hành cần có khả năng giải thích theo logic kinh doanh, ví dụ “Store B bán nhanh hơn, Store A đang dư, và Store A vẫn còn đủ hàng sau khi chuyển.” Nếu model quá phức tạp, team sẽ khó debug khi recommendation bị reject.

**Issue 5:** Chưa gắn success metric với tác động kinh doanh  
→ Action: Accept → bổ sung supporting metrics và guardrail metrics.  
→ Lý do: Điểm số cao hơn khi metric không chỉ đo product usage mà còn bảo vệ outcome vận hành. Nếu user accept nhiều recommendation nhưng cửa hàng gửi bị thiếu hàng sau đó, sản phẩm đang tạo hại. Vì vậy cần đo cả impact tích cực như revenue saved và guardrail như không làm tăng stockout ở sender.

**Issue 6:** Chưa có learning loop rõ ràng  
→ Action: Accept → bổ sung feedback log từ hành vi Accept / Reject / Edit / Ignore.  
→ Lý do: AI decision copilot cần học từ phản hồi thực tế của người dùng. Nếu user thường xuyên reject vì “cửa hàng gửi không thể chuyển hàng”, hệ thống cần thêm constraint vận hành. Nếu user thường edit giảm số lượng, rule tính transfer quantity cần được điều chỉnh. Learning loop giúp MVP không chỉ là prototype tĩnh mà là một hệ thống có khả năng cải thiện.

**Issue 7:** Chưa phân biệt rõ confidence và explanation  
→ Action: Accept → tách confidence score, explanation và expected impact thành ba thành phần khác nhau.  
→ Lý do: Confidence trả lời câu hỏi “AI chắc đến đâu?”, explanation trả lời “vì sao AI đề xuất vậy?”, còn expected impact trả lời “nếu làm thì lợi ích là gì?”. Ba thành phần này cùng hỗ trợ trust nhưng không thay thế nhau.

**Issue 8:** Chưa làm rõ vai trò human-in-the-loop  
→ Action: Accept → nhấn mạnh rằng MVP là decision-support, không phải automation.  
→ Lý do: Trong giai đoạn đầu, người dùng cần quyền kiểm soát cuối cùng. Human-in-the-loop không chỉ giảm rủi ro mà còn tạo dữ liệu feedback để cải thiện hệ thống. Chỉ khi có bằng chứng recommendation được accept ổn định và không gây hại, mới nên cân nhắc tăng mức tự động hóa.

---

### Thay đổi lớn nhất giữa Version A và Version B

> Chuyển từ hướng “AI dashboard hiển thị dữ liệu” sang “AI decision copilot hỗ trợ ra quyết định”, tập trung vào hành vi accept/reject, trust, explanation và tác động vận hành thay vì chỉ hiển thị insight.

**Ý nghĩa của thay đổi:**  
Sản phẩm không chỉ trả lời câu hỏi “đang có vấn đề gì?” mà còn giúp người dùng trả lời câu hỏi quan trọng hơn: “tôi nên làm gì tiếp theo, vì sao, mức độ rủi ro là bao nhiêu, và nếu hành động thì impact dự kiến là gì?”. Đây là sự khác biệt quan trọng giữa dashboard và decision copilot. Dashboard thường yêu cầu user tự phân tích tiếp, còn decision copilot phải đưa user đến gần hành động hơn.

Version B cũng làm rõ rằng AI không nên được đánh giá chỉ bằng forecast accuracy. Trong bối cảnh vận hành, một recommendation tốt cần hội đủ bốn yếu tố: đúng về dữ liệu, hợp lý về logic kinh doanh, dễ hiểu với người dùng, và có thể hành động trong workflow thật. Vì vậy, bản nâng cấp tập trung nhiều hơn vào decision interface, explanation, confidence score, fallback UX và feedback loop.

---

## 6. Self-assessment

**Mắt xích yếu nhất:**
> Hypothesis testing ngoài thực tế vẫn là mắt xích yếu nhất vì bài làm hiện mới dựa trên logic sản phẩm, chưa có dữ liệu quan sát từ user thật.

Mặc dù bản MVP đã xác định rõ riskiest assumption, scope, metric và logic recommendation, điểm yếu lớn nhất vẫn là chưa có bằng chứng từ người dùng thực tế. Các giả định như “user sẽ tin AI nếu có explanation” hoặc “expected impact sẽ giúp user accept nhanh hơn” đều hợp lý về mặt product thinking, nhưng vẫn cần kiểm chứng trong môi trường vận hành thật. Người dùng có thể nói rằng họ muốn recommendation rõ ràng, nhưng khi phải ra quyết định ảnh hưởng đến hàng hóa và doanh thu, họ có thể vẫn quay lại Excel hoặc hỏi quản lý.

Một rủi ro khác là bài toán tồn kho phụ thuộc rất nhiều vào dữ liệu thực tế. Nếu inventory snapshot sai, nếu sales data bị thiếu, hoặc nếu hệ thống không biết một SKU đang chạy promotion, recommendation có thể bị sai dù logic mô hình hợp lý. Khi recommendation sai trong vài trường hợp đầu tiên, user có thể mất trust nhanh chóng. Vì vậy, MVP không chỉ cần test UX mà còn cần test data readiness của doanh nghiệp.

**Cách giảm rủi ro:**
- Chạy pilot nhỏ với 5-10 nhân viên vận hành hoặc operations manager.
- Dùng Wizard-of-Oz để kiểm chứng hành vi trước khi đầu tư build model phức tạp.
- Ghi nhận đầy đủ lý do Reject/Edit để hiểu vấn đề nằm ở data, recommendation, quyền quyết định hay trust.
- So sánh thời gian ra quyết định với baseline hiện tại.
- Bắt đầu với một nhóm SKU/category có dữ liệu tương đối ổn định để giảm nhiễu.
- Mời operations manager review weekly các recommendation đã accept/reject để đánh giá tính hợp lý thực tế.
- Tách rõ lỗi do model, lỗi do data và lỗi do constraint vận hành chưa được đưa vào hệ thống.
- Không mở rộng sang automation nếu chưa có đủ bằng chứng về trust và outcome an toàn.
- Thiết kế fallback UX kỹ để AI không đưa ra recommendation quá tự tin trong trường hợp dữ liệu yếu.
- Đo cả impact tích cực và guardrail để tránh tối ưu một chiều.

**Điều tôi sẽ làm nếu có thêm thời gian:**
- Xây một prototype UI hiển thị danh sách recommendation, explanation, confidence và expected impact.
- Tạo một bộ dữ liệu giả lập gồm 10 cửa hàng và 50 SKU để demo decision flow.
- Thiết kế event logging schema cho Accept / Reject / Edit / Ignore.
- Viết cụ thể rule tính stockout risk, overstock risk và transfer quantity.
- Tạo dashboard pilot review cho operations manager.
- Chuẩn bị interview script cho user pilot để hiểu sâu trust factor.
- So sánh 2 phiên bản recommendation: có explanation vs không có explanation.
- Thử nghiệm cách hiển thị confidence: phần trăm, nhãn High/Medium/Low, hoặc warning message.

---

**Open questions:**

1. Yếu tố nào ảnh hưởng mạnh nhất đến trust của user với AI: độ chính xác, explanation, confidence score, expected impact hay khả năng chỉnh sửa recommendation?  
2. Nên pricing theo số cửa hàng, số SKU, số recommendation được xử lý, hay theo value tạo ra như doanh thu tránh mất từ stockout?  
3. Threshold nào là đủ để chuyển từ decision-support sang automation? Ví dụ cần bao nhiêu tuần accept rate ổn định và bao nhiêu recommendation không gây negative outcome?  
4. Recommendation nên ưu tiên giảm stockout, giảm overstock, hay tối ưu cân bằng giữa hai mục tiêu? Nếu hai mục tiêu xung đột, hệ thống nên ưu tiên theo rule nào?  
5. Ai là người có quyền phê duyệt cuối cùng khi recommendation ảnh hưởng đến nhiều cửa hàng hoặc nhiều khu vực?  
6. Hệ thống nên xử lý thế nào với SKU mới chưa có đủ lịch sử bán hàng? Có nên dùng category-level average để hỗ trợ không?  
7. Nếu tồn kho trên hệ thống sai so với thực tế tại cửa hàng, quy trình feedback và correction nên diễn ra như thế nào?  
8. Có nên cho store manager phản hồi trực tiếp trên recommendation hay chỉ operations staff được phản hồi?  
9. Khi user edit recommendation, hệ thống nên học ngay từ chỉnh sửa đó hay cần operations manager xác nhận trước?  
10. Expected impact nên hiển thị bằng số đơn hàng, doanh thu, số ngày stockout tránh được, hay kết hợp cả ba?  
11. Mức confidence nên hiển thị bằng phần trăm hay bằng nhãn High/Medium/Low để user dễ hiểu hơn?  
12. Khi recommendation bị reject vì constraint vận hành ngoài dữ liệu, làm thế nào để đưa constraint đó vào rule ở các lần sau?  

---
