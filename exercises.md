# K4 — Ngày 1: Bài Tập & Phản Ánh
## Khám Phá LLM API | Phiếu Thực Hành

**Thời lượng:** 14h00–18h00
**Cách làm:** Trả lời từng câu ngay sau khi hoàn thành block tương ứng —
đừng để dồn hết về cuối buổi. Thay dòng `*Câu trả lời của bạn*` bằng câu
trả lời thật (chấm tự động sẽ đếm số câu đã trả lời).

---

## Block 1 — API Cơ Bản (trả lời sau Checkpoint 1)

### Câu 1.1 — Độ nhạy của temperature
Gọi `call_openai` với temperature 0.0, 0.7, 1.2 và 1.8 dùng prompt
**"Hãy kể cho tôi một sự thật thú vị về Hà Nội."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi? Ở mức nào phản hồi bắt đầu
kém mạch lạc?** (2–3 câu)
>Bạn có thể viết đúng 2–3 câu như sau:

> **Khi tăng giá trị `temperature`, phản hồi của mô hình trở nên đa dạng và sáng tạo hơn. Ở mức 0.0 và 0.7, câu trả lời thường rõ ràng, nhất quán và bám sát câu hỏi. Từ khoảng 1.2, phản hồi bắt đầu kém mạch lạc hơn, và ở mức 1.8 có xu hướng lan man hoặc ít liên quan hơn.**


### Câu 1.2 — Chọn temperature cho sản phẩm
**Bạn sẽ đặt temperature bao nhiêu cho trợ lý soạn thảo hợp đồng pháp lý,
và bao nhiêu cho trợ lý viết slogan quảng cáo? Giải thích khác biệt.**
> temperature dùng cho trợ lý soạn thảo hợp đồng pháp lý : 0.0 
> temperature dùng cho trợ lý sologan quảng cáo : 1.2 - 1.4

### Câu 1.3 — Đánh đổi chi phí
Kịch bản: 20.000 người dùng hoạt động mỗi ngày, mỗi người gọi API 2 lần,
mỗi lần trung bình ~500 token đầu ra.

**Ước tính chi phí mỗi ngày của model lớn so với model nhỏ cho workload này
(dựa trên bảng giá trong template). Nêu một trường hợp model lớn xứng đáng
với chi phí và một trường hợp model nhỏ là lựa chọn đúng:**
> Với 20.000 người dùng, mỗi người gọi API 2 lần/ngày và mỗi lần sinh 500 output tokens, GPT-4o có chi phí khoảng 200 USD/ngày, trong khi GPT-4o-mini chỉ khoảng 12 USD/ngày. Model lớn phù hợp cho các tác vụ yêu cầu chất lượng suy luận cao như phân tích tài liệu hoặc hỗ trợ chuyên môn. Model nhỏ phù hợp cho chatbot FAQ, nền tảng dịch thuật,v.v..

---

## Block 2 — System Prompt & Token (trả lời sau Checkpoint 2)

### Câu 2.1 — Sức mạnh của persona
Gọi `chat_with_system_prompt` hai lần với cùng câu hỏi
**"Giải thích máy học (machine learning) là gì?"** nhưng hai system prompt
khác nhau:
- "Bạn là một nhà thơ, trả lời mọi thứ bằng hình ảnh ví von, tránh thuật ngữ."
- "Bạn là kỹ sư phần mềm senior, trả lời chính xác, có ví dụ code khi phù hợp."

**Hai phản hồi khác nhau như thế nào (giọng văn, độ dài, mức kỹ thuật)?
Từ đó rút ra system prompt điều khiển được những khía cạnh nào của phản hồi?**
(3–4 câu)
> Hai phản hồi khác nhau rõ rệt về giọng văn, cách diễn đạt và mức độ kỹ thuật. Với vai trò nhà thơ, câu trả lời sử dụng nhiều hình ảnh ví von, ngôn ngữ giàu cảm xúc và hạn chế thuật ngữ chuyên môn. Với vai trò kỹ sư phần mềm senior, phản hồi chính xác hơn, mang tính kỹ thuật, có thể kèm ví dụ hoặc đoạn mã minh họa. Điều này cho thấy system prompt có thể điều khiển vai trò, phong cách, mức độ chi tiết, cách diễn đạt và đối tượng mà mô hình hướng đến.

### Câu 2.2 — tiktoken vs đếm từ
Chọn một đoạn văn tiếng Việt ~150 từ. So sánh số token theo `count_tokens`
(tiktoken) với ước lượng `số từ / 0.75` mà Part 1 đã dùng.

