# Day 17 Submission

**Student:** Lưu Thị Ngọc Quỳnh  
**Date:** 24 - 04 - 2026  
**Product idea:** AI hỗ trợ điều phối tồn kho giữa các cửa hàng trong chuỗi bán lẻ

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Người vận hành chuỗi bán lẻ sẽ tin tưởng, hiểu được lý do, và thật sự dùng gợi ý điều chuyển tồn kho của AI để ra quyết định trong công việc hằng ngày, thay vì tiếp tục dựa chủ yếu vào Excel và kinh nghiệm cá nhân.

**Vì sao đây là giả định rủi ro nhất:**  
Nếu người dùng chỉ xem gợi ý nhưng không hành động, sản phẩm sẽ không tạo được giá trị kinh doanh dù mô hình dự báo có độ chính xác tốt. MVP vì vậy phải kiểm chứng hành vi ra quyết định, không chỉ kiểm chứng khả năng hiển thị insight.

---

### In-Scope (tối đa 3)

- **Phát hiện sớm nguy cơ thiếu hàng / dư hàng**
  - Mô tả: Hệ thống phát hiện các SKU có nguy cơ stockout hoặc overstock trong 3-7 ngày tới dựa trên lịch sử bán hàng, tồn kho hiện tại, tốc độ bán trung bình và ngưỡng an toàn tối thiểu.
  - Output tối thiểu: danh sách SKU rủi ro theo từng cửa hàng, mức độ ưu tiên, số ngày còn lại trước khi thiếu hàng hoặc dư hàng.
  - Test giả định: AI có giúp người dùng nhận ra vấn đề sớm hơn so với cách kiểm tra thủ công không?

- **Gợi ý điều chuyển tồn kho giữa các cửa hàng (Core Feature)**
  - Mô tả: Hệ thống đề xuất cụ thể: chuyển từ cửa hàng nào → đến cửa hàng nào → số lượng bao nhiêu → trước ngày nào.
  - Output tối thiểu: đề xuất điều chuyển có lý do rõ ràng, ví dụ cửa hàng A dư 40 sản phẩm, cửa hàng B có nguy cơ thiếu 25 sản phẩm trong 5 ngày tới.
  - Test giả định: Người dùng có sử dụng recommendation của AI để ra quyết định hay không?

- **Decision Interface (Accept / Reject recommendation)**
  - Mô tả: UI cho phép người dùng chấp nhận hoặc từ chối gợi ý, kèm lý do, mức độ ưu tiên và ghi chú vận hành.
  - Output tối thiểu: mỗi recommendation có trạng thái Accepted, Rejected, Edited hoặc Ignored để đo hành vi thật.
  - Test giả định: Người dùng có thực sự hành động trên suggestion hay chỉ xem cho biết?

---

### Out-of-Scope

- **Optimization model nâng cao (LP, network flow)**
  - Lý do: Chưa cần tối ưu toàn cục để kiểm chứng giá trị cốt lõi. MVP chỉ cần chứng minh người dùng có tin và dùng recommendation hay không.

- **Real-time data pipeline**
  - Lý do: Snapshot data theo ngày đủ để validate MVP vì quyết định điều chuyển trong bán lẻ thường không cần cập nhật theo từng phút.

- **Automation hoàn toàn (auto transfer)**
  - Lý do: Chưa có trust thì không thể tự động hóa. Giai đoạn đầu cần human-in-the-loop để giảm rủi ro vận hành.

- **Advanced ML models (deep learning, transformer)**
  - Lý do: Overkill cho giai đoạn validate. Mô hình khó giải thích có thể làm giảm niềm tin của người dùng.

- **External data integration (weather, promotion, macro trend)**
  - Lý do: Tăng complexity nhưng chưa cần thiết. Các yếu tố này chỉ nên bổ sung sau khi MVP chứng minh được repeat usage.

---

### Non-Goals

- Không thay thế hoàn toàn con người trong việc ra quyết định.
- Không xây dựng lại hệ thống ERP/POS.
- Không giải toàn bộ bài toán supply chain end-to-end.
- Không tối ưu toàn hệ thống ngay từ MVP.
- Không đảm bảo độ chính xác tuyệt đối của forecast.
- Không tự động tạo lệnh điều chuyển nếu người dùng chưa xác nhận.

---

## 2. PRD Skeleton

### Problem Statement

