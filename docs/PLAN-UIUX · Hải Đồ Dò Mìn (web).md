# PLAN-UIUX · Hải Đồ Dò Mìn (web)

*Tài liệu thiết kế v0.1 · 09/11/2026 · đi cùng PLAN-CODE · làm theo quy trình của skill frontend-design bạn gửi: chốt chủ đề → kế hoạch token → tự phản biện → mới build*

## 1. Chủ đề, người chơi, nhiệm vụ duy nhất

- **Chủ đề:** dò mìn chơi trên một tấm hải đồ hải tặc dạng quả địa cầu 3D, thắng thì cắm cờ nước đó, vừa chơi vừa học lịch sử.
- **Người chơi:** học sinh, sinh viên và người trẻ Việt Nam (14-30 tuổi), dùng điện thoại là chính, chơi 3-5 phút mỗi lượt.
- **Nhiệm vụ duy nhất của màn đầu:** chạm một nước trên quả cầu và bắt đầu chơi trong dưới 20 giây. Màn đầu là quả cầu chơi được, không phải trang quảng bá.
- **Linh vật:** **Mực**, chú mực con đeo mũ thuyền trưởng. Trong tiếng Việt ‘mực’ vừa là con mực vừa là mực viết, nên một nhân vật gánh luôn ý tưởng hải tặc lẫn nét vẽ mực ở chữ ký thiết kế.

## 2. Kế hoạch thiết kế (token)

### Màu (6 màu có tên)

| Tên | Hex | Dùng cho |
| --- | --- | --- |
| Mực chàm | #1E2A47 | Chữ, nét vẽ, đường bờ biển |
| Biển ngọc cũ | #235E66 | Nền chủ đạo: biển, màn chờ, thanh điều khiển |
| Giấy da | #E8DDB9 | Đất liền, thẻ thông tin, ô đã mở |
| Sáp đỏ | #C7392F | Cờ, con dấu, mìn, nút chính |
| Vàng kho báu | #E3A62B | Điểm, phần thưởng, viền thẻ cờ |
| San hô | #9ADBC9 | Hover, ô an toàn do gợi ý, ánh sáng vùng chọn |

Độ tương phản đã tính nhẩm: mực chàm trên giấy da khoảng 10:1; giấy da trên biển ngọc cũ khoảng 5,4:1 (đạt cho chữ thường). Sáp đỏ trên giấy da khoảng 3,8:1 nên chỉ dùng cho hình, chữ lớn hoặc kèm biểu tượng, không dùng cho chữ nhỏ. Hãy kiểm lại bằng công cụ contrast khi code.

Số trên ô dò mìn dùng bảng riêng (tránh dựa mỗi vào màu): 1 #2456A6, 2 #2E7D32, 3 #B3261E, 4 #4A2C8F, 5 #8A4B08, 6 #00796B, 7 #1E2A47, 8 #5F5F5F. Chữ số luôn hiện rõ, màu chỉ hỗ trợ.

### Chữ (3 vai trò)

| Vai trò | Font | Dùng cho |
| --- | --- | --- |
| Tiêu đề | Fraunces (trục ‘soft’ để mềm, dễ thương) | Tên game, tên nước, số điểm lớn. Dùng tiết chế |
| Giao diện | Be Vietnam Pro 400/600/700 | Nút, thẻ, văn bản, số trên ô |
| Chú thích tay | Patrick Hand | Nhãn trên hải đồ, câu thoại của Mực |

Thang cỡ: 12 / 14 / 16 / 20 / 28 / 40 / 64 px. Cả ba font đều cần **kiểm tra có subset tiếng Việt** trước khi chốt (nếu thiếu, thay bằng Baloo 2 cho tiêu đề và Itim cho chữ tay). Tự host bằng gói fontsource, giấy phép OFL.

### Bố cục

Một cột cho điện thoại, quả cầu chiếm nền toàn màn hình, thông tin nổi lên bằng các thẻ giấy da neo ở đáy (vùng ngón cái). Máy tính: quả cầu ở giữa, thẻ nước ở cột phải.

