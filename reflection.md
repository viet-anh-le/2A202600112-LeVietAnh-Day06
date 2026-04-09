# Individual reflection — Việt Anh

## 1. Role

Full-stack Developer & Data Engineer. Phụ trách xây dựng hệ thống Triage API, Data Flywheel (MongoDB), và định nghĩa Eval metrics & ROI cho SPEC.

## 2. Đóng góp cụ thể

- Xây dựng giao diện cho ứng dụng (màn hình welcome, triage và emergency)
- Xây dựng API triage và feedback với FastAPI.
- Viết prompt để AI phản hồi theo path thích hợp.
- Viết script `confusion_matrix.py` để tính toán Precision/Recall và vẽ confusion matrix từ log data.

## 3. SPEC mạnh/yếu

- Mạnh nhất: Chiến lược Data Flywheel và hệ thống Learning Signal (`is_corrected`). Thay vì chỉ là một chatbot tĩnh, nhóm có cơ chế rõ ràng để thu thập "ca khó" và retrain AI, chứng minh được khả năng phát triển dài hạn.
- Yếu nhất: Phần ROI tính toán lợi ích kinh tế (Optimistic/Realistic) vẫn còn hơi định tính. Các assumption về việc giảm % thời gian chờ hay tăng % NPS cần số liệu baseline thực tế từ hệ thống HIS của VinMec để thuyết phục tuyệt đối.

## 4. Đóng góp khác

- Test prompt với 10 triệu chứng khác nhau, các edge cases khi người dùng hỏi câu hỏi out of scope.

## 5. Điều học được

- Khi người dùng cung cấp thiếu thông tin (ví dụ: mô tả triệu chứng quá sơ sài), AI không nên vội vàng đưa ra kết luận ngay. Một trợ lý AI xuất sắc phải biết đặt câu hỏi ngược lại (follow-up questions) để khai thác thêm insights về người dùng.
- Phải luôn có Disclaimer (tuyên bố miễn trừ trách nhiệm) rõ ràng trên UI, ví dụ: "Tôi là trợ lý AI, thông tin chỉ mang tính tham khảo, vui lòng liên hệ bác sĩ...".

## 6. Nếu làm lại

- Sẽ thiết lập cơ chế Timeout và handle exception (bắt lỗi 504/499) cho API sớm hơn.
- Sẽ kết hợp đánh giá của AI và người dùng để chọn ra các golden case làm data flywheel

## 7. AI giúp gì / AI sai gì

- **Giúp:** Tối ưu hóa System Prompt cực nhanh (thêm các luồng Emergency, Low-confidence, Out-of-scope), hỗ trợ debug thần tốc các lỗi config absolute/relative import trong Python và các lỗi logic của Axios bên React.
- **Sai/mislead:** Ban đầu sử dụng API LLM đồng bộ (sync) trong một endpoint `async def`, suýt làm "đóng băng" toàn bộ server FastAPI. Bài học: Không phải lúc nào AI sinh code cũng chú ý đến bottleneck của I/O.
