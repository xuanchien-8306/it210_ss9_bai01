Phần 1 - Phân tích logic: Căn bệnh "Mất trí nhớ" do đâu?
Lỗi này xảy ra do sự kết hợp tai hại giữa vòng đời của HttpServletRequest và cơ chế hoạt động của lệnh redirect.

Cụ thể, khi dùng mắt đọc luồng chạy, kịch bản đã diễn ra như sau:

Request 1: Khách hàng bấm nút Thêm vào giỏ. Trình duyệt gửi một HTTP Request lên API /add-to-cart.

Lưu dữ liệu: Biến request lúc này giống như một chiếc hộp giấy. Fresher Dev đã bỏ giỏ hàng vào chiếc hộp này thông qua lệnh request.setAttribute().

Lệnh Redirect: Cuối hàm, code trả về redirect:/checkout. Lệnh này báo cho trình duyệt biết: "Chỗ này xong rồi, hãy tự động mở một đường link mới sang trang checkout đi".

Hủy Request 1: Ngay khi phản hồi redirect được gửi đi, vòng đời của Request 1 kết thúc. Chiếc hộp giấy (chứa giỏ hàng) lập tức bị máy chủ "đem vứt bỏ" (hủy khỏi bộ nhớ).

Request 2: Trình duyệt tuân lệnh, tự động gửi một HTTP Request mới tinh lên API /checkout.

Mất trí nhớ: Tại hàm /checkout, code lại đi tìm giỏ hàng trong chiếc hộp request mới tinh này. Tất nhiên là nó trống rỗng (bằng null).

Kết luận: Dữ liệu lưu trong request chỉ sống sót trong đúng 1 lần gửi - nhận. Muốn dữ liệu sống sót qua nhiều lần click chuột của khách hàng (quá trình lướt web), chúng ta phải dùng cơ chế lưu trữ dài hơi hơn: Session.