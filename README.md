# Dataset Mây Tea

Chuỗi trà sữa giả lập **Mây Tea**: 20 chi nhánh ở Hồ Chí Minh, Hà Nội, Đà Nẵng, dữ liệu từ 01/01/2025 đến 30/11/2026.
Toàn bộ là dữ liệu giả lập phục vụ học tập.

Tiền tệ: VND. Thời gian: giờ Việt Nam (UTC+7), trừ khi ghi chú khác.

## Danh sách bảng

| File | Mô tả | Dùng ở buổi |
|---|---|---|
| `branches.csv` | Chi nhánh | Mọi buổi |
| `products.csv` | Menu, giá size M, giá vốn | B3, B8 |
| `price_history.csv` | Lịch sử giá theo ngày hiệu lực | B3 |
| `customers.csv` | Khách hàng thành viên | B5 |
| `orders.parquet` | Đơn hàng | Mọi buổi |
| `order_items.parquet` | Chi tiết từng dòng sản phẩm trong đơn | B3, B5, B8 |
| `app_events.parquet` | Log hành vi trên app, 09–11/2026 | B5, B9 |
| `marketing_spend.csv` | Chi phí quảng cáo và đăng ký mới theo ngày, kênh | B8 |
| `ab_test_checkout.csv` | Kết quả A/B test khuyến mãi trên app, 09/2026 | B7 |
| `voucher_campaign.csv` | Chiến dịch voucher và tỷ lệ mua lại | B6 |
| `orders_dirty_2026_10.csv` | Đơn tháng 10/2026 xuất thô từ nhiều hệ thống, **chưa làm sạch** | B2 |

## Cột chính

**branches**: `branch_id`, `branch_name`, `city`, `district`, `store_type` (Flagship / Standard / Kiosk), `open_date`, `seats`

**products**: `product_id`, `product_name`, `category`, `price_M` (giá size M hiện tại), `unit_cost_M`, `has_size_L`, `is_active`, `note`.
Size L cộng thêm 6.000đ.

**price_history**: `product_id`, `effective_from`, `price_M`

**customers**: `customer_id`, `signup_date`, `gender`, `birth_year`, `city`, `home_branch_id`, `acquisition_channel`, `platform`

**orders**: `order_id`, `order_ts`, `branch_id`, `customer_id` (trống = khách vãng lai), `channel` (Tại quầy / App Mây Tea / GrabFood / ShopeeFood),
`payment_method`, `status` (completed / cancelled / refunded), `n_items`, `subtotal`, `voucher_code`, `discount`, `total_amount` = subtotal − discount

**order_items**: `order_id`, `line_no`, `product_id`, `size` (M / L, trống với topping và bánh), `qty`, `unit_price` (giá thực bán, đã gồm size và giá theo kênh), `line_total`

**app_events**: `event_ts`, `session_id`, `customer_id`, `platform`, `app_version`, `event_name`
(app_open → view_menu → view_product → add_to_cart → begin_checkout → payment_attempt → payment_success / payment_fail),
`branch_id`, `payment_method`, `order_id` (chỉ có ở payment_success), `error_code` (chỉ có ở payment_fail)

**marketing_spend**: `date`, `channel`, `spend`, `impressions`, `clicks`, `new_signups`

**ab_test_checkout**: `user_id`, `assigned_date`, `variant` (A / B), `variant_name`, `platform`, `user_type`, `sessions`,
`converted` (0/1), `n_orders`, `gmv`, `promo_cost` (chi phí khuyến mãi công ty chịu), `net_revenue` = gmv − promo_cost

**voucher_campaign**: `customer_id`, `segment` (Khách mới / Khách cũ), `voucher`, `repurchased_30d` (0/1)

## Đọc dữ liệu trên Colab

```python
import pandas as pd
orders = pd.read_parquet("maytea_data/orders.parquet")
branches = pd.read_csv("maytea_data/branches.csv")
```
