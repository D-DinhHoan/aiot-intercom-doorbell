# Chuông cửa đàm thoại 2 chiều AIoT

[English](README.md) · **Tiếng Việt**

Chuông cửa chạy pin, có đàm thoại 2 chiều, làm riêng cho một ngôi nhà ở quê. Hệ thống gồm:
- 1 khối cổng chống mưa gắn trên cột;
- 2 khối trong nhà;
- 1 gateway ghi âm mọi cuộc gọi, chuyển thành chữ và gửi lên Telegram.

Đây là dự án cá nhân, làm trong khoảng tháng 11–12/2026.

**Ai làm phần nào:** tôi đặt yêu cầu, chọn phương án, mua linh kiện, hàn và lắp ráp, đo đạc, thử ngoài thực địa và lắp đặt. Firmware, script KiCad, sơ đồ và tài liệu phần lớn do trợ lý AI (Claude) viết, dựa trên yêu cầu, log và kết quả thử của tôi.

![Kiến trúc hệ thống](docs/images/system-architecture.png)

## Hệ thống làm được gì

- Khách bấm chuông ở cổng thì cả 2 khối trong nhà cùng reo.
- Nói chuyện 2 chiều kiểu bộ đàm: giữ nút để nói, nhả nút để nghe. Khối cổng quyết định ai được nói.
- **Chế độ không làm phiền (DND):** khối cổng phát câu trả lời thu sẵn và cho khách để lại lời nhắn.
- **Telegram:**
  - Có chuông là gateway báo ngay.
  - Hết cuộc gọi, gateway gửi file ghi âm kèm bản chữ do Wit.ai nhận dạng tiếng Việt.
- **Cảnh báo qua Telegram:** pin yếu, hộp quá nóng, hoặc mất liên lạc với khối cổng quá 13 giờ.

## Phần cứng

| Khối | Board | Ghi chú |
|---|---|---|
| Khối cổng | Module ESP32-WROOM-32UE + anten dây IPEX, hàn tay trên mạch đục lỗ | 2 pin 18650 ghép song song, mic I2S INMP441, ampli I2S MAX98357A, loa 52 mm, 2 nút inox, đèn LED, cảm biến nhiệt NTC ở pin. Ngủ sâu giữa các lần bấm chuông |
| Khối Phòng khách | ESP32 DevKitC | Mic, loa, nút nói, công tắc DND, núm âm lượng. Kiêm **trạm chuyển tiếp** cho Nhà bếp |
| Khối Nhà bếp | ESP32 DevKitC | Giống Phòng khách, cách cổng khoảng 18 m |
| Gateway | ESP32-S3 N16R8 (PSRAM 8 MB) | Nối ESP-NOW với Wi-Fi nhà, ghi âm cuộc gọi vào PSRAM, phát firmware mới cho các board |

**Vỏ hộp:**
- Hộp polycarbonate 265×185×95 mm gắn trên cột cổng.
- Tấm che bằng mica đúc 2,8 mm cắt laser, giữ bằng 6 ke L inox. Kích thước tấm che tính theo góc mưa tạt 30°/45°/60° để lưới loa luôn khô.

**Sơ đồ nguyên lý:** vẽ bằng KiCad, sinh từ script Python.
- Xem [khối cổng](docs/schematics/door-unit.pdf) và [khối trong nhà](docs/schematics/indoor-unit.pdf).
- Sơ đồ khối cổng là bản 1. Sau đó module được thay từ WROOM-32E sang WROOM-32UE (cùng chân) gắn anten rời.

| Bố trí hộp (hình chiếu cạnh và mặt trước, nét đỏ là mưa tạt) | Mô hình lắp ráp 3D (tách rời, three.js) |
|---|---|
| ![Bố trí hộp](docs/images/enclosure-layout.png) | ![Mô hình 3D](docs/images/door-unit-3d.png) |

## Ảnh thật sau khi lắp

| Khối cổng | Khối Phòng khách | Khối Nhà bếp |
|---|---|---|
| ![Khối cổng](docs/photos/gate-unit.jpg) | ![Khối Phòng khách](docs/photos/living-room-unit.jpg) | ![Khối Nhà bếp](docs/photos/kitchen-unit.jpg) |

## Firmware và cloud

- **Arduino-ESP32 core 3.3, C++.**
- **Sóng:** ESP-NOW v2 có mã hóa, chạy trên một kênh Wi-Fi cố định, trùng kênh với router.
- **Âm thanh:** thu 16 kHz, truyền μ-law 8 bit, mỗi gói 30 ms (khoảng 33 gói/giây mỗi luồng).
- **Chuyển tiếp cho Nhà bếp:**
  - Đường thẳng từ cổng tới bếp không dùng được, nên khối Phòng khách chuyển tiếp gói theo cả 2 chiều.
  - Header gói tin có thêm trường đích và cờ "đã định tuyến".
  - Luật định tuyến viết thành hàm thuần, có test chạy trên máy tính.
