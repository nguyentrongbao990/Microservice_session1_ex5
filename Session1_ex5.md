# Bài tập: Phân tích Shopee theo Sub-domain

## 1. Phân nhóm các module của Shopee theo DDD

| Nhóm Sub-domain | Module / Service                               | Lý do phân loại                                                                                                                                                                  |
| --------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Core Domain     | Search & Recommendation Service                | Khả năng tìm kiếm, gợi ý sản phẩm phù hợp, cá nhân hóa trải nghiệm mua sắm là yếu tố tạo khác biệt lớn cho Shopee. Nếu gợi ý tốt, người dùng dễ mua hàng hơn và doanh thu tăng.  |
| Core Domain     | Promotion & Campaign Service                   | Các chương trình như voucher, flash sale, freeship, săn sale là điểm mạnh nổi bật của Shopee. Đây là yếu tố ảnh hưởng trực tiếp đến hành vi mua hàng và khả năng cạnh tranh.     |
| Core Domain     | Order Matching / Checkout Optimization Service | Quy trình đặt hàng, áp dụng voucher, tính phí, chọn vận chuyển, tối ưu trải nghiệm checkout ảnh hưởng trực tiếp đến tỷ lệ mua hàng thành công.                                   |
| Core Domain     | Seller Growth / Marketplace Management Service | Shopee là sàn thương mại điện tử nên việc thu hút, quản lý và hỗ trợ người bán phát triển là năng lực cốt lõi. Chất lượng người bán ảnh hưởng trực tiếp đến chất lượng toàn sàn. |
| Core Domain     | Trust & Safety Service                         | Quản lý gian lận, hàng giả, shop kém chất lượng, đánh giá bất thường và hành vi lạm dụng khuyến mãi là yếu tố quan trọng để giữ niềm tin của người mua và người bán.             |

## 2. Supporting Domain

| Nhóm Sub-domain   | Module / Service             | Lý do phân loại                                                                                                                                                                               |
| ----------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supporting Domain | Product Catalog Service      | Quản lý sản phẩm là chức năng rất quan trọng để vận hành sàn thương mại điện tử, nhưng bản thân việc lưu tên, mô tả, hình ảnh, giá và danh mục sản phẩm không phải yếu tố khác biệt lớn nhất. |
| Supporting Domain | Cart Service                 | Giỏ hàng hỗ trợ quá trình mua hàng, nhưng không phải năng lực tạo lợi thế cạnh tranh chính. Nó cần hoạt động tốt để hỗ trợ checkout và đơn hàng.                                              |
| Supporting Domain | Order Management Service     | Quản lý đơn hàng là nghiệp vụ quan trọng, nhưng chủ yếu hỗ trợ hoạt động mua bán. Nó cần chính xác, ổn định và liên kết tốt với thanh toán, vận chuyển, khuyến mãi.                           |
| Supporting Domain | Payment Service              | Thanh toán là phần bắt buộc trong thương mại điện tử. Tuy quan trọng, nhưng phần lớn có thể tích hợp với ngân hàng, ví điện tử hoặc cổng thanh toán bên ngoài.                                |
| Supporting Domain | Shipping / Logistics Service | Vận chuyển hỗ trợ trực tiếp cho trải nghiệm mua hàng. Với Shopee, logistics khá quan trọng, nhưng nếu xét theo DDD, nó thường hỗ trợ cho core marketplace hơn là bản thân core domain chính.  |
| Supporting Domain | Review & Rating Service      | Đánh giá giúp tăng độ tin cậy cho sản phẩm và shop. Nó hỗ trợ quá trình ra quyết định mua hàng, nhưng không phải phần cốt lõi nhất tạo nên khác biệt chiến lược.                              |
| Supporting Domain | Customer Support Service     | Hỗ trợ khách hàng, xử lý khiếu nại, đổi trả và hoàn tiền giúp duy trì trải nghiệm tốt, nhưng chủ yếu đóng vai trò hỗ trợ vận hành.                                                            |

## 3. Generic Domain

| Nhóm Sub-domain | Module / Service                | Lý do phân loại                                                                                                                                             |
| --------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Generic Domain  | User Authentication Service     | Đăng ký, đăng nhập, xác thực tài khoản là chức năng hầu như hệ thống nào cũng có. Có thể dùng thư viện, framework hoặc dịch vụ bên ngoài để triển khai.     |
| Generic Domain  | Notification Service            | Gửi email, SMS, push notification là chức năng phổ biến. Có thể sử dụng dịch vụ bên thứ ba như Firebase Cloud Messaging, email service hoặc SMS gateway.    |
| Generic Domain  | File / Image Storage Service    | Lưu trữ hình ảnh sản phẩm, avatar, video đánh giá là nhu cầu phổ biến. Có thể dùng cloud storage như Amazon S3, Google Cloud Storage hoặc dịch vụ tương tự. |
| Generic Domain  | Logging & Monitoring Service    | Ghi log, theo dõi hệ thống, cảnh báo lỗi là phần kỹ thuật chung mà hệ thống lớn nào cũng cần. Có thể dùng công cụ có sẵn như ELK, Prometheus, Grafana.      |
| Generic Domain  | Admin & Role Management Service | Quản lý quyền, vai trò, tài khoản quản trị là chức năng phổ biến trong nhiều hệ thống. Có thể dùng giải pháp có sẵn hoặc framework hỗ trợ.                  |