> Nhân viên vận hành chuỗi bán lẻ đang ra quyết định điều chuyển tồn kho chậm, thiếu nhất quán và phụ thuộc nhiều vào kinh nghiệm cá nhân do dữ liệu bán hàng, tồn kho và nhu cầu từng cửa hàng bị phân tán. Điều này dẫn đến mất doanh thu từ stockout, tăng chi phí tồn kho dư và tạo ra nhiều quyết định điều chuyển phản ứng muộn.

**Tác động kinh doanh cần giải quyết:**
- Giảm số trường hợp cửa hàng thiếu hàng trong khi cửa hàng khác vẫn còn dư hàng.
- Giảm thời gian phân tích thủ công bằng Excel hoặc dashboard rời rạc.
- Tăng tính nhất quán của quyết định điều chuyển giữa các nhân viên vận hành.

---

### Target User

> Nhân viên vận hành chuỗi bán lẻ, chịu trách nhiệm theo dõi tồn kho và ra quyết định điều chuyển hàng hóa giữa nhiều cửa hàng trong hệ thống.

**User profile cụ thể:**
- Quản lý 10-50 cửa hàng hoặc một nhóm cửa hàng theo khu vực.
- Theo dõi hàng trăm đến hàng nghìn SKU.
- Đang dùng Excel, POS export hoặc ERP report để kiểm tra tồn kho.
- Có quyền đề xuất hoặc phê duyệt điều chuyển hàng, nhưng vẫn cần lý do rõ ràng để hành động.

**Pain points chính:**
- Khó biết SKU nào cần ưu tiên xử lý trước.
- Mất nhiều thời gian so sánh tồn kho giữa các cửa hàng.
- Không chắc nên chuyển bao nhiêu để tránh tạo thiếu hàng ở cửa hàng gửi.
- Thiếu bằng chứng để tự tin thuyết phục quản lý hoặc cửa hàng thực hiện điều chuyển.

---

### User Stories

**User Story 1:**
> As a nhân viên vận hành chuỗi bán lẻ,  
> I want phát hiện sớm các SKU có nguy cơ thiếu hoặc dư hàng và nhận được gợi ý điều chuyển cụ thể,  
> so that tôi có thể ra quyết định nhanh hơn và tránh mất doanh thu do stockout hoặc tồn kho dư thừa.

**Acceptance criteria:**
- Người dùng thấy danh sách SKU rủi ro được sắp xếp theo mức độ ưu tiên.
- Mỗi SKU có lý do rủi ro: tốc độ bán, tồn kho hiện tại, dự báo số ngày còn hàng.
- Người dùng có thể lọc theo cửa hàng, SKU, mức độ rủi ro và thời gian cần xử lý.

**User Story 2:**
> As a nhân viên vận hành chuỗi bán lẻ,  
> I want hiểu rõ tác động của từng phương án điều chuyển, ví dụ nếu không chuyển sẽ mất bao nhiêu đơn hàng hoặc doanh thu,  
> so that tôi có thể tự tin ra quyết định thay vì dựa vào cảm tính hoặc kinh nghiệm cá nhân.

**Acceptance criteria:**
- Mỗi recommendation hiển thị expected impact: số đơn có thể cứu, số ngày stockout có thể tránh, hoặc lượng tồn dư có thể giảm.
- Người dùng có thể Accept, Reject hoặc Edit số lượng điều chuyển.
- Khi Reject, hệ thống ghi nhận lý do để cải thiện recommendation sau này.

---

### AI-Specific

#### Model Selection

- **Model:**  
  - Time-series forecasting đơn giản cho demand trong ngắn hạn, ví dụ moving average, ARIMA hoặc regression-based forecast.  
  - Rule-based + heuristic recommendation để chọn cửa hàng gửi, cửa hàng nhận và số lượng điều chuyển.  
  - Confidence scoring dựa trên độ ổn định của sales history, độ lệch tồn kho và độ đầy đủ của dữ liệu.

- **Lý do chọn:**
  - Dễ triển khai trong MVP và phù hợp timeline 4-6 tuần.
  - Có thể giải thích cho người dùng vận hành: "vì cửa hàng A bán chậm, cửa hàng B bán nhanh".
  - Không yêu cầu lượng dữ liệu lớn như deep learning.
  - Dễ kiểm thử bằng dữ liệu lịch sử và dễ điều chỉnh rule khi nhận feedback.

- **Trade-offs chấp nhận:**
  - Độ chính xác chưa tối ưu trong các trường hợp nhu cầu biến động mạnh.
  - Không capture được pattern phức tạp như promotion, mùa vụ đặc biệt hoặc sự kiện địa phương.
  - Recommendation có thể chưa tối ưu toàn cục, nhưng vẫn đủ để kiểm chứng hành vi sử dụng.