### Chữ ký (một thứ duy nhất để nhớ): **Mực loang**

Khi cắm cờ, lãnh thổ nước đó được ‘nhuộm mực’: một vệt màu loang từ chân cột cờ ra khắp biên giới bằng màu của lá cờ, như giọt mực thấm trên giấy, trong khoảng 900 ms. Cùng lúc đường hải trình nét đứt vẽ nối nước này với nước trước đó. Mọi thứ khác trong giao diện giữ yên lặng để khoảnh khắc này nổi bật.

## 3. Phản biện kế hoạch và chỗ đã sửa

Bản nháp đầu của mình rơi vào lối mòn mà skill cảnh báo, nên đã sửa:

| Bản nháp đầu | Vấn đề | Sửa thành |
| --- | --- | --- |
| Nền giấy da kem cả trang, chữ serif tương phản cao, nhấn màu đất nung | Đúng cụm ‘kem + serif + terracotta’ mà AI hay ra | Nền chủ đạo là biển ngọc cũ; giấy da chỉ dành cho đất liền và thẻ; nhấn bằng sáp đỏ và vàng; chữ Fraunces dùng ít, thêm chữ tay cho nhãn |
| Hero là con số lớn + gradient | Mẫu chung của mọi trang | Hero là chính quả cầu hải đồ tự xoay chậm, có con thuyền chạy trên đường nét đứt |
| Hiệu ứng rải đều khắp nơi | Làm giao diện ‘nhìn như AI làm’ | Chỉ giữ 3 khoảnh khắc: mở màn, bay camera, Mực loang |
| Đánh số 01/02/03 cho hướng dẫn đầu | Chỉ nên dùng khi thứ tự là thật | Thứ tự ở đây có thật (chạm nước, dò mìn, cắm cờ) nên giữ, nhưng vẽ thành 3 trạm trên đường đi thuyền thay vì số trang trí |

Lưu ý lẫn nghĩa chữ ‘cờ’: trong dò mìn, cờ đánh dấu mìn; trong game này, cờ là chiếm lãnh thổ. Để khỏi nhầm: đánh dấu mìn gọi là **phao** (hình phao đỏ nhỏ), còn **cờ** chỉ dùng cho việc cắm cờ quốc gia. Giữ đúng hai từ này trên mọi màn hình.

## 4. Hành trình người chơi

```
Vào trang -> (nếu có API: cổng Bến tàu) -> Quả cầu
   -> chạm nước -> thẻ nước (ngưỡng điểm, lịch sử ngắn)
   -> [Chơi nước này] -> bàn dò mìn
        -> thắng: cộng điểm | thua: thử lại ngay (không phạt nặng)
        -> cần giúp: [Gợi ý] -> câu hỏi -> đúng thì nhận gợi ý
   -> đủ điểm -> Mực loang + cắm cờ -> thẻ Nhật ký hải trình
   -> (Phase 2) [Xem bản đồ 3D] -> bản đồ 3D của nước đó
```

## 5. Wireframe các màn (điện thoại)

**Màn quả cầu**

```
┌─────────────────────────────┐
│ ☰  Cờ 3/195        ★ 1.240 │
│                             │
│        (quả cầu hải đồ)     │
│     ·· đường hải trình ··   │
│                             │
│ ┌─ Nhật Bản ─────────────┐  │
│ │ Cần 1.480 điểm · có 640│  │
│ │ [ Chơi nước này ]      │  │
│ └────────────────────────┘  │
└─────────────────────────────┘
```

**Màn bàn dò mìn**

```
┌─────────────────────────────┐
│ ←  Nhật Bản   01:12  Phao 8 │
│ ▓▓▓▓░░░░ 640 / 1.480 điểm   │
│  ┌─ lưới 9x9 ──────────┐    │
│  │                     │    │
│  └─────────────────────┘    │
│ [Mở ô] [Phao] [Gợi ý 2/3]   │
└─────────────────────────────┘
```

**Nghi thức cắm cờ:** quả cầu xoay đến nước đó, cờ cắm xuống kèm tiếng ‘cạch’ nhẹ, Mực loang chạy, thẻ vàng trượt lên: ‘Đã cắm cờ Nhật Bản’ + nút \[Xem nhật ký hải trình\] \[Chọn nước tiếp theo\].

