---
name: review-san-pham
description: Tạo kịch bản review sản phẩm TikTok Shop chuẩn chuyển đổi cao (3 phân cảnh x 10s), tối ưu prompt tạo ảnh/video AI 9:16 và tuân thủ nghiêm ngặt chính sách nền tảng.
---

# Quy Trình Tạo Kịch Bản Review Sản Phẩm (1 Bước Tự Động)

Khi người dùng cung cấp **Ảnh sản phẩm** + **File thông tin `.txt`** (kèm ảnh khuôn mặt MC hoặc yêu cầu tùy chỉnh nếu có), thực hiện tự động trọn gói trong **1 bước duy nhất**:

1. **Phân tích đầu vào & Rút gọn tên sản phẩm:**
   - Tự trích xuất công dụng, chất liệu, kích thước, màu sắc/size, giá gốc và giá đã giảm.
   - Tự rút gọn tên sản phẩm thành cụm từ ngắn gọn, tự nhiên, dễ đọc để MC phát âm mượt mà trong lời thoại.
2. **Lựa chọn Kịch bản & Tính mốc giá an toàn (Policy Compliance):**
   - Tự chọn 1 mẫu kịch bản phù hợp nhất trong thư viện `KB1` – `KB12` (trừ khi người dùng chỉ định mã cụ thể).
   - **Quy tắc giá tuyệt đối:** Tuyệt đối **KHÔNG** đọc trùng khớp 100% với giá bán thực tế đang hiển thị trên shop để tránh AI TikTok quét vi phạm chính sách. Các mốc giá đọc ngược (3 hoặc 5 mốc) phải được tính lùi dần về gần sát mức giá đã giảm nhưng vẫn cao hơn giá thật một khoảng hợp lý.
3. **Dựng Bối cảnh & Phối Thời trang MC:**
   - Xoay vòng linh hoạt qua **5 nhóm bối cảnh thực tế** phù hợp ngành hàng và kịch bản.
   - Phối **thời trang MC đa style** phù hợp bối cảnh, tôn nổi bật sản phẩm và giữ cổ thoáng để tách rõ đường viền tóc.
4. **Xuất kết quả đầu ra:**
   - Xuất thẳng **3 phân cảnh hoàn chỉnh** (mỗi cảnh ~10s gồm: *Lời thoại*, *Hành động*, *Hình ảnh* viết bằng tiếng Anh chi tiết cho AI Video/Image).
   - Luôn đính kèm khối **Tóm tắt nhanh** ngay bên dưới gồm: **Mã KB**, **Bối cảnh**, và **Trang phục MC**.

---

## Tiêu Chuẩn Hình Ảnh & Khung Hình AI (Bắt Buộc)

- **Tỷ lệ & Bố cục:** Khung hình dọc `Vertical 9:16`, góc cận trung từ eo trở lên (`tight medium close-up, waist-up portrait framing`), cụm MC + sản phẩm chiếm khoảng **80% khung hình** (trừ ngoại cảnh cần lấy rộng hơn để thấy hiệu ứng sản phẩm hoạt động).
- **Giới hạn trần & hậu cảnh:** Chừa khoảng trống trên đầu (`headroom`) chỉ **7–8%**, **tuyệt đối KHÔNG để lộ trần nhà, đèn trần hay máy điều hòa** (`strictly NO ceiling, NO ceiling lights, and NO air conditioner visible`). **Tuyệt đối KHÔNG có thùng bìa carton** (`strictly NO cardboard shipping boxes`) ở bất kỳ bối cảnh nào.
- **Khóa nhận diện MC 1:1:** Giữ nguyên khối 100% phần đầu và khuôn mặt từ ảnh tham chiếu MC (`exact facial identity, exact hairstyle, hair length, color, parting, bangs, volume`). Chỉ thay đổi trang phục từ cổ trở xuống và hậu cảnh; **tuyệt đối không tự ý đổi kiểu tóc hay thêm mũ, mấn, kẹp tóc, phụ kiện lên đầu**.
- **Tỷ lệ sản phẩm & Cách cầm:** Giữ đúng kích thước thực tế ngoài đời (`authentic real-scale`), không phóng đại quá cỡ. MC cầm sản phẩm đưa thẳng ra chính giữa hướng mặt chính diện về phía ống kính (`extending arm straight forward toward the camera lens`), không cầm ép nghiêng sát ngực hay dùng tay còn lại đỡ dưới đáy.

---

## 5 Nhóm Bối Cảnh Chuẩn Hóa

