# Thông tin đơn hàng, khách hàng và nhân viên

## Context
Để chủ cửa hàng có thể dễ dàng quản lý thông tin cửa hàng mình thì chương trình phải có tính năng lưu trữ thông tin, hiển thị thông tin.

## Thông tin đơn hàng

Từ màn hình chính ta có thể vào chức năng quản lý đơn hàng, lúc này ta có thể thấy được danh sách của đơn hàng hiển thị dưới dạng từng thẻ và với từng đơn hàng hiển thị một số thông tin cơ bản:

- Với các đơn hàng đang chờ
   * Mã đơn hàng
   * Mã khách hàng đã tạo đơn hàng
   * Ngày khởi tạo đơn hàng

- Với các đơn hàng đang cho mượn
   * Mã đơn hàng
   * Mã khách hàng đã mượn
   * Hạn trả sách

- Với các đơn hàng đã trả
   * Mã đơn hàng
   * Mã khách hàng
   * Ngày trả

Để hiện thông tin chi tiết của một đơn hàng ta chọn môn đơn hàng để vào màn hình chi tiết đơn hàng.Các thông tin chi tiết sẽ được hiển thị:

* Mã đơn hàng
* Mã khách hàng đã tạo đơn
* Ngày tạo đơn
* Ngày hẹn trả
* Ngày trả (Với đơn hàng có tình trạng _đang chờ_ và _đang cho mượn_ thì giá trị sẽ là null)
* Danh sách các quyến sách muốn mượn
* Mã nhân viên xử lý đơn hàng 

## Thông tin nhân viên
Từ màn hình chính ta có thể vào chức năng quản lý nhân viên, lúc này ta có thể thấy được danh sách các nhân viên hiện thị dưới dạng từng thẻ cùng với và với từng nhân viên hiển thị một số thông tin cơ bản:

* Mã nhân viên
* Hình ảnh của nhân viên
* Họ tên
* Giới tính

Để hiện thông tin chi tiết của một nhân viên ta chọn một nhân viên trong danh sách để vào màn hình thông tin chi tiết. Các thông tin chi tiết bao gồm:

* Mã nhân viên
* Hình ảnh của nhân viên
* Họ và tên nhân viên
* Email
* Số điện thoại
* Địa chỉ
* Danh sách các đơn hàng mà người này xử lý

## Thông tin khách hàng

Từ màn hình chính ta có thể vào chức năng quản lý khách hàng, lúc này ta có thể thấy được danh sách các khách hàng hiển thị dưới dạng từng thẻ và với từng khách hàng hiển thị một số thông tin cơ bản:

* Mã khách hàng
* Hình ảnh của nhân viên
* Họ tên
* Giới tính

Để hiện thông tin chi tiết của một nhân viên ta chọn một nhân viên trong danh sách để vào màn hình thông tin chi tiết. Các thông tin chi tiết bao gồm:

* Mã khách hàng
* Hình ảnh của khách hàng
* Họ và tên khách hàng
* Email
* Số điện thoại
* Địa chỉ
* Danh sách các đơn hàng mà người này đã tạo ra (các đơn hàng bị hủy sẽ không xuất hiện)