**Hai con số chênh nhau bao nhiêu phần trăm? Nếu dùng ước lượng thô để dự
toán ngân sách API cho ứng dụng tiếng Việt, bạn sẽ dự toán thiếu hay thừa —
và vì sao?**
> 5%. Thiếu ngân sách do tiếng việt tiêu tốn token hơn  các  ngôn ngữ khác  như tiếng anh vì tiếng việt các dấu cũng tính là 1 ký tự 

---

## Block 3 — Streaming & Độ Bền (trả lời sau Checkpoint 3)

### Câu 3.1 — Trải nghiệm người dùng với streaming
**Xét ba ứng dụng: (a) chatbot văn bản, (b) trợ lý giọng nói đọc to phản hồi,
(c) pipeline dịch tài liệu chạy ngầm ban đêm. Ứng dụng nào hưởng lợi nhiều
nhất từ streaming, ứng dụng nào không cần — và tại sao?** (1 đoạn văn)
> Hưởng lợi nhiều nhất là a và b ứng dụng c không cần vì streaming c chạy ngầm trong khi streaming hướng tới trải nghiệm và cách thức sinh văn bản hướng tới người sử dụng với chatbot văn bản có thể thấy nhiều model AI hiện tại sử dụng streaming để cải thiện trải nghiệm người dùng, với trợ lý giọng nói streaming khiến việc đọc văn bản thành giọng nói trở nên mượt mà có ngắt quãng. 

### Câu 3.2 — Vì sao backoff theo cấp số nhân?
**Khi API quá tải và hàng nghìn client cùng retry, exponential backoff giúp
gì so với delay cố định? Tra cứu thêm: kỹ thuật "jitter" (thêm độ trễ ngẫu
nhiên) giải quyết vấn đề gì còn sót lại?**
> Exponential backoff giúp giảm áp lực lên API bằng cách tăng dần thời gian chờ giữa các lần retry, thay vì gửi lại request liên tục với delay cố định. Khi có hàng nghìn client cùng retry, cách này giúp tránh làm API tiếp tục quá tải và tăng khả năng request thành công. Tuy nhiên, nhiều client có thể retry cùng thời điểm gây ra hiện tượng "thundering herd". Kỹ thuật jitter thêm một khoảng thời gian ngẫu nhiên vào delay để phân tán các lần retry, giúp giảm việc nhiều request cùng gửi lại một lúc.

---

## Block 4 — Mini-Project (trả lời sau Checkpoint 4)

### Câu 4.1 — Thiết kế persona
**Viết lại system prompt bạn dùng cho trợ lý của mình. Chỉ ra 2 chỗ trong
prompt mà nếu xóa đi, hành vi trợ lý sẽ thay đổi rõ rệt — và mô tả thay đổi
đó:**
> System prompt của tôi: "Bạn là một trợ lý AI thân thiện, hỗ trợ người dùng bằng tiếng Việt. Hãy trả lời ngắn gọn, chính xác, dễ hiểu và đưa ra ví dụ khi cần thiết."
Nếu xóa phần "trả lời ngắn gọn, chính xác, dễ hiểu", trợ lý có thể đưa ra câu trả lời dài dòng hơn, ít tập trung và khó hiểu hơn. Nếu xóa phần "đưa ra ví dụ khi cần thiết", trợ lý sẽ ít minh họa thực tế hơn và câu trả lời có thể trở nên khó áp dụng.

### Câu 4.2 — Hạn chế & cải thiện
**Trợ lý của bạn giữ history 4 lượt cuối. Hãy mô tả một tình huống hội thoại
cụ thể mà giới hạn này khiến trợ lý trả lời sai/mất ngữ cảnh, và đề xuất một
cách khắc phục (ví dụ: tóm tắt các lượt cũ, tăng giới hạn có chọn lọc...):**
>í dụ, người dùng có thể bắt đầu cuộc hội thoại bằng việc cung cấp thông tin về một dự án dài, sau đó hỏi các câu hỏi liên quan ở những lượt tiếp theo. Khi vượt quá 4 lượt, các thông tin quan trọng ở đầu cuộc trò chuyện bị loại khỏi history khiến trợ lý không còn nhớ yêu cầu ban đầu và có thể trả lời sai ngữ cảnh. Một cách khắc phục là tạo bản tóm tắt các lượt hội thoại cũ trước khi cắt history hoặc chỉ lưu lại những thông tin quan trọng thay vì toàn bộ nội dung.

---

## Danh Sách Kiểm Tra Nộp Bài

- [ ] `python grade.py` — xem điểm tự động, mục tiêu ≥ 75/100
- [ ] Cả 4 checkpoint pytest đều pass
- [ ] Tất cả 9 câu trong file này đã được trả lời
- [ ] Đã copy bài làm vào folder `solution/`, push lên GitHub cá nhân và nộp link repo vào vlearn (theo hướng dẫn README)
