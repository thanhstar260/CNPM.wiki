# User story
> Với tư cách người thuê, tôi muốn biết những boardgame nào có thể thuê được và những thông tin liên quan như giá thuê, hình ảnh, ... <br>
> Bên cạnh đó, tôi cũng muốn tìm kiếm boardgame theo tên, thời lượng, ...  Biết được những boardgame nào đang giảm giá. <br>
# Khảo sát nghiệp vụ
> Bạn muốn trong website có những thành phần gì? <br>
> Bạn muốn sử dụng màu sắc, font chữ, style như thế nào cho website: màu mè, tối giản, bayby, sang trọng, thanh lịch, ... <br>
> Bạn muốn website mình có những chức năng gì? vd đặt hàng, thanh toán online, chat với khách, ...<br>

# Tính năng của web boardgame
**1. Đăng nhập:**
> Khách hàng nhập tài khoản( là số điện thoại hoặc gmail đã đăng kí tài khoản), mật khẩu để đăng nhập
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/log_in.png" width="400" height="300">

**2. Tạo tài khoản:**

**3. Xem nhanh:**
> Khi khách hàng đưa chuột vào ảnh sản phẩm, nút "Xem nhanh" sẽ hiển thị.<br>
> Khách hàng bấm vào "Xem nhanh" khi muốn biết thêm một số thông tin sơ lược về sản phẩm.<br>
> Thông tin sơ lược về sản phẩm bao gồm tên sản phẩm, giá thuê mặc định, thông tin mô tả, một số hình ảnh thêm của sản phẩm,...
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/xem_nhanh0.png"> 
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/xem_nhanh1.png"> 
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/xem_nhanh.png" width="500" height="370">

**4. Sắp xếp và hiển thị các sản phẩm:**
> Khách hàng có thể chọn kiểu 1 trong các kiểu sắp xếp để hiển thị danh sách sản phẩm:
> * Mặc định: random
> * Độ phổ biến: Nhiều người thuê nhất cao nhất $\rightarrow$ thấp nhất
> * Đánh giá: Được đánh giá cao nhất $\rightarrow$ thấp nhất
> * Mới nhất: theo thời gian phát hành
> * Giá: từ cao $\rightarrow$ thấp or từ thấp $\rightarrow$ cao
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/sap_xep.png">

**5. Lọc các sản phẩm theo giá:**
> Khách hàng kéo thả trên thanh trượt ở mục "LOC" để chọn giá <br>
> Trang web sẽ hiện thị các sản phẩm có giá $\leq$ mức giá đã chọn
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/loc.png" width="300" height="200"> 

**6. Tìm kiếm theo tên boardgame** <br>
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/search.png" width="500" height="100" >

**7. Xem giỏ hàng:** <br>

**8. Hiển thị các sản phẩm đang giảm giá** <br>
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/giam_gia.png" width="300" height="350">

**9. Thêm sản phẩm vào mục yêu thích**

**10. Thông tin sản phẩm**
> Click vào sản phẩm, trang web sẽ chuyển hướng đến trang thông tin sản phẩm, thể hiện chi tiết thông tin của từng sản phẩm bao gồm: tên, đánh giá, còn bao nhiêu bộ trong kho, mức giá thuê theo ngày, nhà phát hành, độ tuổi phù hợp cho người chơi, số lượng người chơi và thời lượng.

**11. Gửi yêu cầu thuê**
# Cấu trúc website
## Header
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/header.png">

### Banner
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/top_banner.png">

### Logo
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/logo.png">


### Search bar
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/Screenshot%202023-05-07%20193903.png">

### Log in (Modal)
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/log_in.png">

### Navigation bar
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/navigation.png">

## Banner
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/banner.png">

## Content
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Content/Content.png">

### Sort
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Content/sort.png">

### Item list
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Content/item_list.png">

### Sub item list
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Content/sub_item_list.png">

### Filter
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Header/Screenshot%202023-05-07%20193903.png">

## Footer
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Footer/Footer.png">

### Information
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Footer/Info.png">

### Copyright
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/Footer/Copyright.png"> 

## Website layout
<img src="https://github.com/thanhstar260/CNPM/blob/master/Img/layout/index.png">