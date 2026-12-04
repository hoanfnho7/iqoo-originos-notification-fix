# Hướng dẫn Sửa Lỗi Trễ / Mất Thông Báo trên iQOO & Vivo Nội Địa (OriginOS)

Hướng dẫn này đúc kết từ việc kiểm tra thực tế trên **iQOO Neo 11 (`V2520A` — Android 16 / OriginOS 6 nội địa)**. Mục tiêu là giúp máy **nổ thông báo ngay lập tức** (Zalo, Messenger, Telegram, Discord, Gmail, app ngân hàng...) mà **vẫn giữ pin chờ ngon**, không cần root máy, không cài app chạy ngầm rác.

> **Dành cho người mới:** Bạn **không cần biết kỹ thuật** vẫn làm được **Phần 1, Phần 3 và Phần 4** trực tiếp trên điện thoại (đã giải quyết ~80–90% vấn đề). Nếu muốn hết trễ triệt để 100% lúc tắt màn hình lâu, làm thêm **Phần 2** (chạy đúng 1–2 dòng lệnh từ máy tính hoặc trên điện thoại qua Shizuku/Termux).

---

## Mục lục
1. [Giải thích nhanh các từ tiếng Anh & thuật ngữ (Đọc lướt để khỏi lú)](#1-giải-thích-nhanh-các-từ-tiếng-anh--thuật-ngữ)
2. [Hiểu đơn giản: Vì sao máy nội địa hay bị trễ thông báo?](#2-hiểu-đơn-giản-vì-sao-máy-nội-địa-hay-bị-trễ-thông-báo)
3. [Phần 1: Chỉnh trực tiếp trên điện thoại (Ai cũng làm được — lưu vĩnh viễn)](#3-phần-1-chỉnh-trực-tiếp-trên-điện-thoại-ai-cũng-làm-được)
4. [Phần 2: Tối ưu sâu bằng lệnh ADB (Hết trễ hoàn toàn lúc tắt màn hình)](#4-phần-2-tối-ưu-sâu-bằng-lệnh-adb-hết-trễ-lúc-tắt-màn-hình)
5. [Phần 3: Sửa riêng cho Gmail (Hay bị "im re" dù máy vẫn có mạng)](#5-phần-3-sửa-riêng-cho-gmail-hay-bị-im-re-dù-có-mạng)
6. [Phần 4: Cuộc gọi đến không bung toàn màn hình & Cách dùng đa nhiệm đúng](#6-phần-4-cuộc-gọi-đến-màn-hình-khóa--thói-quen-dùng-đa-nhiệm)
7. [Dành cho người thích kiểm tra sâu: Bộ lệnh soi lỗi máy](#7-dành-cho-người-thích-kiểm-tra-sâu-bộ-lệnh-soi-lỗi-máy)
8. [Những thứ TUYỆT ĐỐI KHÔNG NÊN LÀM & Lưu ý bảo mật ngân hàng](#8-những-thứ-tuyệt-đối-không-nên-làm--lưu-ý-bảo-mật)

---

## 1. Giải thích nhanh các từ tiếng Anh & thuật ngữ

Gặp từ nào lạ trong bài, bạn đối chiếu nhanh ở bảng này:

| Thuật ngữ | Hiểu nôm na là gì? |
| :--- | :--- |
| **GMS / FCM** | Dịch vụ của Google (`Google Play Services`) và hệ thống chuyển phát tin nhắn (`Firebase Cloud Messaging`). Các app quốc tế (Gmail, Discord, Zalo, Messenger...) đều nhờ hệ thống này chuyển tin về máy. |
| **Doze / Deep Doze** *(ngủ sâu)* | Cơ chế tiết kiệm pin của Android: khi bạn tắt màn hình không đụng máy, máy sẽ đi ngủ, tạm ngắt kết nối nền của app và gom thông báo lại một lúc rồi mới thả ra. |
| **Light Doze** *(ngủ nhẹ)* | Chế độ ngủ nhẹ hơn của Android, chỉ gom các tác vụ nền lặt vặt theo chu kỳ ngắn, ít làm trễ tin nhắn quan trọng và vẫn giúp đỡ hao pin. |
| **Whitelist** *(danh sách ưu tiên)* | Danh sách "con cưng" được miễn trừ khỏi chế độ bóp pin/ngủ sâu của máy. |
| **Frozen / Đóng băng (`FrozenQuicker`)** | Tính năng của OriginOS tự động "đông cứng" app khi bạn thoát ra nền. App bị đóng băng sẽ đứng hình hoàn toàn trong RAM, không nhận được tin mới. |
| **Standby Bucket** *(nhóm ưu tiên chạy nền)* | Cách Android phân hạng app từ mức ưu tiên cao nhất (`5` = miễn hạn chế) xuống mức bị bóp nặng nhất (`45` = hạn chế tối đa). Số càng to, app càng dễ bị trễ thông báo. |
| **Autostart** *(Tự khởi chạy)* | Quyền cho phép app tự bật lại tiến trình ngầm sau khi khởi động lại máy hoặc khi lỡ bị dọn RAM. |
| **Associated startup** *(Khởi chạy liên kết)* | Quyền cho phép app này được app khác gọi dậy (ví dụ: Google Play Services nhận được tin nhắn mới sẽ gọi Zalo/Messenger dậy để báo cho bạn). |
| **Force Stop (`stopped=true`)** | Trạng thái "chết hẳn". Một khi app bị ép dừng, hệ điều hành sẽ chặn mọi thông báo gửi tới app đó cho tới khi bạn tự bấm mở app lên lại. |
| **Heads-up / Banner** *(Thông báo nổi)* | Khung thông báo nhỏ trượt từ mép trên màn hình xuống khi bạn đang mở máy dùng việc khác. |
| **Keyguard** *(Màn hình khóa)* | Màn hình lúc máy đang khóa chưa mở mật khẩu/vân tay. |
| **Full-screen intent** *(Thông báo toàn màn hình)* | Quyền cho phép app gọi điện (Zalo, Messenger, SeaTalk...) bung tràn toàn màn hình khi có người gọi tới lúc bạn đang tắt màn hình. |
| **Badge** *(Chấm đỏ / số đếm trên icon)* | Chấm tròn đỏ hoặc con số báo tin chưa đọc hiện ở góc biểu tượng ứng dụng ngoài màn hình chính. |
| **ADB** *(Android Debug Bridge)* | Công cụ dòng lệnh chính chủ của Google giúp máy tính kết nối vào điện thoại (qua cáp hoặc Wi-Fi) để chỉnh các thiết lập sâu mà menu bình thường giấu đi. |
| **Shizuku / Termux** | Các ứng dụng chạy trực tiếp trên điện thoại cho phép thực thi lệnh ADB mà không cần cắm vào máy tính (không cần root). |
| **Reboot** | Khởi động lại điện thoại. |

---

## 2. Hiểu đơn giản: Vì sao máy nội địa hay bị trễ thông báo?

Hãng làm ROM nội địa Trung Quốc luôn ưu tiên **pin trâu**, vì bên Trung Quốc các app nội địa dùng hệ thống đẩy tin riêng của hãng (như Vivo Push), không phụ thuộc nhiều vào Google. Khi bạn mang về Việt Nam dùng app quốc tế, máy sẽ kẹt ở **4 lớp khóa** sau:

1. **Máy tự đi ngủ quá nhanh (15–30 giây là sập vào `Deep Doze`):**
   - Android chuẩn bình thường đợi **30 phút** không đụng máy mới bắt đầu đưa vào ngủ sâu.
   - Trên OriginOS, thông số này bị rút xuống chỉ còn **15–30 giây** (`inactive_to=15s`, `motion_inactive_to=30s`, `idle_after_inactive_to=15s`). Tắt màn hình bỏ túi khoảng 3–5 phút là máy sập vào ngủ sâu, có khi 1–2 tiếng mới mở mạng nền 1 lần — tin nhắn gửi tới bị giữ lại tới lúc bạn cầm máy mở khóa mới nổ hàng loạt.
2. **Hệ thống tự "đóng băng" app & hạ bậc ưu tiên:**
   - App nào bạn để chế độ pin mặc định (*Điều khiển thông minh*) sẽ bị đóng băng khi chạy nền và bị đẩy xuống nhóm hạn chế nặng (`Standby Bucket` mức `30–45`). Lúc đó dù Google đã gửi tin ưu tiên cao về máy, app vẫn nằm bất động không phản hồi kịp và rớt thông báo.
3. **Thói quen vuốt tắt app + thiếu quyền tự bật lại:**
   - Khi bạn vuốt tắt app hoặc bấm dọn rác đa nhiệm, những app chưa bật *Tự khởi chạy* dễ bị hệ thống cho "chết hẳn" (`Force Stop` / `stopped=true`). Đã dính trạng thái này thì máy sẽ ngắt toàn bộ thông báo của app đó cho tới khi bạn mở lại.
4. **Một số app bị tắt sẵn quyền hiển thị thông báo (đặc biệt là Gmail):**
   - Thực tế Gmail vẫn tải thư mới về máy bình thường, nhưng mặc định ROM tắt mất **thông báo nổi**, tắt **hiện trên màn hình khóa**, tắt **rung**, nên người dùng tưởng nó bị trễ hoặc tịt ngóm.

---

## 3. Phần 1: Chỉnh trực tiếp trên điện thoại (Ai cũng làm được)

Hãy làm đủ 4 bước dưới đây cho **những app thực sự cần nổ tin ngay** (Zalo, Messenger, Telegram, Discord, Gmail, app công việc, app ngân hàng/ví tiền).

> **Mẹo giữ pin:** Đừng bật bừa cho game, TikTok, app xem phim hay app mua sắm ít dùng. Bật cho khoảng 10–15 app quan trọng là máy vừa nổ tin chuẩn vừa không tốn pin.

### Bước 1: Cho app chạy nền thoải mái (Quan trọng nhất)
- Vào **Cài đặt → Pin → Kiểm soát pin dưới nền** *(hoặc nhấn giữ biểu tượng app ngoài màn hình → **Thông tin ứng dụng → Pin**)*.
- Chọn từng app cần báo tin → đổi từ *Kiểm soát pin thông minh dưới nền* sang **Cho phép sử dụng pin ngầm**.
- *Tác dụng:* Đưa app vào danh sách ưu tiên, hết bị đóng băng khi chạy nền và được nâng hạng lên mức cao nhất (`bucket=5`).
- Nhớ kiểm tra và bật luôn cho **Dịch vụ Google Play (`Google Play Services`)** nếu có, và bật cho **Google Photos (`Ảnh`)** nếu bạn cần tự động sao lưu ảnh chụp ngầm.

<table>
  <tr>
    <td align="center"><img src="assets/01-pin-trang-chinh.png" width="240" alt="Cài đặt Pin" /><br/><sub>1. Cài đặt → Pin</sub></td>
    <td align="center"><img src="assets/02-kiem-soat-pin-duoi-nen.png" width="240" alt="Kiểm soát pin dưới nền" /><br/><sub>2. Kiểm soát pin dưới nền</sub></td>
    <td align="center"><img src="assets/03-cho-phep-su-dung-pin-ngam.png" width="240" alt="Cho phép sử dụng pin ngầm" /><br/><sub>3. Chọn "Cho phép sử dụng pin ngầm"</sub></td>
  </tr>
</table>

### Bước 2: Bật đủ quyền khởi chạy trong Quản lý quyền
Vào **Cài đặt → Quyền riêng tư → Quản lý quyền** → chuyển sang tab **Quyền** *(hoặc nhấn giữ biểu tượng từng app → **Thông tin ứng dụng → Quyền**)*:
1. **Tự động khởi động (`Autostart`):** Bật cho toàn bộ các app chat / mail / ngân hàng cần báo tin.
2. **Khởi động liên kết (`Associated startup`):** Bật luôn cho các app đó để dịch vụ Google có quyền đánh thức app dậy ngay khi có tin nhắn mới.
3. **Cửa sổ nổi** / **Cửa sổ bật lên dưới nền** / **Hiển thị trên màn hình khóa**: Bật nếu bạn hay dùng bong bóng chat hoặc nhận cuộc gọi đến.

<table>
  <tr>
    <td align="center"><img src="assets/04-quan-ly-quyen-tab-quyen.png" width="260" alt="Quản lý quyền - Tab Quyền" /><br/><sub>Tab "Quyền" trong Quản lý quyền</sub></td>
    <td align="center"><img src="assets/05-tu-dong-khoi-dong.png" width="260" alt="Tự động khởi động" /><br/><sub>Bật "Tự động khởi động" cho app cần giữ sống</sub></td>
  </tr>
</table>

### Bước 3: Tắt bóp pin lúc ngủ & tự dọn rác nền
- Vào **Cài đặt → Pin → Quản lý tiết kiệm pin** → kéo xuống dưới cùng mục **Chiến lược tối ưu hóa hệ thống** → tắt **Tối ưu hóa chế độ chờ khi ngủ** *(Sleep standby optimization)*.
- Nếu máy có mục tự động dọn dẹp app chạy nền ban đêm thì tắt đi.

<p align="center">
  <img src="assets/06-toi-uu-hoa-che-do-cho-khi-ngu.png" width="260" alt="Tắt tối ưu hóa chế độ chờ khi ngủ" /><br/>
  <sub>Tắt "Tối ưu hóa chế độ chờ khi ngủ" dưới cuối trang Quản lý tiết kiệm pin</sub>
</p>

### Bước 4: Khóa đa nhiệm cho các app nhắn tin chính
- Mở sẵn các app cần giữ sống (Zalo, Messenger, Telegram, Discord, SeaTalk...).
- Vuốt lên vào màn hình **Đa nhiệm** (các thẻ app đang mở) → bấm biểu tượng **Ổ khóa** ở góc thẻ app để ghim lại.

---

## 4. Phần 2: Tối ưu sâu bằng lệnh ADB (Hết trễ lúc tắt màn hình)

Sau khi làm xong Phần 1, nếu vẫn muốn giải quyết triệt để chuyện máy tự ngủ sâu sau 15 giây lúc bạn tắt màn hình, bạn cần chạy thêm **1 dòng lệnh** qua **ADB**.

### Cách chuẩn bị kết nối (chỉ mất 2 phút)
- **Cách 1 (Trên máy tính):** Tải bộ `Android Platform Tools` (bản mới `1.0.41+`, tránh dùng các bản `adb.exe` quá cũ như `1.0.32` hay nằm sẵn trong máy tính). Trên điện thoại vào **Cài đặt → Giới thiệu điện thoại** (bấm 7 lần vào *Số bản dựng / Phiên bản phần mềm*) → vào **Tùy chọn nhà phát triển → Gỡ lỗi không dây (Wireless debugging)** bật lên → nối vào máy tính bằng `adb connect <IP:PORT>`.
- **Cách 2 (Ngay trên điện thoại, không cần máy tính):** Dùng **Shizuku** kết hợp với **Termux** (hoặc app shell hỗ trợ Shizuku) để chạy trực tiếp dòng lệnh bỏ chữ `adb shell` ở đầu.

### Lệnh tối ưu pin tốt nhất: Tắt "Ngủ sâu" (`Deep Doze`), giữ lại "Ngủ nhẹ" (`Light Doze`)
Trên Android 16 / OriginOS 6, hệ thống không cho phép sửa lẻ thời gian ngủ qua lệnh thông thường. Thay vì tắt hết mọi thứ gây hao pin, giải pháp tối ưu nhất là **chỉ tắt chế độ ngủ sâu (`deep`)**, còn **chế độ ngủ nhẹ (`light`) và trình đóng băng app rác vẫn giữ nguyên**:

```bash
adb shell dumpsys deviceidle disable deep
```

Kiểm tra lại ngay xem đã ăn chưa (kết quả chuẩn phải là `0` ở dòng đầu và `1` ở dòng sau):
```bash
adb shell "dumpsys deviceidle enabled deep && dumpsys deviceidle enabled light"
```
- **Hao pin thêm bao nhiêu?** Rất ít — chỉ tốn hơn mặc định tầm **1–3% pin chờ qua đêm** vì các app rác vẫn bị ngủ nhẹ và đóng băng bình thường, nhưng app bạn cần thì nổ tin tức thì.
- **Lưu ý cực quan trọng:**
  - Mọi cài đặt ở **Phần 1** được **lưu vĩnh viễn** dù bạn tắt nguồn mở lại.
  - Riêng lệnh `dumpsys deviceidle disable deep` sẽ **tự bật lại mặc định sau mỗi lần khởi động lại máy (reboot)**. Vì vậy mỗi lần lỡ khởi động lại máy, bạn nhớ chạy lại đúng 1 dòng lệnh này (hoặc dùng Shizuku chạy lại cho tiện).

### (Bổ sung) Cấp thẳng quyền chạy nền chắc chắn cho từng app
Nếu muốn chắc ăn hơn nữa (không bị tụt sau reboot), chạy thêm 2 lệnh dưới đây và thay `<ten_goi_app>` bằng tên gói app (ví dụ: `com.zing.zalo`, `com.facebook.orca`, `org.telegram.messenger`, `com.discord`, `com.google.android.gm`, `com.seagroup.seatalk`, `com.google.android.gms`):

```bash
adb shell cmd appops set <ten_goi_app> RUN_IN_BACKGROUND allow
adb shell cmd appops set <ten_goi_app> RUN_ANY_IN_BACKGROUND allow
```

---

## 5. Phần 3: Sửa riêng cho Gmail (Hay bị "im re" dù có mạng)

Nhiều bạn làm đủ hết rồi mà **riêng Gmail vẫn im lìm**, thực chất thư đã về máy nhưng ROM đang ẩn không cho hiện lên. Làm đúng 2 chỗ sau là xong:

1. **Chỉnh ở cài đặt máy:**
   - Nhấn giữ icon **Gmail → Thông tin ứng dụng → Thông báo**:
     - Bật **Thông báo trên màn hình khóa** và **Thông báo nổi** (như hình bên dưới; có thể bật thêm *Hiển thị chi tiết thông báo trên màn hình khóa* nếu muốn đọc luôn nội dung).
     - Kéo xuống bấm vào từng mục **Thư** của **từng tài khoản email** bạn đang đăng nhập → nâng mức độ ưu tiên lên **Cao** và bật **Rung**, **Hiển thị nổi**.

<p align="center">
  <img src="assets/07-thong-bao-gmail.png" width="260" alt="Cài đặt thông báo Gmail" /><br/>
  <sub>Tick đủ "Thông báo trên màn hình khóa" và "Thông báo nổi" cho Gmail</sub>
</p>
2. **Chỉnh bên trong ứng dụng Gmail:**
   - Mở **Gmail → Cài đặt → chọn từng tài khoản email**:
     - Mục **Thông báo:** Chọn **Tất cả** *(đừng để "Chỉ ưu tiên cao" nếu bạn muốn mail nào cũng báo)*.
     - Mục **Thông báo hộp thư đến:** Tích chọn **Thông báo cho từng thư** *(nếu bỏ tick ô này, chỉ cần có 1 mail cũ chưa đọc nằm trên thanh thông báo là mọi mail mới gửi tới sau đó sẽ im bặt không kêu nữa)*.
     - Vào **Quản lý nhãn** để bật thông báo cho các nhãn phụ (như *Cập nhật*, *Mạng xã hội*...) nếu công việc cần.

---

## 6. Phần 4: Cuộc gọi đến màn hình khóa & Thói quen dùng đa nhiệm

### 1. Nhắn tin nổ bình thường nhưng có người gọi đến lại không bung toàn màn hình?
Trên Android 16 / OriginOS 6, mục cài đặt **Thông báo toàn màn hình** (`USE_FULL_SCREEN_INTENT`) thường bị ẩn khỏi menu. Nếu bạn cần Zalo hoặc app công việc bung full màn hình khi có cuộc gọi lúc tắt máy, gõ lệnh này để ép máy mở thẳng trang cài đặt ẩn đó lên màn hình cho bạn kiểm tra và gạt bật:

```bash
# Mở trang quyền gọi toàn màn hình cho Zalo
adb shell am start -a android.settings.MANAGE_APP_USE_FULL_SCREEN_INTENT -d package:com.zing.zalo

# Mở cho SeaTalk (hoặc thay bằng tên gói app khác)
adb shell am start -a android.settings.MANAGE_APP_USE_FULL_SCREEN_INTENT -d package:com.seagroup.seatalk
```
*(Nếu mở lên thấy công tắc đang bật sẵn như hình dưới thì giữ nguyên, không cần chỉnh thêm).*

<p align="center">
  <img src="assets/08-thong-bao-toan-man-hinh.png" width="260" alt="Thông báo toàn màn hình cho Zalo" /><br/>
  <sub>Màn hình cấp quyền "Thông báo toàn màn hình" cho cuộc gọi đến</sub>
</p>

### 2. Đừng vuốt tay xóa app chat trong đa nhiệm!
Đây là bẫy mà 90% người dùng dính:
- **Ổ khóa đa nhiệm CHỈ chống lại nút dọn tất cả (nút X / hình chổi ở bên dưới).**
- Nếu bạn **tự lấy tay vuốt từng thẻ app lên trên**, hệ thống hiểu là bạn cố tình tắt hẳn app đó đi nên nó **vẫn giết bình thường**.
- **Cách dùng đúng:** Khóa các app chat lại → khi muốn dọn máy, **chỉ bấm nút X dọn tất cả ở dưới**, máy sẽ tự chừa các app có ổ khóa lại. Còn bình thường cứ để yên đó, không cần vuốt tắt tay làm gì.

### 3. Về chấm đỏ / số đếm trên icon ngoài màn hình chính
- OriginOS nội địa chỉ cấp quyền hiện chấm đỏ cho app hệ thống, app Trung Quốc và một số app lớn như Facebook, Messenger, Instagram.
- Zalo, Gmail, Telegram... thường không hiện chấm đỏ trên màn hình chính mặc định và **không mở lén được qua ADB thường** (muốn có chỉ có cách root máy hoặc đổi sang Launcher ngoài như Lawnchair/Nova — nhưng đổi Launcher sẽ mất hiệu ứng vuốt mượt của OriginOS, không đáng đánh đổi).

---

## 7. Dành cho người thích kiểm tra sâu: Bộ lệnh soi lỗi máy

Bạn có thể copy mấy lệnh này để tự kiểm tra xem máy mình đã sạch bệnh chưa:

```bash
# 1. Xem Deep Doze đã tắt (0) và Light Doze còn bật (1) chưa
adb shell "dumpsys deviceidle enabled deep && dumpsys deviceidle enabled light"

# 2. Kiểm tra app có nằm trong danh sách miễn trừ (Whitelist) chưa
adb shell "dumpsys deviceidle whitelist | grep -E 'gms|zalo|orca|telegram|discord|gm|seatalk'"

# 3. Kiểm tra hạng chạy nền (chuẩn là 5; nếu ra 30, 40, 45 là app đang bị bóp)
adb shell am get-standby-bucket com.zing.zalo
adb shell am get-standby-bucket com.google.android.gm

# 4. Kiểm tra app có bị ép dừng (stopped=true) hay bị đóng băng (isFrozen=true) không
adb shell "dumpsys package com.zing.zalo | grep 'stopped='"
adb shell "dumpsys activity processes com.zing.zalo | grep -E 'isFrozen=|isFreezeExempt='"

# 5. Soi lịch sử đẩy tin Google (FCM) xem tin có tới máy tức thì và app có trả lời không
adb shell "dumpsys activity service com.google.android.gms/.gcm.GcmService | grep -E 'connected=|Received |Successful broadcast|No response'"

# 6. Kiểm tra app có bị ẩn thông báo nổi (HeadsUp) hay màn hình khóa (Keyguard) không
adb shell "dumpsys notification | grep -A 25 'AppSettings: com.google.android.gm ('"
```

---

## 8. Những thứ TUYỆT ĐỐI KHÔNG NÊN LÀM & Lưu ý bảo mật

1. **KHÔNG tắt hoặc xóa `com.vivo.pem`:**
   - Trên mạng hay có mẹo xúi tắt `com.vivo.pem` để hết trễ thông báo. Trên các bản OriginOS đời mới, `pem` quản lý luôn cả tối ưu pin chờ, hạ tần số quét màn hình LTPO và điều khiển nhiệt/sạc. Xóa bừa dễ dẫn đến tụt pin không phanh hoặc lỗi vặt. Làm đúng Phần 1 + Phần 2 là quá đủ.
2. **Làm xong NHỚ TẮT "Gỡ lỗi không dây" (Wireless Debugging):**
   - Quyền ADB có thể đọc màn hình, đọc thông báo/OTP và tự bấm cảm ứng — rất nguy hiểm nếu bạn quên tắt mà kết nối Wi-Fi công cộng ngoài quán cafe.
   - Ngoài ra, các app **Ngân hàng, Ví điện tử, VNeID** ở Việt Nam sẽ báo lỗi hoặc khóa không cho đăng nhập nếu thấy bạn đang bật Gỡ lỗi ADB (hoặc bật *Tùy chọn nhà phát triển*).
   - **Yên tâm:** Khi tắt *Gỡ lỗi không dây* đi thì **toàn bộ cấu hình bạn vừa chỉnh nãy giờ vẫn được giữ nguyên**, không bị mất đâu.