## 6. Cổng ‘Bến tàu’: màn chờ máy chủ thức dậy

Chỉ dùng khi bản có API (xem PLAN-CODE mục 11). Nguyên tắc: **trung thực** (không giả thanh phần trăm), **không bắt chờ vô ích** (cho chơi tạm), **có lối thoát**.

| Thời gian | Trạng thái | Giao diện | Chữ |
| --- | --- | --- | --- |
| 0-2,5 giây | checking | La bàn xoay, nền biển ngọc, chưa báo gì | ‘Đang chuẩn bị thuyền…’ |
| 2,5-20 giây | waking | Neo từ từ kéo lên (hoạt cảnh lặp, không có %), Mực ngáp | ‘Máy chủ miễn phí đang thức dậy. Thường mất khoảng nửa phút.’ |
| 20-60 giây | slow | Thêm thẻ mẹo xoay vòng và nút luyện tập | ‘Lâu hơn thường lệ một chút. Trong lúc chờ, thử luyện tay ở bàn nhỏ 5x5.’ |
| trên 90 giây | offline | Mực cầm kính viễn vọng | ‘Chưa kết nối được máy chủ. Bạn vẫn chơi được chế độ ngoại tuyến.’ \[Chơi ngoại tuyến\] \[Thử lại\] |
| xong | ready | Buồm bung ra, mờ dần sang quả cầu trong dưới 600 ms | ‘Sẵn sàng!’ |

Chi tiết: bàn luyện tập 5x5 chạy hoàn toàn offline bằng engine; kết quả luyện tập không tính điểm; người chơi thoát gate bất cứ lúc nào; thông báo đổi trạng thái đọc bằng `aria-live='polite'` một lần mỗi trạng thái (không đọc từng giây); chế độ giảm chuyển động thay la bàn xoay bằng chấm sáng nhấp nháy chậm.

Cách kiểm thử: mở DevTools, tắt API hoặc giả lập mạng chậm, hoặc để Render ngủ 20 phút rồi vào lại, và đo từng ngưỡng thời gian ở bảng trên.

## 7. Bàn dò mìn trên điện thoại

- Hai chế độ rõ ràng bằng nút chuyển **Mở ô / Phao** (mặc định Mở ô); giữ lâu một ô để đặt phao như lối tắt.
- Ô tối thiểu 40 px, vùng chạm 44 px; bàn lớn cho phép kéo và chụm 2 ngón để thu phóng.
- Rung nhẹ (`navigator.vibrate`) khi đặt phao và khi nổ mìn; có công tắc tắt âm và rung.
- Chạm vào số đã đủ phao để mở nhanh ô quanh (chord), có gợi ý hiện ở lần đầu.
- Nổ mìn thì hiện nhanh các mìn còn lại, nút \[Thử lại cùng bàn\] và \[Bàn mới\] to, dễ bấm; không có màn hình ‘bạn thua’ choán cả trang.
- Ô an toàn do gợi ý: viền san hô nhấp nháy nhẹ, không mở sẵn để người chơi vẫn tự bấm.

## 8. Chuyển động (GSAP, ba khoảnh khắc)

1. **Mở màn:** nước biển vẽ từ giữa ra, quả cầu xuất hiện và xoay chậm, thuyền chạy trên đường nét đứt (DrawSVG).
2. **Bay camera:** chạm một nước thì `gsap.to` camera bay đến, 700-900 ms, easing ‘power2.inOut’; thẻ nước trượt lên sau khi camera dừng.
3. **Mực loang:** shader dùng ngưỡng khoảng cách từ chân cột cờ trên lớp mặt nạ quốc gia; một uniform `uProgress` chạy 0 đến 1 trong 900 ms.