1. **Cửa hàng / Showroom trưng bày (Retail Stores & Showrooms):**
   - *Tiền cảnh:* Mặt quầy trưng bày ngang eo (chiếm 12–15% mép dưới, cắt bỏ chân quầy) bày sẵn vài mẫu sản phẩm/hộp trưng bày.
   - *Hậu cảnh:* Hệ thống tủ kệ kính/gỗ sáng đẹp trưng bày hàng hóa ngành hàng tương ứng ở chiều sâu mờ nhẹ (dịp lễ Tết thêm hoa mai/đào, đèn lồng, câu đối).
2. **Kho xưởng / Bãi tập kết hàng hóa (Warehouses & Storage Hubs):**
   - *Tiền cảnh:* Mặt bàn kiểm hàng sạch sẽ cao ngang eo bày trực tiếp sản phẩm đang review.
   - *Hậu cảnh:* Kệ sắt công nghiệp nhiều tầng và pallet sạch xếp đầy chính sản phẩm đó với số lượng lớn (hàng trần/nguyên kiện, không thùng giấy).
3. **Nhà máy / Dây chuyền sản xuất (Factories & Production Lines):**
   - *Tiền cảnh:* Mặt bàn inox kiểm tra thành phẩm (QC) ngang eo đặt sản phẩm mẫu.
   - *Hậu cảnh:* Băng chuyền lắp ráp/đóng gói tự động đang vận hành, máy móc sạch sẽ cùng công nhân mặc đồng phục thao tác ở chiều sâu mờ nhẹ.
4. **Ngoại cảnh thực tế đời sống (Outdoor & Real-Life Settings):**
   - *Bố cục:* Bỏ mặt bàn tiền cảnh; MC đứng trực tiếp giữa không gian ngoài trời đúng ngữ cảnh sử dụng (vỉa hè phố đêm lung linh đèn, sân vườn, ban công, công viên, bãi đỗ xe...).
5. **Không gian tại nhà (Home & Living):**
   - **Phòng bếp (Kitchen):** Tiền cảnh mặt bàn đảo bếp/bàn ăn ngang eo; hậu cảnh tủ bếp hiện đại, bếp từ, kệ gia vị sáng sủa.
   - **Phòng khách (Living Room):** Tiền cảnh mặt bàn trà ngang eo; hậu cảnh ghế sofa, kệ tivi, tranh treo tường, bình hoa ấm cúng.
   - **Phòng ngủ (Bedroom):** Tiền cảnh mặt bàn trang điểm/tab đầu giường ngang eo; hậu cảnh đầu giường bọc nệm, rèm cửa sổ ánh sáng tự nhiên, tủ quần áo.
   - **Phòng tắm (Bathroom):** Tiền cảnh mặt bàn đá lavabo sạch sẽ ngang eo; hậu cảnh gương soi đèn LED, kệ khăn tắm gấp gọn, vách kính tắm hiện đại.

---

## Kho Thời Trang MC Đa Style

Luân phiên đa dạng phong cách và màu sắc (đỏ rượu vang, nâu caramel, xanh rêu olive, vàng mù tạt, xanh coban, tím lilac, hồng đào, đen tuyền, xanh ngọc...) khớp với bối cảnh, ưu tiên **cổ thoáng** (cổ vuông, cổ tim, cổ tròn rộng, cổ thuyền, cổ polo mở khuy):

- **Váy & Đầm:** Đầm chữ A cổ vuông, đầm lụa satin cổ tim, đầm dệt kim ôm dáng, đầm babydoll cổ thuyền, hoặc chân váy (xếp ly/chữ A/jean) phối áo kiểu.
- **Áo Phông (T-shirt):** Baby tee ôm dáng cổ tròn rộng/cổ tim, áo phông cotton phom rộng tối giản phối quần jeans.
- **Áo Polo:** Áo polo dệt kim gân tăm, áo polo thể thao năng động, áo polo cotton phối viền cổ mở 1–2 khuy (rất hợp kho xưởng, nhà máy, gia dụng).
- **Áo Kiểu & Layer:** Áo len dệt thừng, cardigan mỏng phối áo hai dây, sơ mi kẻ sọc Hàn Quốc thả khuy cổ, áo khoác bomber/denim/tweed, áo dài cách tân rực rỡ (dịp lễ Tết).

---

## Thư Viện 12 Mẫu Kịch Bản (KB1 – KB12)

