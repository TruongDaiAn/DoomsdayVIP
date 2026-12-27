# DoomBot Special Releases

Bản phát hành bộ cài đặt **DoomBot Special** (đầy đủ tính năng + đọc bộ nhớ game).
Tải file cài đặt mới nhất tại mục **Releases**.

## Lịch sử cập nhật (Patch Notes)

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
