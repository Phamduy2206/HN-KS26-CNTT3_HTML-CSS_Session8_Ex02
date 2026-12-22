
 1. Khi chưa đặt thứ tự lớp (z-index) cho .overlay
- Phần tử được chọn: <p class="site-name">Nha khoa Răng Xinh</p> (nằm trong <header>).
- Lý do: Thẻ <header> có position: sticky; z-index: 10;, nên nó nằm ở tầng xếp chồng 10. Trong khi đó, .overlay tuy có position: fixed; nhưng chưa khai báo z-index (mặc định là auto, được vẽ ở tầng thấp hơn z-index: 10). Vì vậy, phần đầu trang đè lên trên lớp phủ .overlay và nhận trực tiếp thao tác chuột khi bấm Kiểm tra.

 2. Điểm tựa của nút "Đóng" nếu bỏ position của .dialog
- Điểm tựa mới: Thẻ <div class="overlay"> (cũng chính là toàn bộ khung nhìn vì .overlay đang đặt position: fixed với bốn tọa độ 0).
- Lý do: Phần tử con có position: absolute; (.close-link) sẽ lấy phần tử tổ tiên gần nhất có position khác static làm điểm tựa. Khi .dialog không còn position: relative;, nó trở về mặc định static, nên .close-link bỏ qua .dialog và bám vào .overlay ở góc trên bên phải màn hình.