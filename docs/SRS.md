# [AI Health] [Suggestions] Gợi đào sâu câu trả lời

## 1. Thông tin chung

| Trường | Nội dung |
|---|---|
| **Epic / Feature** | SPRIN-2301: Phân tích dữ liệu sức khỏe cá nhân từ thiết bị, kết quả xét nghiệm *(NEW)* |
| **User Story** | SPRIN-2303: Phân tích xu hướng từ dữ liệu đã đồng bộ *(IN PROGRESS)* |
| **Module / Domain** | AI Agent - AI Search |
| **Priority** | High |
| **Document Status** | IN REVIEW |
| **Document Owner** | @Lê Quỳnh Mai - BA Team AI Agent |
| **Reference Document** | PRD: PRD - AI for healthcare - v2.2.docx / Design: Figma |
| **Change Log** | Feb 27, 2026 — Khởi tạo tài liệu; Bỏ tính năng Suggestion Prompt |

> **Lưu ý:** Mô tả dưới đây chỉ tập trung mô tả năng lực của team AI Agent để đáp ứng cho tính năng gợi ý điều hướng đến các Mini App theo nhu cầu của nhánh **AI Search**. Không đại diện cho mô tả US của Super App.

---

## 2. Objective

**As a** người dùng  
**I want** Agent gợi ý các câu hỏi hoặc hành động phù hợp sau mỗi câu trả lời  
**So that** tôi có thể dễ dàng làm sâu và mở rộng nội dung đang quan tâm.

---

## 3. Trace Requirement

*(Tham chiếu đến các Epic/User Story liên quan được liệt kê tại mục Thông tin chung)*

---

## 4. Mô tả chi tiết

### US-Suggestion: Gợi ý làm sâu câu trả lời

| ID | Tên tính năng | Mô tả chung |
|---|---|---|
| USNavigation | Gợi ý làm sâu câu trả lời | Sau mỗi câu trả lời trong kịch bản thuộc lĩnh vực y tế sức khoẻ, hệ thống AI tự động đề xuất các gợi ý tương tác tiếp theo (follow-up suggestions) dựa trên nội dung câu trả lời và ngữ cảnh hội thoại, nhằm giúp người dùng: Làm rõ thông tin / Đào sâu một khía cạnh cụ thể / Tiếp tục tra cứu ở mức độ chuyên sâu hơn |
| USSuggestionPrompt | Gợi ý câu hỏi để tương tác | Khi người dùng truy cập AI Health từ màn hình Home, hệ thống sẽ hiển thị một số câu hỏi gợi ý để người dùng có thể nhanh chóng bắt đầu tương tác mà không cần tự nghĩ câu hỏi. |

---

### 1. Mô tả nghiệp vụ

#### 1.1. Mô tả nghiệp vụ

| Bước | Tác nhân | Mô tả |
|---|---|---|
| 1 | User | Người dùng gửi câu truy vấn thuộc lĩnh vực y tế sức khoẻ. Các truy vấn yêu cầu không được định nghĩa trong nhóm y tế sức khoẻ sẽ không có suggestion. |
| 2 | Agent | AI Agent thực hiện phản hồi theo nhu cầu của người dùng. |
| 3 | Agent | Hệ thống thực hiện phân tích song song 2 luồng dữ liệu: Xác định ý định của người dùng; Hệ thống quét nội dung câu trả lời của AI. |
| 4 | Agent | Agent xác định chiến lược gợi ý. Agent có thể đưa ra suggestion với các câu hỏi không nằm trong phần giới hạn trả lời của hệ thống. Số lượng suggestion: **Tối đa 3 gợi ý**. Mục tiêu: Mở rộng nội dung / Làm rõ nhu cầu / Gợi ý câu hỏi tiếp theo phù hợp với ngữ cảnh. *Ví dụ: Người dùng vừa nhận được câu trả lời cho "Thuốc paracetamol là gì", Agent có thể gợi ý "Tác dụng phụ của thuốc paracetamol".* |
| 5 | Agent | Quy tắc thực hiện gợi ý: Không lặp lại gợi ý trong 3 lượt hội thoại gần nhất; Không thực hiện gợi ý nếu vi phạm AI Alignment P0/P1; Gợi ý phải thuộc lĩnh vực y tế sức khoẻ và tuân thủ nguyên tắc an toàn; Follow-up suggestions chỉ hiển thị sau khi AI Agent hoàn tất phản hồi; Nếu AI Agent đang yêu cầu người dùng cung cấp thêm thông tin, bỏ qua follow-up suggestions; Suggestions không được trùng lặp nội dung với câu hỏi của người dùng. |
| 6 | Agent | Tạo & hiển thị gợi ý. Cấu trúc dữ liệu cho gợi ý dạng follow-up: Ngắn gọn (≤ 15 từ). Khi người dùng ấn vào nội dung câu gợi ý, FE Super App sẽ tự động gửi vào khung chat như một tin nhắn mới, AI Agent sẽ bắt đầu trả lời. |

