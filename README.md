# DoomBot Special Releases

Bản phát hành bộ cài đặt **DoomBot Special** (đầy đủ tính năng + đọc bộ nhớ game).
Tải file cài đặt mới nhất tại mục **Releases**.

## Lịch sử cập nhật (Patch Notes)

### v1.0.11 (2026-12-30)
- **Đổi tài khoản — Bắt buộc đối chiếu lại `ID Chỉ huy` & tự thoát kẹt acc lạ Lv1**:
  - Sau khi vào game, bot tự mở lại Hồ sơ chỉ huy đối chiếu `ID Chỉ huy` thực tế; nếu sai ID thì tuyệt đối không chạy tác vụ trên acc sai, xoá phiên email cũ để ép đăng nhập lại từ đầu bằng *"Sử dụng IGG Account khác"*.
  - Tự nhận biết và thoát khỏi màn chính acc mới Lv1 ngay cả khi acc đó chưa mở khóa nút `K.Vực` (bấm thẳng Avatar → Hồ sơ → Đổi tài khoản).
  - Sửa `WaitForGame` chờ thấy reload thật trên máy yếu; siết ngưỡng `0.90` cho `ĐỔI TÀI KHOẢN` / `IGG Account` và đọc lại đúng dòng `gameId` trước mỗi lần bấm trong `PickId`.

### v1.0.10 (2026-12-30)
- **Nhận diện nút đa tiêu chí (lõi icon HOẶC dải chữ — `BotContext.FindButton`)**: Khớp tiêu chí nào trước thì dừng ngay và bấm đúng tâm nút.
- **Nút `Liên minh` — Sửa lỗi không nhận nút trên acc farm 4 nút**: Mở rộng vùng quét phủ trọn thanh dưới bên phải (`x = 680..1210`, hỗ trợ 3–6 nút), thêm lõi icon 2 bàn tay (`al_icon.png`, tránh chấm đỏ thông báo & không lệ thuộc ngôn ngữ) phối hợp cùng chữ `al_btn.png`, áp dụng đồng bộ cho cả 5 module (`AllianceGifts`, `Shipper`, `AllianceInfoModule`, `AllianceStatsModule`, `OtherGuildModule`).
- **Chuyển cảnh `K.Vực` / `Khu trú ẩn` (`ViewSwitch`)**: Bổ sung nhận diện bằng lõi icon ngôi nhà (`nav_shelter_icon.png`) phối hợp cùng dải chữ.

### v1.0.9 (2026-12-29)
- **Tối ưu hiệu năng mạnh cho máy yếu (Gói 1)**:
  - **OpenCV nhanh hơn 6–25× ở các điểm nóng**: Khoanh vùng quét `ROI` cho `farm_search`, `farm_find`, `farm_cancel`, `farm_deploy_title`; chuyển `FindAll` sang lọc SIMD C++ (`Cv2.Compare` + `FindNonZero`); thêm cache ảnh scale cho `FindMultiScale` và dừng sớm (`early-exit`) cho `FindBest`.
  - **Tái sử dụng bộ đệm GDI (`ScreenCaptureService`)**: Không còn cấp phát/huỷ `~3.7 MB` DIB mỗi lần chụp.
  - **Không giành CPU với game & giảm nhịp lúc rảnh**: Giới hạn số luồng OpenCV + chạy luồng bot ở mức `BelowNormal`; tự hạ xuống `0.5 FPS` khi đang chờ rảnh (giảm ~75% CPU lúc đợi lượt sau) và bật lại tốc độ đầy đủ ngay khi có thao tác.
  - **Giảm I/O ổ cứng & mượt giao diện WPF**: Ghi log ở luồng nền không chặn UI, tắt ghi `metrics_*.csv` mặc định, tự dọn file log/ảnh cũ quá 7 ngày, giảm `Process.Refresh()` còn 2s/lần và throttle cập nhật số liệu UI (`1s`/lần, bỏ qua khi thu nhỏ).
- **Thu thập (Auto-Farm) — Sửa lỗi bỏ sót nút `THU THẬP` khi bảng mỏ mở lệch bên trái**: Quét cả 2 vùng thông tin mỏ bên phải và bên trái màn hình thay vì chỉ quét nửa phải.

### v1.0.8 (2026-12-29)
- **Cập nhật địa chỉ bộ nhớ (offset) cho phiên bản game 1.64.5** (đã xác minh đọc sống trên `Doomsday_1.64.5`).
- **Tự phục hồi 4 lớp & chạy liên tục không dừng trên máy yếu**:
  - Tự bấm lại tại chỗ (`ClickAndWait`) nếu sau khi bấm màn hình chưa chuyển; chống khung hình đen/lỗi chụp `PrintWindow` 1 nhịp.
  - Tự nhận diện màn hình kẹt (web IGG, khung Chat mở đè, AFK, dấu `X` vàng, nút quay lại, màn tải game) để tua ngược về điểm an toàn và chạy lại đúng bước/đạo/tác vụ vừa gián đoạn.
  - **Không tự tắt bot** khi 1 acc gặp lỗi: lỗi tạm thời tự tua lại tối đa 3 lần (vẫn lỗi thì tạm hoãn 10 phút, captcha hoãn nhóm email 20 phút); lỗi chốt an toàn tạm bỏ qua để chạy hết các acc còn lại rồi tự quay lại thử lại acc đó.