- **Trade-offs không chấp nhận:**
  - Gợi ý không giải thích được.
  - Latency cao làm chậm quyết định.
  - Đưa ra recommendation khi dữ liệu thiếu hoặc độ tin cậy thấp mà không cảnh báo.
  - Tự động điều chuyển hàng khi người dùng chưa xác nhận.

---

#### Data Requirements

- **Nguồn dữ liệu:**
  - Sales history theo SKU, cửa hàng và ngày.
  - Inventory snapshot hiện tại theo SKU và cửa hàng.
  - Store master data: vị trí, khu vực, nhóm cửa hàng, sức chứa hoặc giới hạn tồn kho nếu có.
  - Product master data: SKU, category, giá bán, lead time nội bộ nếu có.

- **Owner:**
  - Doanh nghiệp bán lẻ, cụ thể là team vận hành, supply chain hoặc IT/data.

- **Update frequency:**
  - Daily batch là đủ cho MVP.
  - Dữ liệu nên được cập nhật trước giờ người vận hành bắt đầu ra quyết định trong ngày.

- **Rủi ro về data quality:**
  - Thiếu dữ liệu lịch sử hoặc dữ liệu không đủ dài.
  - Sai lệch tồn kho do kiểm kê chậm, mất hàng hoặc giao dịch POS chưa đồng bộ.
  - SKU mới không đủ data để forecast.
  - Dữ liệu promotion không có, khiến nhu cầu tăng đột biến bị hiểu sai.
  - Cửa hàng có hành vi bán bất thường do sự kiện địa phương.

- **Data quality check tối thiểu:**
  - Loại bỏ SKU có sales history quá ngắn khỏi recommendation tự tin cao.
  - Flag cửa hàng có tồn kho âm hoặc tồn kho thay đổi bất thường.
  - Hiển thị confidence thấp khi dữ liệu không đủ hoặc không ổn định.

---

#### Fallback UX

- **Chiến lược:**
  - Expectation Management.
  - Human-in-the-loop.
  - Progressive trust: chỉ tăng mức tự động hóa khi có bằng chứng người dùng tin và kết quả tốt.

- **Trigger:**
  - Confidence score < 70%.
  - Thiếu dữ liệu lịch sử.
  - Pattern bán hàng bất thường.
  - Tồn kho hiện tại có dấu hiệu sai lệch hoặc âm.
  - SKU mới, SKU đang chạy promotion hoặc SKU có nhu cầu tăng đột biến.

- **Hành động hệ thống:**
  - Hiển thị: "Không đủ dữ liệu để đưa ra gợi ý đáng tin cậy".
  - Highlight SKU có biến động mạnh để người dùng tự kiểm tra.
  - Cho phép người dùng xem dữ liệu nền: sales trend, tồn kho hiện tại, số ngày còn hàng.
  - Không đưa recommendation định lượng nếu confidence quá thấp; chỉ đưa cảnh báo cần kiểm tra.

- **User options:**
  - Accept recommendation.
  - Reject recommendation và chọn lý do.
  - Edit số lượng hoặc cửa hàng nhận/gửi trước khi chấp nhận.
  - Tự ra quyết định khi AI không đủ tự tin.
  - Bỏ qua suggestion.

- **Nguyên tắc thiết kế:**
  > AI không được "im lặng sai" - phải thể hiện rõ mức độ tự tin, lý do đưa ra gợi ý và trường hợp nào không nên tin vào gợi ý.

---

### Success Metrics

- **Primary metric:**
  > % user accept ≥ 2 recommendations trong 7 ngày.

- **Ngưỡng thành công:**
  > ≥ 30% user đạt trong pilot đầu tiên.

- **Timeframe:**
  > 4-8 tuần sau pilot.

- **Supporting metrics:**
  - Median time-to-decision giảm ít nhất 30% so với quy trình hiện tại.
  - ≥ 60% accepted recommendations được người dùng đánh giá là "hợp lý" sau khi xem.
  - ≥ 50% rejected recommendations có lý do được ghi nhận để học từ feedback.
  - Số SKU có nguy cơ stockout được phát hiện trước ít nhất 2 ngày tăng so với baseline.

- **Guardrail metrics:**
  - Tỷ lệ recommendation bị reject vì "dữ liệu sai" không vượt quá 20%.
  - Không tăng số trường hợp cửa hàng gửi bị thiếu hàng sau điều chuyển.
  - Không làm người dùng mất thêm thời gian so với quy trình cũ trong tuần pilot đầu tiên.