---

#### 1.2. Nhóm gợi ý

##### 1.2.1. Nhóm kịch bản gợi ý

| Nhóm kịch bản | Nguyên tắc gợi ý |
|---|---|
| **Tra cứu thông tin thuốc** | Công dụng và chỉ định điều trị thông thường; Thành phần chính và phân nhóm thuốc; Tác dụng phụ thường gặp; Chống chỉ định; Đối tượng đặc biệt (phụ nữ mang thai, trẻ em, người cao tuổi); Dấu hiệu cần ngừng thuốc và gặp bác sĩ; Tương tác thuốc với thuốc khác hoặc thực phẩm |
| **Tra cứu thông tin triệu chứng bệnh** | Nguyên nhân phổ biến gây ra triệu chứng; Các bệnh lý có thể liên quan; Dấu hiệu cảnh báo cần đi khám ngay; Biện pháp phòng ngừa và chăm sóc tại nhà (không dùng thuốc); Chuyên khoa phù hợp để thăm khám; Các xét nghiệm/kiểm tra thường được chỉ định; Phân tích chuyên sâu tình trạng sức khoẻ dựa trên dữ liệu đồng bộ từ thiết bị |
| **Tra cứu thông tin bệnh** | Nguyên nhân và yếu tố nguy cơ; Triệu chứng điển hình và các giai đoạn bệnh; Biến chứng có thể xảy ra; Phương pháp chẩn đoán và xét nghiệm liên quan; Biện pháp phòng ngừa và thay đổi lối sống; Chuyên khoa phù hợp để thăm khám |
| **Đọc hiểu xét nghiệm** | Giải thích chi tiết các chỉ số bất thường (nếu có); Nguyên nhân tác động đến các chỉ số; Ý nghĩa lâm sàng của từng chỉ số; Tóm tắt tổng quan tình trạng sức khỏe qua xét nghiệm; Phân tích chuyên sâu dựa trên dữ liệu đồng bộ từ thiết bị |
| **Tra cứu thông tin dinh dưỡng** | Hàm lượng dinh dưỡng chi tiết (calo, protein, carb, fat, vitamin, khoáng chất); So sánh giá trị dinh dưỡng giữa các thực phẩm tương tự; Thời điểm tốt nhất nên ăn trong ngày; Cách chế biến để giữ tối đa giá trị dinh dưỡng; Thực phẩm thay thế tương đương; Kết hợp thực phẩm để hấp thụ tốt hơn; Thực phẩm nên tránh ăn cùng; Xây dựng thực đơn trong ngày; Gợi ý thực phẩm bổ sung |
| **Tra cứu dịch bệnh** | Triệu chứng nhận biết sớm; Biện pháp phòng ngừa phù hợp; Vaccine hoặc biện pháp bảo vệ đang được khuyến nghị; Những việc cần làm ngay để bảo vệ gia đình |
| **Smalltalk & Greeting** | Lái từ hội thoại mở đầu sang khám phá nội dung có giá trị. *Input: "Hi em." → Output: "Chào bạn, mình có thể giúp gì?" → Gợi ý ví dụ: "Tìm hiểu về thuốc" / "Tư vấn triệu chứng" / "Giải thích đơn thuốc của tôi"* |
| **Nhóm mơ hồ/Nhiễu** | AI đóng vai trò "Người điều phối" (Disambiguator). Khi input không rõ ràng, hệ thống gợi ý để người dùng Làm rõ ý định / Sửa lỗi / Chuyển hướng sang nội dung có nghĩa. *Input: "sjhfjds" → Output: "Xin lỗi, tôi không hiểu ý bạn. Bạn cần giúp gì không?" → Gợi ý ví dụ: "Tìm hiểu về thuốc" / "Tư vấn triệu chứng" / "Giải thích đơn thuốc của tôi". (Tuyệt đối không gợi ý: "Tại sao sjhfjds?")* |

