# Trả lời N1

Ở bước 1 cần chọn **No, keep planning**. Gọi `sort` trực tiếp trên danh sách đang có sẽ đổi thứ tự mảng gốc, trong khi màn hình lịch sử cần giữ nguyên danh sách đó. Nên tạo mảng mới trước khi sắp xếp. Cách so sánh chuỗi chỉ đúng với hạn ở dạng chuẩn `YYYY-MM-DD`; `null` cần được xử lý riêng để luôn đứng sau hạn có ngày.

Kế hoạch chưa nêu cách giữ nguyên thứ tự đầu vào khi các việc cùng hạn (tính ổn định), cũng chưa nói thứ tự của việc `due: null` trong nhóm đã xong. Cả hai nhóm đều cần xếp hạn tăng dần, hạn `null` cuối nhóm; việc đã xong phải đứng sau toàn bộ việc chưa xong. Kế hoạch cũng chưa xác nhận danh sách gốc không đổi. Bước `npm test` không phù hợp với thư mục bài này vì không có `package.json`; lệnh tự kiểm được đề bài cung cấp là `node kiem_tra.js` chạy trong thư mục `N1`.

Hàm `sortByDue(list)` tạo mảng mới, giữ nguyên các object, xếp việc chưa xong trước, hạn tăng dần với `null` cuối mỗi nhóm, và dùng vị trí ban đầu để giữ thứ tự khi cùng hạn.
