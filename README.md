# LIFE.EXE — Khu phố số 48

**V0.03 · Prototype 2D tương tác**

[🎮 Chơi LIFE.EXE](https://pt94dat.github.io/life-exe/)

## Cách chơi
- WASD / phím mũi tên: đi bộ; nhấp/chạm bản đồ để tìm đường đến điểm đích. Nhấp vào NPC để đi tới họ và mở hội thoại khi ở đủ gần.
- E: tương tác với NPC gần nhất hoặc địa điểm hiện tại. Esc đóng hộp thoại; các phím số chọn câu trả lời. Có điều khiển cảm ứng trên điện thoại.
- Đi qua nhà trọ, văn phòng, quán cà phê, trạm xe buýt; NPC cũng đi lại, làm việc, nghỉ, trao đổi với nhau. Một giờ trò chơi trôi qua sau khoảng 20 giây khám phá hoặc một hành động có kết quả; tạm ngừng đồng hồ khi mở cửa sổ thao tác.
- Nhật ký, Dân cư, Hồ sơ ở nút Nhật ký. Lưu cục bộ tương thích V0.01/V0.02. Hành động tự nhập hiểu nhóm hành động có luật, không phải chatbot AI.
- 7 NPC độc lập, mục tiêu, nghề nghiệp, tiền, năng lượng, tâm trạng, kỹ năng, ký ức và quan hệ; sự kiện phụ thuộc hoàn cảnh, tình huống và xác suất.

## Phòng chơi mời (experimental)
1. Chọn **Phòng chơi → Tạo phòng mới**, chia sẻ link hoặc mã.
2. Người chơi mới được ghép vào một vai NPC còn trống; tối đa 8 người kể cả chủ phòng. NPC tiếp quản khi người chơi rời.
3. Chủ phòng là authority, giữ trạng thái và giữ tab mở. Gửi vị trí qua data channel, hành động có giới hạn; chưa cho troll/xung đột với người thật khi chưa có cơ chế đồng thuận.
4. Khi chủ phòng đóng game, khách về bản offline. Link mời không phải tài khoản xác thực; không nhập dữ liệu cá nhân thật.
5. V0.03 sử dụng giao thức phòng riêng; tất cả thành viên cần tải V0.03.

Kỹ thuật: GitHub Pages + WebRTC/PeerJS 1.5.5, PeerJS Cloud signaling công cộng, không có máy chủ game riêng hoặc TURN riêng. Một số mạng NAT/firewall có thể không kết nối. V0.02 đã tạo room thành công nhưng thử ghép giữa hai tab Cloud Browser bị timeout. V0.03 chưa xác nhận kết nối multiplayer thực tế.

## Kiểm thử và giới hạn
21 kiểm tra logic mô phỏng V0.03 qua Node: tạo thế giới, đi bộ, tìm đường, đổi khu vực, mở/đóng câu hỏi theo khoảng cách, thu nhập, NPC đi lại, đồng hồ, lưu/migration và kiểm tra khoảng cách người thật. Kiểm tra trực tiếp GitHub Pages đã mở được hộp thoại Hà và thực thi lựa chọn. Không phải kiểm thử tải hoặc bằng chứng kết nối 8 người thực tế. Đồ họa pixel-art nguyên bản vẽ qua Canvas; chưa có thế giới liên tục qua máy chủ, AI sinh chuyện tự do, gia đình đa thế hệ hay siêu nhiên đầy đủ. Chưa lựa chọn license LIFE.EXE.

Nguồn kỹ thuật: [PeerJS getting started](https://peerjs.com/client/getting-started), [PeerJS FAQ](https://peerjs.com/client/faq), [PeerServer Cloud](https://peerjs.com/server/cloud).