---

### Dependencies & Constraints

- Access dữ liệu bán hàng và tồn kho tối thiểu 3-6 tháng.
- Cần định nghĩa SKU, store ID và inventory snapshot nhất quán giữa các hệ thống.
- Không có real-time system trong MVP.
- Timeline: MVP trong 4-6 tuần.
- Cần ít nhất 5-10 người dùng pilot để quan sát hành vi accept/reject.
- Không có constraint pháp lý đặc biệt, nhưng cần bảo mật dữ liệu kinh doanh nội bộ.
- Cần sự tham gia của operations manager để xác nhận recommendation có hợp lý về mặt thực tế hay không.

---

## 3. Hypothesis Table

| Hypothesis | Riskiest assumption | Cheapest test | Success signal | Failure signal |
|---|---|---|---|---|
| H1: Recommendation giúp user ra quyết định nhanh hơn | User tin và hành động theo gợi ý | Wizard-of-Oz với recommendation do rule/manual tạo ra | ≥30% user accept ít nhất 2 gợi ý trong 7 ngày | User chỉ xem nhưng không accept hoặc quay lại Excel |
| H2: Explanation làm tăng trust | User cần hiểu lý do trước khi accept | A/B test: gợi ý có explanation vs không có explanation | Tỷ lệ accept của bản có explanation cao hơn ít nhất 15% | User vẫn reject vì không tin hoặc không hiểu |
| H3: Cảnh báo confidence thấp giúp tránh mất trust | User đánh giá cao sự minh bạch của AI | Prototype có confidence score và fallback message | User ít phàn nàn về gợi ý sai, hiểu khi nào không nên dùng AI | User thấy AI thiếu chắc chắn và bỏ qua toàn bộ hệ thống |

### Hypothesis 1

> "Chúng tôi tin rằng việc cung cấp gợi ý điều chuyển tồn kho có giải thích rõ ràng sẽ giúp nhân viên vận hành chuỗi bán lẻ ra quyết định nhanh hơn và giảm tình trạng thiếu hàng.  
> Chúng tôi sẽ biết mình đúng khi thấy ≥30% user accept ít nhất 2 gợi ý trong vòng 7 ngày, và median time-to-decision giảm ít nhất 30% so với quy trình hiện tại."

---

**Riskiest assumption:**
> User sẽ tin tưởng và hành động theo recommendation của AI khi recommendation có lý do rõ ràng, confidence score và tác động kinh doanh cụ thể.

---

**Cách test cheapest:**

- Sử dụng **Wizard-of-Oz MVP**
  - Backend: rule-based hoặc manual recommendation do người trong team chuẩn bị.
  - Frontend: hiển thị như AI decision copilot.
  - Dữ liệu: dùng sales history và inventory snapshot thật hoặc dữ liệu pilot đã ẩn thông tin nhạy cảm.
- Quan sát:
  - User có accept suggestion không.
  - User có edit recommendation trước khi accept không.
  - User có quay lại dùng không.
  - User mất bao lâu để đưa ra quyết định so với cách cũ.
  - Lý do reject phổ biến là gì: không tin dữ liệu, không hợp lý vận hành, thiếu giải thích, hoặc không đủ quyền quyết định.
- Bằng chứng cần thu thập:
  - Event log Accept / Reject / Edit / Ignore.
  - Interview ngắn sau phiên dùng thử.
  - So sánh với baseline từ quy trình Excel/dashboard hiện tại.

---

## 4. PMF Scorecard

### Aha Moment

> Người dùng lần đầu tiên nhận một gợi ý điều chuyển cụ thể, hiểu được lý do, thấy được tác động nếu không hành động, và chọn Accept hoặc Edit thay vì tự phân tích lại từ đầu bằng Excel.

**Dấu hiệu Aha Moment mạnh:**
- User nói recommendation "đúng thứ tôi đang cần kiểm tra".
- User hỏi cách áp dụng cho nhiều SKU/cửa hàng hơn.
- User quay lại dùng trong các ngày tiếp theo mà không cần nhắc.

---

### Actionable Metric

> % user accept recommendation ≥ 2 lần trong 7 ngày.

**Vì sao actionable:**  
Metric này đo hành vi ra quyết định thật, không chỉ đo việc user mở dashboard. Nếu user accept lặp lại, điều đó cho thấy sản phẩm có khả năng trở thành một phần trong workflow vận hành.

**Cách tính:**
> Activated user rate = số user accept ít nhất 2 recommendations trong 7 ngày / tổng số user active trong pilot.

---

### PMF Method