Không thêm hiệu ứng nào khác. Mọi chuyển động tắt hoặc rút gọn khi `prefers-reduced-motion`. Nếu muốn một đoạn giới thiệu cuộn trang (ScrollTrigger, tham khảo repo scroll-craft mà bạn gửi), chỉ làm tối đa ba trạm trên trang giới thiệu riêng, không đặt trước màn chơi. Mình chưa mở được repo scroll-craft và gsap-skills (GitHub chặn truy cập tự động), nên khi bắt tay làm hãy đọc README của chúng và cài skill vào `.claude/skills`.

## 9. Gợi ý bằng câu hỏi (và quảng cáo sau này)

- Bấm \[Gợi ý\] mở một bảng trượt từ đáy: 1 câu hỏi về đúng nước đang chơi, 4 lựa chọn, chữ lớn, đọc được bằng một tay.
- Đúng: ‘Đúng rồi! Mực đã chỉ cho bạn một ô an toàn.’ + thẻ ‘Bạn có biết’ ngắn, **có dòng nguồn** nhỏ và link.
- Sai: ‘Chưa đúng. Đáp án là …’ + thẻ giải thích, cho thử câu khác; không trừ điểm.
- Giới hạn 3 gợi ý mỗi bàn để không phá luật chơi.
- Quảng cáo: chừa chỗ cho nút thứ hai ‘Xem quảng cáo để nhận gợi ý’, mặc định ẩn. Bật sau khi bạn quyết định (xem phần giấy phép GSAP trong PLAN-CODE).

## 10. Nhật ký hải trình (nội dung giáo dục)

Mỗi nước đã cắm cờ có một thẻ gồm: lá cờ, tên nước, 3-8 mốc lịch sử xếp theo năm trên đường nét đứt (thứ tự thật nên được phép dùng trục thời gian), mỗi mốc có nguồn bấm được. Giọng văn ngắn, chính xác, không bình luận.

**Biển Đông, Hoàng Sa, Trường Sa:** khi cắm cờ Việt Nam, mở khoá thẻ riêng với bản đồ cổ (ví dụ Đại Nam nhất thống toàn đồ, thuộc public domain trên Wikimedia Commons) và các tài liệu công khai của cơ quan nhà nước Việt Nam, mỗi mục ghi rõ nguồn. Trên quả cầu, hai quần đảo có nhãn tay ‘Quần đảo Hoàng Sa (Việt Nam)’ và ‘Quần đảo Trường Sa (Việt Nam)’.

**Tuỳ chọn minh bạch (mình khuyên nên có):** mục ‘Về bản đồ này’ ở menu, nói rõ nguồn dữ liệu và quan điểm thể hiện. Gợi ý nội dung: ‘Bản đồ dùng dữ liệu Natural Earth (public domain). Hoàng Sa và Trường Sa được thể hiện là của Việt Nam theo quan điểm của nhóm làm game. Một số quốc gia khác cũng có tuyên bố chủ quyền với các khu vực này.’ Câu cuối là thông tin trung thực nhưng bạn quyết định giữ hay bỏ. Nếu sau này ra app store, mục này cũng giúp khi nhà phát hành hỏi về bản đồ.

## 11. Phase 2: xem bản đồ 3D thật

- Chuyển cảnh: quả cầu phóng gần xuống thủ đô nước đã cắm cờ, mờ dần sang bản đồ 3D (kết nối bằng cùng chuyển động camera để không bị đứt mạch).
- Điều khiển: kéo để xoay, hai ngón để nghiêng, nút la bàn về hướng bắc, ô tìm địa danh, nút lớn \[Về hải đồ\].
- Phong cách thực tế (không phải Minecraft): giữ bảng màu của game cho nước, công viên, nền; nhà 3D màu giấy da với bóng đổ nhẹ để hợp với hải đồ.
- Dòng ghi nguồn ‘© OpenStreetMap contributors’ luôn hiện ở góc dưới (bắt buộc).
- Chỉ tải thư viện bản đồ khi người chơi bấm vào, hiện Mực đang ‘mở kính viễn vọng’ trong lúc tải.

## 12. Văn phong và chữ trên giao diện

Quy ước (theo phần ‘writing in design’ của skill): chữ thường kiểu câu, động từ rõ, một hành động giữ một tên từ đầu đến cuối, lỗi thì nói rõ chuyện gì và cách sửa, không xin lỗi dài dòng.