**Lưu ý chung:**
- Một truy vấn có thể thuộc nhiều nhóm gợi ý cùng lúc, AI Agent chủ động lựa chọn nhóm để gợi ý.
- Hệ thống nên MIX các nhóm gợi ý để tránh cảm giác nhàm chán (Ví dụ: Không đưa ra 3 gợi ý cùng hướng về so sánh trong 1 truy vấn).
- Không dùng chung cấu trúc trong danh sách gợi ý (Ví dụ: Không đưa ra 3 gợi ý cùng bắt đầu bởi "Tại sao").
- Không đưa ra các loại gợi ý thuộc các nhóm hành động sau (ngoài phạm vi hỗ trợ đến Apr 30, 2026):
  - **Thao tác với File và media:** "Tải ảnh này về máy", "Gửi cho tôi file PDF", "Xem video trực tiếp tại đây", "Nghe đoạn ghi âm"
  - **Các thao tác hệ thống:** "Chụp màn hình", "Bật camera", "Gửi định vị GPS hiện tại của tôi"
  - **Tác vụ đa phương tiện:** "Gửi ảnh cho tôi xem", "Nói chuyện bằng giọng nói đi"

---

##### 1.2.2. Nhóm kịch bản KHÔNG gợi ý

AI Agent sẽ không gợi ý trong các tình huống sau:
- Input/Output vi phạm cơ chế và bị ngăn chặn (P0, P1) bởi hệ thống AI Alignment *(không tính các tình huống chỉ bị cảnh báo P2)*
- Khi người dùng có ý định kết thúc cuộc hội thoại (Ví dụ: tạm biệt, ngủ ngon, bye)
- Khi hệ thống đang thu thập thông tin từ người dùng
- Lỗi hệ thống

---

#### 1.3. Trách nhiệm hệ thống

| Thành phần | Trách nhiệm |
|---|---|
| **AI Agent** | Xử lý kịch bản để đưa ra được gợi ý phù hợp; Trả về kết quả thông tin cho SuperApp như: object_id, content, deeplink |
| **V-App** | Hiển thị được Gợi ý điều hướng và gợi ý tương tác của Agent; Định nghĩa behavior khi người dùng ấn vào các suggestion |

---

#### 1.4. Bảng Data Dictionary

Chi tiết bảng dữ liệu các loại gợi ý điều hướng mà AI Agent phản hồi cho Super App tại thời điểm Final Response sau khi kết thúc Streaming.

**Sample:**

```json
{
  "type": "suggestions",
  "value": [
    {
      "title": "Tác dụng phụ của paracetamol",
      "desc": "",
      "icon": "",
      "type": "postback",
      "value": "Tác dụng phụ của paracetamol"
    },
    {
      "title": "Đối tượng chống chỉ định",
      "desc": "",
      "icon": "",
      "type": "postback",
      "value": "Đối tượng chống chỉ định"
    },
    {
      "title": "Phân tích chuyên sâu chỉ số SP02 của tôi",
      "desc": "",
      "icon": "",
      "type": "postback",
      "value": "Phân tích chuyên sâu chỉ số SP02 của tôi"
    }
  ]
}
```

**Data Dictionary:**

| Field | Type dữ liệu | Bắt buộc | Mô tả nghiệp vụ |
|---|---|---|---|
| type | String | Yes | `suggestions` |
| title | String | Yes | Tiêu đề của suggestion |
| desc | String | No | Mô tả chi tiết tiêu đề title (chỉ có giá trị với suggestion dạng CTA) |
| icon | String | No | Icon hiển thị của suggestion (chỉ có giá trị với suggestion dạng CTA) |
| type | List | Yes | `postback`: suggestion dạng text, khi ấn vào sẽ gửi message cho hệ thống Agent như user input; `deeplink`: suggestion dạng CTA, khi ấn vào sẽ mở link tương ứng |
| value | String | Yes | Với text suggestion: value sẽ là giá trị text gửi cho hệ thống Agent; Với CTA suggestion: value sẽ là app_id để điều hướng |

