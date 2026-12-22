# LIFE.EXE — Khu phố số 48

**V0.02 · Prototype thử nghiệm NPC tự chủ + phòng chơi online bằng link mời.**

[🎮 Chơi LIFE.EXE](https://pt94dat.github.io/life-exe/)

## NPC tự sống
- 7 cư dân với hồ sơ riêng, nghề nghiệp, tiền, năng lượng, tâm trạng, kỹ năng, vị trí, mục tiêu và ký ức.
- Mỗi lượt, những cư dân chưa có người điều khiển chọn hành động dựa theo nhu cầu, giờ trong ngày, công việc, tính cách và may rủi. Họ có thể làm việc, kiếm tiền, nghỉ, giao lưu, đi tìm việc hoặc đổi công việc.
- Tab **Dân cư** hiển thị trạng thái hiện tại. Không ép NPC hay người chơi thành công giống nhau. Các sự kiện và callback của V0.01 vẫn còn.

## Phòng chơi mời (experimental)
1. Chọn **Phòng chơi → Tạo phòng mới**.
2. Chia sẻ mã/link mời riêng với bạn bè.
3. Người đến sau nhập tên, chọn **Vào phòng**. Hệ thống cấp ngẫu nhiên một trong các vai NPC chưa được người thật điều khiển.
4. Tối đa 8 người: chủ phòng và 7 vai cư dân. NPC tiếp tục điều khiển các vai trống. Khi người tham gia rời hoặc mất kết nối, NPC tiếp quản lại chính hồ sơ đó, không reset tiền và lịch sử.
5. Chủ phòng xử lý hành động, lưu trạng thái chính và giữ tab mở. Người chơi có thể trò chuyện, làm việc, đi lại, tìm việc, nghỉ, gửi lời mời. Trò đùa/xung đột với người thật bị chặn vì chưa có cơ chế đồng thuận.
6. Khi chủ phòng đóng trang, phòng kết thúc; khách trở về bản chơi offline riêng. Chủ phòng có thể mở lại thế giới từ bản lưu cục bộ và tạo mã mới.

**Kỹ thuật:** GitHub Pages + WebRTC data channel, sử dụng PeerJS 1.5.5 từ CDN khi bấm tạo/tham gia phòng. PeerJS Cloud làm signaling công cộng, không có server game chuyên dụng hoặc API trả phí. Link mời không phải tài khoản xác thực; hãy giữ kín mã và dùng tên nhân vật, không nhập dữ liệu cá nhân thật. Dữ liệu game được gửi giữa các thành viên phòng. Chủ phòng là authority và có quyền trả vai NPC. P2P có thể không kết nối ở một số mạng/NAT/firewall; chưa cấu hình TURN riêng. Không bảo đảm độ sẵn sàng của PeerJS Cloud.

## Kiểm thử và giới hạn
23 kiểm tra logic bằng Node với DOM và transport mô phỏng đạt, gồm migration save V0.01, tự chủ NPC, full 8 người, từ chối người thứ 9, tạm ngưng AI khi vai đã có người, xác minh action phía host, trả vai khi mất kết nối, và kiểm tra dữ liệu phòng lỗi. Đây không phải bằng chứng đã chơi thành công với 8 người qua internet. Chưa có kiểm thử tải hoặc multiplayer production. 
V0.01 vẫn chơi offline, không cần CDN nếu không mở phòng. Có lưu tiến trình cục bộ và xuất nhật ký JSON. Chưa có gia đình đa thế hệ đầy đủ, siêu nhiên, AI hiểu tự do toàn bộ câu hay trang đăng nhập.
Nội dung và đồ họa nguyên bản. Chưa lựa chọn license cho LIFE.EXE; PeerJS là thư viện MIT.

## Nguồn kỹ thuật
- [PeerJS getting started](https://peerjs.com/client/getting-started)
- [PeerJS FAQ: signaling và NAT](https://peerjs.com/client/faq)
- [PeerServer Cloud](https://peerjs.com/server/cloud)