| Tình huống | Chữ |
| --- | --- |
| Nút chính | Ra khơi · Chơi nước này · Chọn nước tiếp theo |
| Hành động ô | Mở ô · Phao · Gợi ý |
| Thông báo thành công | Đã cắm cờ Nhật Bản (cùng một động từ ‘cắm cờ’ ở nút, thẻ và thông báo) |
| Trạng thái trống | Chưa có lá cờ nào. Chọn một nước trên quả cầu để bắt đầu. |
| Lỗi tải câu hỏi | Chưa tải được câu hỏi. Kiểm tra mạng rồi bấm Thử lại. |
| Mất kết nối API | Chưa kết nối được máy chủ. Bạn vẫn chơi được chế độ ngoại tuyến. |
| Thua bàn | Trúng mìn rồi. Thử lại cùng bàn hay đổi bàn mới? |

Lời của Mực: ngắn, một câu, dùng chữ tay, tối đa một lần mỗi màn hình.

## 13. Tiếp cận và hiệu năng

- Mọi thao tác đều có cách dùng bằng bàn phím và trình đọc màn hình: danh sách và ô tìm nước song song với quả cầu; bàn dò mìn là lưới có `role='grid'`, mỗi ô có nhãn như ‘hàng 3, cột 4, đã mở, số 2’; kết quả thắng/thua đọc qua `aria-live`.
- Hiện rõ viền focus bàn phím; không truyền đạt thông tin chỉ bằng màu; cỡ chữ tối thiểu 14 px.
- Giảm chuyển động theo cài đặt hệ thống, không có nhấp nháy mạnh.
- Ngân sách: LCP dưới 2,5 giây trên 4G, INP dưới 200 ms, JS ban đầu dưới 400 KB nén gzip, texture tải sau khi UI đã hiện, 60 fps trên điện thoại tầm trung. Không có WebGL thì dùng bản đồ phẳng 2D.

## 14. Token CSS mẫu

```css
:root {
  --muc-cham: #1E2A47;
  --bien-ngoc: #235E66;
  --giay-da: #E8DDB9;
  --sap-do: #C7392F;
  --vang-kho-bau: #E3A62B;
  --san-ho: #9ADBC9;

  --font-display: 'Fraunces', Georgia, serif;
  --font-body: 'Be Vietnam Pro', system-ui, sans-serif;
  --font-hand: 'Patrick Hand', 'Comic Sans MS', cursive;

  --radius-card: 18px;
  --tap: 44px;
  --ease-sail: cubic-bezier(.45, 0, .2, 1);
}

@media (prefers-reduced-motion: reduce) {
  * { animation-duration: .01ms !important; transition-duration: .01ms !important; }
}
```

## 15. Kiểm thử và việc bạn cần chốt

**Thứ tự làm bản mẫu:** (1) cổng Bến tàu, (2) quả cầu + chọn nước, (3) bàn dò mìn, (4) Mực loang + cắm cờ. Làm xong mỗi bước thì đưa cho 5 người (bạn bè 14-25 tuổi) thử, mỗi người 5 nhiệm vụ: chọn Việt Nam, chơi một bàn, dùng gợi ý, cắm cờ, thử khi mạng chậm. Đo: thời gian đến nước đi đầu tiên (mục tiêu dưới 20 giây), số người bỏ ở cổng chờ, điểm SUS.

**Cần bạn chốt:**

1. Có chấp nhận cách gọi **phao** (đánh dấu mìn) và **cờ** (chiếm lãnh thổ) không.
2. Linh vật Mực (mực con đội mũ thuyền trưởng) có hợp ý không, hay muốn nhân vật khác.
3. Giữ hay bỏ mục ‘Về bản đồ này’ và câu về tuyên bố chủ quyền của các nước khác.
4. Bản đầu có API và cổng Bến tàu không, hay làm sau cho gọn.
5. Font: duyệt bộ Fraunces + Be Vietnam Pro + Patrick Hand sau khi kiểm subset tiếng Việt.