- **Ghi âm cuộc gọi:** gateway giữ bản sao mọi luồng âm thanh, tối đa 3 phút trong PSRAM. Hết cuộc gọi, nó chuyển từng lượt nói thành chữ rồi gửi file WAV lên Telegram.
- **Nạp firmware từ xa (OTA):**
  - Gateway tải manifest và file firmware từ một repo GitHub riêng tư, kiểm SHA-256.
  - Gateway tự cập nhật trước, rồi gửi firmware mới cho các board khác qua ESP-NOW.
  - Board nào chạy bản mới mà không báo khỏe thì tự quay về bản cũ.
- **Xem log từ xa:** board nào có Wi-Fi đều có trang log cần mật khẩu, lấy từ bộ đệm vòng trong RAM. Nhờ vậy ngồi một chỗ trên laptop vẫn theo dõi được các board đặt ở nhiều phòng khác nhau.

## Đã thử nghiệm những gì

**Trên bàn, trước khi lắp:**

| Bài test | Kiểm tra gì | Kết quả |
|---|---|---|
| H1 | Gateway gửi tin Telegram | 3/3 |
| H4 | Mic và ampli chạy cùng lúc trên 2 cổng I2S | 20/20 |
| H5 | Hộp kín phơi nắng trực tiếp 7 ngày | Cao nhất 49,0 °C (ngưỡng 55 °C) |
| H6 | Tự kiểm mạch khối cổng: nguồn, quét Wi-Fi khi loa đang kêu to, không bị reset | 7/7 |
| H7 | Dòng ngủ sâu của khối cổng | 92 µA, mục tiêu ≤100 µA (đo với module cũ) |
| H8 | 2 khối trong nhà: âm thanh, nút, DND | Đạt cả |
| Host | Gói tin, μ-law, định tuyến chuyển tiếp (g++) | 38 test đạt |

**Ngoài thực địa, ở nhà:**

| Phép đo | Trước | Sau |
|---|---|---|
| Đường cổng ↔ Nhà bếp (RSSI, tỉ lệ tới nơi) | −94 đến −97 dBm, tới 0% | Chuyển tiếp qua Phòng khách: tới 100% |
| RSSI cổng → Phòng khách | −80 đến −91 dBm (anten mạch in, bố trí cũ) | −56 đến −72 dBm (WROOM-32UE + anten dây) |
| Âm thanh cuộc gọi về gateway | — | Mất 0% gói qua nhiều cuộc gọi trọn vẹn (dài nhất khoảng 3,5 phút, 21 lượt nói) |

## Hiện trạng

- **Dùng hằng ngày từ tháng 12/2026.**
- **Còn làm tiếp:**
  - Mic khối Nhà bếp nghe bị ù. Bản ghi âm cho thấy âm trên 500 Hz yếu hơn mic cổng khoảng 12–15 dB, nên tôi nghi đường âm thanh tới mic chứ không phải mạch.
  - Lưu lịch sử cuộc gọi lên Google Sheets đang dự định làm.
  - Cần đo lại dòng ngủ với module mới.

## Bài học rút ra

1. **Tầm sóng trên giấy khác tầm sóng xuyên tường.** Đường tới bếp hỏng ở thực địa. Cách sửa là đổi kiến trúc chứ không phải chỉnh một thông số: chuyển tiếp qua Phòng khách, cộng anten rời được thêm khoảng 20 dB.
2. **ESP-NOW và Wi-Fi phải chung một kênh.** Ngày đầu "khối trong nhà không reo" được sửa bằng cách cố định kênh router.
3. **Khoanh vùng trước khi kết luận.**
   - Lúc đầu mạch nạp USB-UART bị nghi oan khi không nạp được code.
   - Đo từng phần riêng thì ra lỗi thật: chân RX0 của module chập 3V3 (khoảng 4,5 Ω), nhiều khả năng do từng khò lại.
4. **Thiết kế cho thứ tự cấp điện.**
   - Sau một lần cúp điện, các board khởi động trước router nên không bật lại được trang web.
   - Bản sửa đã cài lên board: phần mạng tự thử nối lại mỗi khi board rảnh.
5. **Âm học quan trọng ngang code.**
   - Bản ghi âm của gateway biến lỗi mic Nhà bếp thành số đo được: so phổ thay vì chỉ nói "nghe vang".
   - Cách bố trí hộp quyết định loa cổng có sống được qua mùa mưa hay không.
6. **Tách logic để test ngoài thiết bị.** Viết luật chuyển tiếp thành hàm thuần nên giả lập được 4 khối trên máy tính trước khi nạp lại board.
7. **Dựng mô hình cơ khí trước khi khoan.** Mô hình 3D cho thấy loại ke định dùng không lọt khe 29,5 mm cạnh hộp.
8. **Ghi chép đầy đủ.** Nhật ký tiến độ có ngày tháng và bản đặc tả giúp debug liền mạch qua nhiều tuần, qua nhiều chuyến đi lại giữa thành phố và quê.

## Repo này có gì

```
docs/images/       sơ đồ kiến trúc, bố trí hộp, ảnh mô hình 3D
docs/schematics/   sơ đồ nguyên lý KiCad (PDF)
docs/photos/       ảnh thật các khối sau khi lắp
```

Mã nguồn và file build để riêng tư. Repo này chỉ giới thiệu tổng quan dự án.
