# Macropad 6 · Bluetooth, ZMK Studio và RGB

Bản 6 switch và 1 encoder EC11 có nút nhấn, dùng Pro Micro nRF52840 tương thích nice!nano v2. Bố cục nhìn từ trên xuống, với encoder nằm bên trái và ngang hàng K1–K3.

```text
 (E)   [K1] [K2] [K3]
       [K4] [K5] [K6]
```

## Đấu dây

Ma trận điện 3×3 dùng 6 GPIO. Hai hàng đầu dành cho switch, hàng thứ ba dành cho nút nhấn E. Cộng cả hai pha encoder và dữ liệu RGB, bản này dùng 9 GPIO. Các chân dùng chung với bản 9 phím được giữ nguyên, gồm cả D7 cho hàng nút encoder.

| Hàng | C1 · D8 / P1.04 | C2 · D9 / P1.06 | C3 · D18/A0 / P1.15 |
|---|---|---|---|
| R1 · D4 / P0.22 | K1 | K2 | K3 |
| R2 · D5 / P0.24 | K4 | K5 | K6 |
| R3 · D7 / P0.11 | Nút E | Trống | Trống |

Mỗi switch và nút nhấn E dùng một diode 1N4148. Đấu **cột → switch → anode diode → cathode (đầu có vạch) → hàng**. Để trống các ô chưa lắp. [Chiều diode trong ZMK](https://zmk.dev/docs/config/kscan)

| Kết nối | Chân Pro Micro | Chân nRF52840 |
|---|---|---|
| Encoder pha A | D2 | P0.17 |
| Encoder pha B | D3 | P0.20 |
| Chân C phần xoay encoder | GND | GND |
| Dữ liệu WS2812B | D1/TX | P0.06 |

Nếu xoay ngược chiều mong muốn, đổi dây A và B. Mặc định encoder có 20 khấc và 80 chuyển mức mỗi vòng. Chỉnh `steps` và `triggers-per-rotation` trong `macropad6.overlay` để khớp encoder thực tế. Đối chiếu chân bo trước khi hàn. [Pinout nice!nano](https://nicekeyboards.com/docs/nice-nano/pinout-schematic/) · [Encoder ZMK](https://zmk.dev/docs/hardware-integration/encoders)

Đấu sáu LED nối tiếp theo thứ tự K1 → K2 → K3 → K4 → K5 → K6. D1 vào DIN của K1, DOUT của mỗi LED nối sang DIN của LED tiếp theo. Nguồn và GND của LED đi song song, có chung GND với bo. Nếu dùng nguồn LED 5 V, dùng bộ chuyển mức logic 3,3 V sang 5 V phù hợp trên đường DIN. Muốn RGB chạy khi rút USB, cấp nguồn LED từ mạch vẫn hoạt động khi chạy pin.

## Phím và ZMK Studio

| Điều khiển | Chức năng |
|---|---|
| K1–K6 | Gõ số 1–6 |
| Xoay E | Tăng/giảm âm lượng |
| Giữ E + K1 hoặc K2 | Chọn hồ sơ Bluetooth 1 hoặc 2 |
| Giữ E + K3 hoặc K4 | Chuyển đầu ra sang Bluetooth hoặc USB |
| Giữ E + K5 | Mở khóa ZMK Studio |
| Giữ E + K6 rồi thả cả hai | Vào lớp RGB |

Ghép đôi thiết bị tên **Macropad 6**. Trên Windows, kết nối Studio qua USB bằng ứng dụng hoặc Chrome/Edge. Để chỉnh qua Bluetooth, dùng ứng dụng Studio. Chọn đầu ra tương ứng trước khi kết nối, rồi dùng E + K5 để mở khóa. Studio hiển thị sáu phím và nút nhấn encoder ở góc trên bên trái. Chức năng xoay chỉnh trong `macropad6.keymap`. [ZMK Studio](https://zmk.dev/docs/features/studio)

## RGB

Có bốn hiệu ứng gồm màu tĩnh, thở, chuyển màu đồng loạt và cầu vồng chạy. Dải LED mặc định chạy cầu vồng và tự tắt khi nhàn rỗi. Trong lớp RGB, xoay E để chỉnh sáng, nhấn E để về lớp gõ phím.

| Phím | Bấm trực tiếp | Khi giữ K6 |
|---|---|---|
| K1 | Hiệu ứng trước | Giảm bão hòa |
| K2 | Bật/tắt RGB | Tăng bão hòa |
| K3 | Hiệu ứng sau | Đặt màu xanh lam |
| K4 | Giảm sắc độ | Giảm tốc độ |
| K5 | Tăng sắc độ | Tăng tốc độ |

[Điều khiển RGB của ZMK](https://zmk.dev/docs/keymaps/behaviors/underglow)

## Build và nạp

1. Giải nén và đưa toàn bộ nội dung vào gốc repo GitHub riêng cho Macropad 6, gồm cả `.github/workflows/build.yml`.
2. Push hoặc chọn **Actions → Build Macropad 6 → Run workflow**. Tải artifact **firmware** khi build xong và giải nén để lấy `macropad6-studio-1e.uf2`.
3. Với bo có bootloader UF2 tương thích nice!nano v2, cắm cáp USB dữ liệu, nhấn reset nhanh hai lần và chép file UF2 vào ổ bootloader.