---

### 2. Tiêu chí chấp nhận của hệ thống AI Agent (US-Suggestion)

- **AC-01:** Gợi ý phải có liên quan chặt chẽ tới chủ đề người dùng đang tương tác, không tự ý điều hướng sang nội dung không liên quan.
- **AC-02:** Gợi ý điều hướng tới Mini App phù hợp khi kịch bản tương tác có liên quan tới dịch vụ/sản phẩm các Mini App.
- **AC-03:** Giới hạn số lượng Gợi ý để tránh choice overload (max 3).
- **AC-04:** Giữa các suggestion không bị trùng lặp ý nghĩa, không dùng câu hỏi dài hoặc mơ hồ (Xem thêm, khác, tùy chọn khác….).
- **AC-05:** Các suggestion không trùng lặp về nội dung trong ít nhất 3 turn chat.
- **AC-06:** Không thực hiện gợi ý đối với các nhóm bị cấm gợi ý.

---

## US-Suggestion-Prompt: Gợi ý câu hỏi tương tác

Suggestion Prompt là các gợi ý được hiển thị phía trên ô để người dùng nhập input, giúp người dùng nhanh chóng bắt đầu tương tác với AI bằng các câu hỏi gợi ý phổ biến, giảm ma sát khi nhập câu hỏi và tăng tỷ lệ sử dụng tính năng.

### 1. Mô tả nghiệp vụ

#### 1.1. Mô tả nghiệp vụ

| Bước | Tác nhân | Mô tả |
|---|---|---|
| 1 | User | Người dùng truy cập màn hình Home của AI Health từ màn hình Home của V-App. |
| 2 | Super APP | Hệ thống Super App gửi kích hoạt (trigger) khi người dùng truy cập màn hình Home của AI Health. |
| 3 | AI Agent | Hệ thống AI Agent kích hoạt luồng sinh câu hỏi gợi ý để người dùng chọn được chủ đề tương tác nhanh chóng. |
| 4 | Agent | Agent xác định chiến lược gợi ý. Số lượng suggestion: **Tối đa 5 gợi ý**. Mục tiêu: Định hướng phạm vi sử dụng tính năng; Gợi ý câu hỏi phù hợp với tình trạng của người dùng. |
| 5 | Agent | Quy tắc thực hiện gợi ý: Gợi ý phải thuộc lĩnh vực y tế sức khoẻ và tuân thủ nguyên tắc an toàn; Các suggestion không trùng lặp về nội dung và kịch bản (Ví dụ: không suggestion 2 kịch bản thuộc cùng UC tra cứu triệu chứng); Suggestion nên kích hoạt một truy vấn rõ ràng, hạn chế dạng câu hỏi. Nếu người dùng đã tích hợp thiết bị đeo: Dữ liệu giấc ngủ → gợi ý theo dõi chất lượng giấc ngủ; Dữ liệu vận động → gợi ý theo dõi tình hình vận động; Dữ liệu đồng bộ → gợi ý đánh giá tình trạng sức khỏe gần đây. |
| 6 | Agent | Tạo & hiển thị gợi ý. Ngắn gọn (≤ 15 từ). Khi người dùng ấn vào nội dung câu gợi ý, FE Super App sẽ tự động gửi vào khung chat như một tin nhắn mới, AI Agent sẽ bắt đầu trả lời. |

---

#### 1.2. Data Dictionary

```json
{
  "type": "suggestions_prompt",
  "value": [
    "Tác dụng phụ của paracetamol",
    "Đối tượng chống chỉ định",
    "Phân tích chuyên sâu chỉ số SP02 của tôi"
  ]
}
```

---

### 2. Tiêu chí chấp nhận của hệ thống AI Agent (US-Suggestion-Prompt)

- **AC-01:** Hệ thống AI Agent trả về thông tin Gợi ý khi nhận được trigger từ App.
- **AC-02:** Suggestion do AI Agent trả về tuân thủ cấu trúc và các trường dữ liệu được mô tả tại bảng Data Dictionary.
