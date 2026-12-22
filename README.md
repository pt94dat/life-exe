# LIFE.EXE — Khu phố số 48

**V0.01 · Discovery / Proof of Fun · Prototype chưa phải trò chơi hoàn chỉnh.**

Một game mô phỏng cuộc đời 2D, nhẹ và không cần API trả phí. Đồ họa đơn giản, cuộc đời phức tạp, hỗn loạn có logic.

## Chơi thử

Nếu GitHub Pages đã được bật: [https://pt94dat.github.io/life-exe/](https://pt94dat.github.io/life-exe/). Nếu chưa bật, vào **Settings → Pages → Deploy from a branch → main → /(root) → Save**. Có thể tải `index.html` về và mở trực tiếp bằng trình duyệt.

## Có gì trong V0.01?

- Tạo nhân vật, chọn xuất phát điểm, tính cách và chế độ Bình yên / Hài hước / Hỗn loạn nhẹ.
- Phân bổ 12 điểm vào 5 kỹ năng (tối đa 4 điểm mỗi kỹ năng).
- 4 địa điểm, bản đồ 2D, 7 NPC có mục tiêu, lịch di chuyển và quan hệ riêng.
- Sự kiện có bối cảnh, nhiều cách xử lý, những câu chuyện NPC tự tạo, role grant có hạn và một callback về đồ vật.
- Nhập tự do với bộ nhận diện hành động tiếng Việt có phạm vi; chưa phải AI hiểu ngôn ngữ tùy ý.
- Làm việc, tìm việc, nghỉ việc, nghỉ ngơi, đối thoại, trò đùa, xin lỗi hoặc quan sát. Năng lượng, tiền, tâm trạng, quan hệ có giới hạn.
- Lưu cục bộ, xuất nhật ký JSON và bắt đầu đời mới với kỷ niệm (không chuyển tiền/điểm).

## Cấu trúc

`index.html` chứa giao diện, canvas pixel art đơn giản tự vẽ, CSS và engine JavaScript. Không có network backend, API key, thư viện bên thứ ba, hay yêu cầu cài đặt.

## Hướng dẫn

Chọn địa điểm trên bản đồ. Chọn NPC hoặc một trong các hành động gợi ý. Ô tự nhập hỗ trợ các ý định như "xin việc", "trò chuyện với An", "nghỉ ngơi", "troll Hà", "về nhà". Hành động không được hiểu không tự thay đổi trạng thái. Game chỉ trôi thời gian khi thực hiện hành động. Lưu dữ liệu trên trình duyệt hiện tại; xóa storage có thể mất save. 

## Kiểm tra và giới hạn

18 kiểm tra logic tự động trong môi trường Node với DOM mô phỏng đã đạt, gồm 150 lượt chờ liên tục. Chưa xác nhận giao diện trên trình duyệt thực / điện thoại thực do môi trường kiểm thử chưa có browser binary hoạt động, và chưa có playtest với người chơi thật. 
Trait và khả năng NPC mới ở mức sơ bộ; chưa có gia đình đa thế hệ, hệ thống kỹ năng tự đặt tên, thật sự già đi/tử vong/siêu nhiên, AI tổng quát hoặc multiplayer. Đây là phạm vi có chủ đích để kiểm chứng vòng chơi.
Không có nội dung hoặc lời khuyên gây hại ngoài đời; lựa chọn xung đột chỉ mang tính hư cấu, trừu tượng. Không thu thập dữ liệu online.
Chưa chọn giấy phép mã nguồn. Không có quyền sử dụng lại mặc định chỉ vì repository công khai.

## Roadmap

- V0.02: kiểm thử người chơi, mở rộng storylets, ký ức và kỹ năng.
- V0.03+: thử gia đình, vòng đời, role đảo chiều sâu hơn.
- Hybrid AI, multiplayer và hệ thống đời sau chỉ sau khi kiểm chứng niềm vui, tính nhất quán và quyền riêng tư.
