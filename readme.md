# Tạo kịch bản review sản phẩm (TikTok Shop AI Video Workflow)

Skill tự động hóa quy trình viết kịch bản review sản phẩm ngắn (3 phân cảnh × 10 giây) kèm prompt tạo hình ảnh/video AI chuẩn khung hình dọc **9:16**, tối ưu chuyển đổi và tuân thủ chính sách nền tảng TikTok.

## Tính năng nổi bật

- **Tự động hóa 1 bước:** Chỉ cần cung cấp **Ảnh sản phẩm** + **File thông tin `.txt`** (có thể kèm ảnh tham chiếu khuôn mặt MC) để nhận ngay kịch bản 3 phân cảnh hoàn chỉnh.
- **Tuân thủ chính sách TikTok:** Tự động tính toán các mốc giá đọc ngược (3 hoặc 5 mốc) lùi dần về gần sát giá khuyến mãi nhưng tuyệt đối không đọc trùng khớp giá thật trên sàn.
- **5 Nhóm Bối Cảnh Đa Dạng:**
  1. Cửa hàng / Showroom trưng bày
  2. Kho xưởng / Bãi tập kết hàng hóa
  3. Nhà máy / Dây chuyền sản xuất
  4. Ngoại cảnh thực tế đời sống
  5. Không gian tại nhà (Phòng bếp, Phòng khách, Phòng ngủ, Phòng tắm)
- **Kho Thời Trang MC Đa Style:** Tự động phối đa dạng trang phục (váy liền, chân váy, baby tee, áo phông, áo polo, cardigan, sơ mi, áo dài...) tạo tương phản màu sắc nổi bật sản phẩm và giữ cổ thoáng.
- **Kỷ luật Prompt AI Video:** Khóa nhận diện khuôn mặt & kiểu tóc MC 1:1, giữ đúng tỷ lệ sản phẩm thực tế, loại bỏ hoàn toàn trần nhà/đèn trần và thùng bìa carton khỏi khung hình.

## Cách sử dụng

1. Chuẩn bị **Ảnh sản phẩm** (và **Ảnh khuôn mặt MC** nếu muốn cố định nhân vật).
2. Chuẩn bị file `thong_tin_san_pham.txt` chứa tên, giá và mô tả sản phẩm.
3. Gọi skill `@review-san-pham` kèm các tệp trên (có thể nhắn kèm yêu cầu riêng như mã `KB`, mốc giá, hoặc bối cảnh mong muốn).
4. Nhận trọn bộ 3 phân cảnh (`Lời thoại`, `Hành động`, `Hình ảnh`) và bảng `Tóm tắt nhanh` để đưa vào công cụ tạo ảnh/video AI.