- Aha Moment tracking.
- Cohort analysis theo tuần pilot.
- Qualitative interview với user đã accept và user đã reject.
- So sánh workflow trước/sau: thời gian ra quyết định, số bước thủ công, mức độ tự tin.

- **Ngưỡng thành công:**
  > ≥ 30% user đạt trong 7 ngày.

- **Tín hiệu mở rộng sau MVP:**
  > Nếu nhóm user đã accept tiếp tục dùng trong 3-4 tuần và chủ động yêu cầu thêm category/cửa hàng, đây là tín hiệu có thể mở rộng pilot.

---

### Vanity Metrics tôi sẽ KHÔNG dùng

- Số lượt đăng ký.
- Số lượt mở dashboard.
- Tổng số user.
- Page views.
- Số recommendation được tạo ra nhưng không được đọc hoặc không được hành động.
- Forecast accuracy trung bình nếu không gắn với quyết định vận hành.

---

## 5. AI Critique Log

**Issue 1:** In-scope quá rộng  
→ Action: Accept → giảm xuống còn 3 feature cốt lõi: phát hiện rủi ro, gợi ý điều chuyển, và decision interface.  
→ Lý do: MVP cần test trust và hành vi accept/reject, không cần giải toàn bộ supply chain.

**Issue 2:** Metric chưa actionable  
→ Action: Accept → chuyển sang repeat usage và decision behavior.  
→ Lý do: Mở dashboard không chứng minh sản phẩm tạo giá trị; accept recommendation lặp lại là tín hiệu mạnh hơn.

**Issue 3:** Fallback UX mơ hồ  
→ Action: Accept → thêm trigger cụ thể như confidence < 70%, thiếu data, tồn kho bất thường, SKU mới hoặc pattern đột biến.  
→ Lý do: AI trong bài toán vận hành phải minh bạch khi không đủ chắc chắn.

**Issue 4:** Chưa làm rõ vì sao không dùng model phức tạp  
→ Action: Accept → bổ sung trade-off giữa interpretability, tốc độ triển khai và accuracy.  
→ Lý do: Với MVP, model dễ giải thích quan trọng hơn model phức tạp nhưng khó được người dùng tin.

**Issue 5:** Chưa gắn success metric với tác động kinh doanh  
→ Action: Accept → bổ sung supporting metrics và guardrail metrics.  
→ Lý do: Điểm số cao hơn khi metric không chỉ đo product usage mà còn bảo vệ outcome vận hành.

---

### Thay đổi lớn nhất giữa Version A và Version B

> Chuyển từ hướng "AI dashboard hiển thị dữ liệu" sang "AI decision copilot hỗ trợ ra quyết định", tập trung vào hành vi accept/reject, trust, explanation và tác động vận hành thay vì chỉ hiển thị insight.

**Ý nghĩa của thay đổi:**  
Sản phẩm không chỉ trả lời câu hỏi "đang có vấn đề gì?" mà còn giúp người dùng trả lời câu hỏi quan trọng hơn: "tôi nên làm gì tiếp theo, vì sao, và mức độ rủi ro là bao nhiêu?".

---

## 6. Self-assessment

**Mắt xích yếu nhất:**
> Hypothesis testing ngoài thực tế vẫn là mắt xích yếu nhất vì bài làm hiện mới dựa trên logic sản phẩm, chưa có dữ liệu quan sát từ user thật.

**Cách giảm rủi ro:**
- Chạy pilot nhỏ với 5-10 nhân viên vận hành hoặc operations manager.
- Dùng Wizard-of-Oz để kiểm chứng hành vi trước khi đầu tư build model phức tạp.
- Ghi nhận đầy đủ lý do Reject/Edit để hiểu vấn đề nằm ở data, recommendation, quyền quyết định hay trust.
- So sánh thời gian ra quyết định với baseline hiện tại.

---

**Open questions:**

1. Yếu tố nào ảnh hưởng mạnh nhất đến trust của user với AI: độ chính xác, explanation, confidence score, hay khả năng chỉnh sửa recommendation?  
2. Nên pricing theo số cửa hàng, số SKU, hay theo value tạo ra như doanh thu tránh mất từ stockout?  
3. Threshold nào là đủ để chuyển từ decision-support sang automation?  
4. Recommendation nên ưu tiên giảm stockout, giảm overstock, hay tối ưu cân bằng giữa hai mục tiêu?  
5. Ai là người có quyền phê duyệt cuối cùng khi recommendation ảnh hưởng đến nhiều cửa hàng hoặc nhiều khu vực?  
