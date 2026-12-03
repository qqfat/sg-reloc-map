[繁體中文](README.md) | [简体中文](README.zh-CN.md) | [English](README.en.md) | **Tiếng Việt**

# Xem trước tầm đánh khi dời thành

Đánh dấu các tọa độ muốn đánh, tìm điểm dời thành bao phủ được nhiều mục tiêu nhất, và xem trước tầm đánh 60 ô trước khi dời thành.

Toàn bộ công cụ chỉ là một tệp `index.html`. Mọi tính toán chạy trong trình duyệt — không kết nối hay điều khiển game, tọa độ bạn đánh dấu chỉ lưu trong trình duyệt của bạn.

## Cách dùng

1. **Thêm mục tiêu**: bấm lên bản đồ, hoặc nhập `x,y` vào ô (có thể dán nhiều tọa độ cùng lúc). Bấm vào mục tiêu đã đánh dấu để xóa.
2. **Điểm dời thành đề xuất** liệt kê điểm bao được nhiều mục tiêu nhất, kèm các điểm thay thế bao được bằng số đó. Nếu mục tiêu quá phân tán, trang sẽ xếp thêm lần dời thứ 2, thứ 3.
3. **Thử điểm**: di chuột trên bản đồ để xem tầm đánh nếu dời thành đến đó.
4. Có thể điền **Vị trí thành chính hiện tại** — mục tiêu đã trong tầm sẽ không cần dời thành.
5. **Tìm ô tài nguyên**: bấm vào một cấp trong chú thích ở góc dưới bên trái (ví dụ 10). Bản đồ sẽ khoanh tròn mọi ô tài nguyên cấp đó và liệt kê những ô gần thành chính nhất — bấm vào để đến đó. Hàng bên dưới cho chọn thêm loại (Nông trại, Lâm trường, Mỏ đá): bấm 6 và Mỏ đá thì chỉ đánh dấu Mỏ đá Lv6; chỉ bấm loại thì đánh dấu loại đó ở mọi cấp.
6. Thành trì và cửa ải được ghi tên và cấp (ví dụ "Ung Huyện Lv2"), kèm hai công thành đại doanh ngay phía trên và phía dưới mỗi thành.

Ngôn ngữ tự chọn theo trình duyệt. Có thể đổi ở góc trên bên phải, hoặc thêm `?lang=zh-Hant`, `?lang=zh-Hans`, `?lang=en`, `?lang=vi` vào cuối địa chỉ.

## Giới hạn

- Trại sơn tặc, thành của người chơi khác và đất thuộc nước nào là trạng thái trực tiếp của máy chủ, trang này không thấy được. Nếu điểm đầu tiên bị chắn, hãy dùng điểm thay thế.
- Ô chính xác thành chính đáp xuống chỉ biết khi vào chế độ dời thành, nên điểm đề xuất luôn chừa 3 ô sai số.
- Vị trí công thành đại doanh được suy ra từ bản đồ (mỗi thành có một ô lớn trống ngay phía trên và phía dưới), không phải dữ liệu trực tiếp của trò chơi.

Công cụ không chính thức do người chơi tự làm, không liên quan đến nhà phát hành.
