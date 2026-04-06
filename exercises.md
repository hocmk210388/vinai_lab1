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
> *
Khi temperature tăng từ 0.0 → 1.5, câu trả lời trở nên ít xác định hơn:
0.0: rất ổn định, gần như giống nhau mỗi lần, nội dung chính xác, ít sáng tạo.
0.5 – 1.0: bắt đầu đa dạng hơn, có thêm cách diễn đạt khác nhau nhưng vẫn hợp lý.
1.5: sáng tạo cao, câu trả lời có thể thú vị hơn nhưng dễ lan man hoặc kém chính xác.*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> * 
Em sẽ chọn temp = 0.5, vì cần câu trả lời ổn định, chính xác và nhất quán, tránh sáng tạo quá mức gây sai thông tin hoặc khó hiểu.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *
Ước tính chi phí:
Tổng token mỗi ngày = 10,000 × 3 × 350 = 10.5 triệu token/ngày.
Giá tham khảo:
    GPT-4o ≈ 0.01 đô / 1k token
    GPT-4o-mini ≈ 0.0006 đô / 1k token

→ Tỷ lệ chi phí: 0.01/0.0006=16,6

=> GPT-4o đắt hơn khoảng ~16.6 lần so với GPT-4o-mini cho workload này.
*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *
Khi nào GPT-4o xứng đáng:
    Các tác vụ cần độ chính xác cao, suy luận phức tạp (ví dụ: phân tích tài chính, code phức tạp, tư vấn chuyên sâu).
→ Sai sót nhỏ cũng gây hậu quả lớn → đáng trả chi phí cao.

Khi nào GPT-4o-mini tốt hơn:
    Các tác vụ đơn giản, lặp lại, quy mô lớn (chatbot CSKH cơ bản, FAQ, phân loại text).
→ Ưu tiên tiết kiệm chi phí hơn là độ “thông minh” tối đa.*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming quan trọng nhất khi cần trải nghiệm phản hồi nhanh theo thời gian thực, ví dụ chatbot trò chuyện, trợ lý AI hoặc khi câu trả lời dài khiến người dùng thấy nội dung xuất hiện dần sẽ cảm giác hệ thống nhanh và “mượt” hơn. Ngược lại, non-streaming phù hợp khi cần kết quả hoàn chỉnh ngay từ đầu để xử lý tiếp (như gọi API backend, phân tích dữ liệu, hoặc khi UI không cần hiển thị từng phần), giúp đơn giản hóa xử lý và đảm bảo tính nhất quán của output.*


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
