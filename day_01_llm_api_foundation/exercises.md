# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Khi để temperature = 0.0, mình thấy câu trả lời khá an toàn, gần như lần nào cũng giống nhau và ít sáng tạo. Tăng lên 0.5–1.0 thì câu trả lời bắt đầu đa dạng hơn, cách diễn đạt cũng tự nhiên hơn. Nhưng đến 1.5 thì hơi không tốt, đôi lúc thêm thắt không cần thiết hoặc không còn sát ý ban đầu.*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Mình sẽ chọn khoảng 0.3. Vì với chatbot CSKH thì quan trọng nhất là trả lời đúng và rõ ràng, không nên quá sáng tạo. Mức này vẫn đủ tự nhiên nhưng không bị quá đi chệch hướng cài đặt ban đầu.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Lấy tỷ lệ giữa cost_per_1k_output_tokens của 2 model lần lượt là 0.010 cho gpt-4o và 0.0006 cho gpt-4o-mini, giả định 2 model được sử dụng với mức token giống hệt nhau, số lượng requests, người dùng là như nhau, thì gpt-4o sẽ đắt hơn gpt-4o-mini khoảng 0.010/0.0006=17 lần*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *GPT-4o đáng tiền khi cần xử lý những bài toán với tác vụ khó hơn, như lập trình chuyên sâu, đọc hiểu tài liệu dài, phân tích logic hoặc trả lời cần độ chính xác suy luận cao. Còn GPT-4o-mini thì hợp với các task đơn giản, VD như chatbot trả lời câu hỏi thường gặp hoặc xử lý dữ liệu hàng loạt, giúp tiết kiệm chi phí mà vẫn đủ dùng.*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Theo mình, streaming rất quan trọng trong mấy ứng dụng dạng chat vì người dùng sẽ thấy phản hồi xuất hiện dần dần, cảm giác nhanh hơn nhiều so với phải chờ full response. Đây là vấn đề "tốc độ phản hồi cảm nhận" (perceived latency) với một ứng dụng như chatbot để giữ chân người dùng, đặc biệt hữu ích khi câu trả lời dài để người dùng không phải chờ đợi màn hình trống. Ngược lại, non-streaming hợp với các tác vụ cần kết quả hoàn chỉnh ngay từ đầu, ví dụ như generate báo cáo hoặc xử lý backend, trích xuất JSON để API khác sử dụng..., lúc đó không cần hiển thị từng phần.*


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