- **Chuyển các nút sang nhận diện hình ảnh (kèm đa tỉ lệ `FindMultiScale`)**: Nhận diện trực tiếp tâm ảnh cho 4 tab tài nguyên, `Tạo Đội`, `HÀNH QUÂN`, `BỎ`, `Liên minh`, 2 tab Quà liên minh, nút `ĐI`, `OK`, ô Email/Mật khẩu IGG, dấu `X` bảng và dấu `X` khung Chat thay vì bấm tọa độ cứng.
- **Acc farm — Tự thả bù khi đang chờ lượt kế tiếp**: Trong lúc chờ tới giờ acc sau, nếu acc hiện đang đăng nhập có bật Thu thập mà thiếu đội (`< max`, ví dụ chưa đủ `5/5`) liên tục 2s, bot tự thả bù cho kín slot và đọc cập nhật lại thời gian đạo farm lâu nhất của acc đó.

### v1.0.7 (2026-12-28)
- **Tạm dừng thông minh khi chạm/di chuột**: Khi bạn di chuyển chuột, bot tạm dừng ngay tại đúng thao tác đang chạy (đóng băng đồng hồ timeout, không giật chuột và không bắn lỗi rác vào log) rồi tự tiếp tục đúng bước đó sau khi chuột đứng yên **2 giây**.
- **Chờ tải màn hình tối đa 10 giây cho máy yếu**: Khi chuyển trang/mở bảng, nếu ảnh khớp bot bấm luôn; nếu máy yếu load chậm, bot kiên nhẫn chờ tối đa **10 giây** trên toàn bộ các module thay vì báo lỗi sớm sau `1–5s`.

### v1.0.6 (2026-12-28)
- **Thủy Chiến (Water War) — Sửa lỗi kẹt ở màn Kết thúc trận chiến**: Bổ sung biến thể mẫu nhận diện dòng *"Nhấn vào bất kỳ đâu để tiếp tục."* (`ww_end_2.png`) và dùng `FindBest` với ngưỡng `0.70` để không bị trượt khi nền mờ phía sau thay đổi sáng/tối theo bản đồ.

### v1.0.5 (2026-12-27)
- **Acc farm — Gọn giao diện**: Gỡ bỏ ô *Chạy lại mỗi … phút* (do bot đã tự hẹn lịch theo đạo lâu nhất của từng acc); đặt thời gian lặp dự phòng là **190 phút** cho trường hợp acc không bật Thu thập hoặc không đọc được đồng hồ.

### v1.0.4 (2026-12-27)
- **Acc farm — Đợi các đạo vào hết mỏ & hẹn lịch thông minh theo từng acc**:
  - Sau mỗi lần thả farm, bot mở **TÓM TẮT ĐỘI** đợi toàn bộ các đạo đã ngồi vào mỏ (xẻng xanh / `Thu thập...`), rồi đọc thời gian còn lại của **đạo lâu nhất** để hẹn chính xác thời điểm quay lại acc đó (lưu vào `farm.json` và hiển thị `→ HH:mm` trên bảng Acc farm).
  - Xếp lượt theo giờ kết thúc sớm nhất của từng acc; nếu **2 acc kết thúc cùng thời điểm**, acc lưu thời gian trước sẽ được chạy trước rồi mới đến acc sau.

### v1.0.3 (2026-12-27)
- **Đăng nhập / Đổi tài khoản ổn định hơn trên máy yếu**: Tự động chờ `2s` và bấm lại tối đa `5` lần nếu sau khi bấm nút màn hình chưa chuyển trang (áp dụng cho cả các nút trong game lẫn trang đăng nhập IGG; tự dừng bấm ngay khi trang đang tải hoặc xuất hiện captcha).

### v1.0.2 (2026-12-26)
- **Acc farm — Kiểm tra thời gian đạo đang thu thập**: Khi vào acc có đạo đang ở ngoài, bot mở bảng **TÓM TẮT ĐỘI** để xem thời gian còn lại cạnh `Thu thập...`:
  - Có ít nhất 1 đạo còn **> 10 phút**: thoát bảng và thả farm bằng các slot trống tới khi kín slot.
  - Tất cả đạo đang thu thập đều **≤ 10 phút**: đợi tới khi không còn đạo nào ở ngoài rồi thả các đạo mới.
- **Acc farm — Đợi đạo đang rút lui (`Đang rút lui:` / mũi tên vàng)**: Thả kín các slot trống trước; nếu thả xong mà đạo đang rút lui vẫn chưa về nhà thì đợi về rồi thả nốt cho đủ max trước khi sang acc tiếp theo.

### v1.0.1 (2026-12-24)
- **Sửa lỗi đổi tài khoản IGG**: Cập nhật nhận diện trang đăng nhập IGG Account theo giao diện web mới của IGG.

### v1.0.0 (2026-12-24)
- Cập nhật địa chỉ bộ nhớ (offset) cho phiên bản game **1.64.0**.
- Phát hành bộ cài đặt đầu tiên kèm tính năng kiểm tra và tự động cập nhật trong app qua GitHub Releases.
