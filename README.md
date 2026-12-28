# DoomBot Special Releases

Bản phát hành bộ cài đặt **DoomBot Special** (đầy đủ tính năng + đọc bộ nhớ game).
Tải file cài đặt mới nhất tại mục **Releases**.

## Lịch sử cập nhật (Patch Notes)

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
