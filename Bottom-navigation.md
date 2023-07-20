# Bottom navigation

## Context

Người dùng muốn có một phương thức để chuyển đổi giữa các acitivity của các chức năng nhanh, hiệu quả, dễ dàng tiếp cận và vẫn giúp cho giao diện app gọn gàng thì phương thức được chọn là bottom navigation

## Cấu tạo và chức năng

Chức năng chính của bottom navigation là giúp người dùng chuyển đổi giữa các activity của các chức năng.Khi chọn một nút ở trong bottom navigation thì phần mềm sẽ chuyển sang activity đã được gán với nút ấy.

Trên bottom navigation có tất cả 4 nút tương ứng với 4 chức năng
- Nút Book list: đây là nút mặc định sẽ được chọn khi mở chương trình.Giả sử đang ở activity khác khi ấn vào sẽ chuyển sang activity book list
- Nút Customer: Ấn nút này sẽ chuyển sang activity Customer
- nút Staff: Ấn nút này sẽ chuyển sang activity Staff
- nút Order: Ấn nút này sẽ chuyển sang acitivity Order

Khi ở trạng thái không được chọn, các nút sẽ chỉ hiện icon còn khi được chọn thì icon sẽ đổi màu và sẽ hiện ra thêm title (title có cùng màu với icon)