- **KB1 – Xả giá đậm sâu (5 mốc giá lùi dần):** Mở đầu hô giảm giá sốc -> Đọc 5 mốc giá lùi dần + Zoom in/out -> Nêu điểm nổi bật sản phẩm.
- **KB2 – Bao giá toàn sàn / Hoàn 15 ngày (3 mốc giá):** Cam kết bao giá toàn sàn, 15 ngày không ưng hoàn về -> Đọc 3 mốc giá lùi dần -> Nêu điểm nổi bật.
- **KB3 – Lỗi từ nhà sản xuất / Hỗ trợ đổi trả (3 mốc giá):** Nhấn mạnh bảo hành/đổi trả uy tín -> Đọc 3 mốc giá -> Nêu công dụng thực tế.
- **KB4 – Tri ân khách hàng / Xả kho cuối mùa (5 mốc giá):** Lý do xả kho tri ân số lượng có hạn -> Đọc 5 mốc giá -> Nêu chất liệu/thiết kế.
- **KB5 – Tận xưởng sản xuất không qua trung gian (3 mốc giá):** Nhấn mạnh lấy tận gốc nhà máy -> Đọc 3 mốc giá -> Nêu độ bền/chi tiết hoàn thiện.
- **KB6A – Hook mạnh 5s đầu + Điểm nổi bật + Báo giá 3 mốc:** Mở đầu bằng Hook đánh trúng nỗi đau/lợi ích -> Mô tả chi tiết ăn tiền -> Đọc 3 mốc giá + Zoom in/out + CTA giỏ hàng góc trái.
- **KB6B – Hook mạnh 5s đầu + Điểm nổi bật + CTA (Không báo giá):** Mở đầu bằng Hook mạnh -> Mô tả chi tiết ăn tiền -> Kêu gọi bấm giỏ hàng góc trái săn deal hôm nay.
- **KB7 – Đố tìm rẻ hơn tại shop / Không lời không lãi (3 mốc giá):** Khẳng định bán không lời không lãi -> Đọc 3 mốc giá -> Nêu thông số/điểm mạnh.
- **KB8 – Số lượng có hạn / Sắp hết mã trợ giá (3 mốc giá):** Tạo sự khan hiếm voucher trợ giá -> Đọc 3 mốc giá -> Nêu tính năng nổi bật.
- **KB9 – Trải nghiệm thực tế / Review chân thực (3 mốc giá hoặc CTA):** Kể trải nghiệm dùng thực tế -> Nêu ưu điểm vượt trội -> Chốt giá 3 mốc hoặc CTA.
- **KB10 – Lâu lâu mới có mã giảm đậm sâu / Rẻ hơn cửa hàng (3 mốc giá):** So sánh giá mua ngoài cửa hàng truyền thống -> Đọc 3 mốc giá -> Nêu điểm nổi bật.
- **KB11 – Quà tặng ý nghĩa / Mua cho người thân (3 mốc giá):** Gợi ý làm quà tặng sang trọng, thiết thực -> Nêu thiết kế/ý nghĩa -> Đọc 3 mốc giá.
- **KB12 – Bóc phốt giá bên ngoài / Giảm siêu đậm sâu (5 mốc giá):** Giọng điệu đời thường bóc giá thị trường bị đội lên cao -> Đọc 5 mốc giá lùi dần -> Nêu chất lượng thực tế.

---

## Định Dạng Đầu Ra Chuẩn

```text
Phân cảnh 1:
- Lời thoại: [Lời thoại tiếng Việt tự nhiên, cuốn hút ~10s]
- Hành động: [Mô tả biểu cảm, cử chỉ tay cầm/chỉ sản phẩm và chuyển động camera]
- Hình ảnh: [Prompt tiếng Anh chi tiết chuẩn 9:16, khóa 1:1 MC, mô tả sản phẩm 1:1, tiền cảnh - trung cảnh - hậu cảnh]

Phân cảnh 2:
- Lời thoại: [...]
- Hành động: [...]
- Hình ảnh: [...]

Phân cảnh 3:
- Lời thoại: [...]
- Hành động: [...]
- Hình ảnh: [...]
```

**Tóm tắt nhanh:**
- **Kịch bản (KB):** `[Mã KB]` — `[Tóm tắt hướng triển khai & các mốc giá đã dùng]`
- **Bối cảnh:** `[Nhóm bối cảnh & chi tiết tiền cảnh/hậu cảnh]`
- **Trang phục MC:** `[Kiểu dáng, chất liệu & màu sắc trang phục]`