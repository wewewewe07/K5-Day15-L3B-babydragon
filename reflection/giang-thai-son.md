# Reflection — Giang Thái Sơn

**Nhóm:** babydragon · **Lớp:** L3B · **Track:** A3 — Kiểm duyệt kịch bản bài giảng do AI sinh

## 1. Vai trò và phần mình làm

- Mình phụ trách phần đối chiếu nguồn và dữ liệu bài giảng theo [phân công trong spec](../spec.md#10-phân-công--changelog).
- Các phần mình phụ trách gồm tra đoạn liên quan, đọc đoạn theo mã và kiểm tra mã được dẫn trong [`codebase/tools.py`](../codebase/tools.py). [Data card](../data/DATA_CARD.md) mô tả phạm vi của kho trích đoạn để người duyệt biết bot có thể kiểm đến đâu.
- Khi chuẩn bị CP4, mình rà hồ sơ và slide, đồng thời ghi lượt thử nội bộ trong [`validation/log.md`](../validation/log.md) (commit `7e1252d`). Lượt thử cho thấy CLI xử lý mỗi dòng thành một lượt riêng khi dán đoạn nhiều câu.

## 2. AI đã hỗ trợ mình thế nào

- Mình dùng Codex để rà số trong báo cáo và slide theo bộ câu thử, kết quả đánh giá và bảng mô phỏng chi phí đã lưu.
- Codex hỗ trợ chạy lại tình huống dán hai câu xuống dòng và soạn ghi chú. Mình sửa hướng dẫn trong README để người dùng CLI ở bản đó biết cách gửi cả đoạn trong một lượt.
- Mình cũng dùng Codex để soạn reflection này từ các file và commit có trong repo.

## 3. Một câu thử trượt và bài học

- Ở câu **S12** trong [báo cáo đánh giá, mục 2](../eval/report.md#2-lỗi-lượt-1--gom-thành-nhóm-có-tên), bot v1 trả `KHOP_NGUON` vì đối chiếu được câu đầu nhưng bỏ sót số liệu 87% ở câu sau, vốn không có căn cứ trong kho nguồn.
- Nhóm xử lý bằng cách tách đoạn thành từng câu, tra nguồn cho từng câu và lấy nhãn nghiêm trọng nhất làm kết luận chung.
- Bài học của mình là một mã nguồn đúng chỉ chứng minh được câu mà nó hỗ trợ. Khi thử công cụ duyệt kịch bản, mình cần dùng cả đoạn có câu đúng lẫn câu thiếu căn cứ để kiểm tra bot có rà đủ từng câu hay không.
