# Mô phỏng 3D áp lực nước lên đập thủy điện

Mô hình 3D tương tác minh họa Chương 7 – 9 của bài tập lớn Giải tích 2 (MT1005), Đề tài 8: tính áp lực nước lên mặt thượng lưu của đập trọng lực và đập vòm bằng tích phân mặt. Nhóm 2, Trường Đại học Bách Khoa – ĐHQG TP.HCM.

## Nội dung

a) 7.1: mặt thượng lưu tô màu theo áp suất, đường đẳng áp cách nhau 10 m.
b) 7.2: biểu đồ P(z), so sánh có và không có phù sa.
c) 7.3: mặt cắt đứng, mũi tên vuông góc mái đập và hợp lực R tại tâm áp lực.
d) 7.4: trường vector áp lực trên toàn mặt đập.
e) 7.5: mặt bằng đập vòm tại z = 10 m, lực nén truyền vào hai vai.
f) 8: thay đổi H, a, b, β và xem độ nhạy của các đại lượng.
g) 9: kết luận.

## Cách dùng

Mở `index.html` bằng trình duyệt (cần Internet để tải Three.js từ CDN).

Kéo chuột để xoay, cuộn để phóng to, chuột phải để dời hình. Phím ← → chuyển cảnh, N ẩn/hiện ghi chú, H ẩn/hiện bảng số liệu, F toàn màn hình, R đặt lại góc nhìn.

## Công thức chính

P(z) = ρ₀g[(H − z) + β(H − z)²/2]

F = ∬ P·(−2bx, 1, −a) dx dz, với F_y = L·I₁, F_z = −a·F_y, F_x = 0.

Bộ tham số chuẩn: H = 60 m, L = 120 m, a = 0,2, b = 0,004 m⁻¹, β = 5·10⁻⁴ m⁻¹.

## Công nghệ

Three.js r128 (WebGL), OrbitControls, CSS2DRenderer. Toàn bộ nằm trong một file HTML.
