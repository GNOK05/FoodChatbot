# Slide thuyết trình FoodChatbot

- [Xem PDF 28 trang](foodchatbot-slides.pdf)
- [Mã nguồn LaTeX Beamer](foodchatbot-slides.tex)

## Phân công trình bày

| Trang | Thành viên | Nội dung |
| --- | --- | --- |
| 1–7 | Lê Khả Dũng (23001847) | Bài toán, mục tiêu, RAG và LLM |
| 8–14 | Vũ Thành Công (23001839) | Dữ liệu, tiền xử lý, ChromaDB |
| 15–21 | Bùi Quang Chiến (23001837) | Kiến trúc chatbot, Gemini, web demo |
| 22–28 | Nguyễn Anh Đức (23001865) | Đánh giá, kết quả, giới hạn, kết luận |

## Biên dịch

Cần Tectonic hoặc XeLaTeX có các gói Beamer, TikZ và pgfplots. Chạy từ thư mục gốc dự án:

```bash
tectonic --outdir slides slides/foodchatbot-slides.tex
```

Slide dùng logo HUS và ảnh giao diện trong `LaTeX Template/`. Cần có phông Arial và Menlo trên máy biên dịch; có thể thay tên phông ở đầu tệp `.tex` nếu dùng hệ điều hành khác.

Các số liệu thực nghiệm được tính từ `multi-turn.csv` và `oneshot.csv`. Chúng là dữ liệu kế thừa; tệp không ghi rõ phiên bản model dùng khi thu thập. Model `gemini-3.5-flash-lite` là tên đang cấu hình trong mã và đã được kiểm tra bằng lời gọi API riêng.
