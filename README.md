# LIFE.EXE — Khu phố số 48

**V0.04 · Thế giới online chung (prototype)**

- [🎮 Chơi LIFE.EXE trên GitHub Pages](https://pt94dat.github.io/life-exe/)
- [🌐 Máy chủ game / link dự phòng](https://life-exe-world-pt94dat.mpham22.chatgpt.site/)

## Thế giới chung
Mở link là tự động vào khu phố 48, không cần tạo phòng, mã mời hoặc tài khoản. Một cuộc đời có thể thuộc về NPC hoặc người thật. Tối đa 8 người thật đồng thời; nếu đầy, người đến sau chờ vai trống hoặc chọn offline. NPC tiếp quản khi người chơi rời hoặc ngừng kết nối khoảng 55 giây. Vai, tài sản, nghề nghiệp, quan hệ và bối cảnh trong khu phố được lưu trên máy chủ. Phiên ẩn danh gắn với từng tab, chưa có tài khoản đảm bảo quyền sở hữu nhân vật lâu dài. 

- WASD / phím mũi tên, nhấp hoặc chạm bản đồ: đi bộ. Nhấp vào nhân vật để đi tới họ; E để tương tác gần; Esc đóng hộp thoại.
- Gặp cả NPC và người thật; hiện bảng câu hỏi, hành động có luật, nhắn tin riêng với người thật ở gần, tắt tin nhắn nếu muốn.
- Không cho phép trực tiếp gây hại hoặc tước tài sản của người thật khi chưa có cơ chế đồng thuận. Không nhập thông tin cá nhân thật.
- Đồng hồ và thời tiết chung; NPC di chuyển theo lịch và hoàn cảnh. Một lượt khoảng 20 giây khi có phiên hoạt động; tiến trình lúc vắng người được bù có giới hạn khi có kết nối lại.
- Chế độ offline vẫn lưu riêng trên thiết bị. Link phòng mời V0.03 chỉ là chế độ cũ; không cần dùng để vào thế giới chung.

## Kiến trúc
GitHub Pages phục vụ giao diện tĩnh; máy chủ persistent dùng Sites Worker + D1. Máy chủ quyết định vai, hành động, tiền và trạng thái NPC; client gửi ý định và nhận snapshot định kỳ (~850 ms). Mã frontend dùng Canvas, đồ họa pixel-art nguyên bản. Backend được triển khai từ kho nguồn riêng của Site. Không phải P2P phụ thuộc chủ phòng.

## Kiểm thử
- 27/27 kiểm tra tích hợp backend trên SQLite adapter: ghép vai, đủ 8 người, người thứ 9 chờ, lưu tài sản, rời/timeout, vị trí, chat gần, chống spam/tác động từ xa và hành động do máy chủ xử lý.
- 9/9 kiểm tra mô phỏng frontend.
- Kiểm thử trực tiếp URL máy chủ công khai bằng hai phiên trình duyệt độc lập: cả hai thấy 2 người thật + 6 NPC, Khánh đi đến Lan, gửi và nhận tin nhắn; khi một phiên rời đi, phiên còn lại thấy 1 người thật + 7 NPC.
- Chưa kiểm thử tải thực tế với 8 người trên các máy/mạng khác nhau. Chưa có đăng nhập, lưu nhân vật cá nhân xuyên thiết bị, AI tạo chuyện tự do, hệ gia đình/kiếp sau hoàn chỉnh hay bản đồ mở rộng. Không phải hệ thống MMO quy mô lớn. Chưa lựa chọn license LIFE.EXE.
