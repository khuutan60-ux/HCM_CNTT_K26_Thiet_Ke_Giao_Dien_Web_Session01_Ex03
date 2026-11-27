## Mục tiêu & Nguyên tắc áp dụng
- Vẽ **User Flow** ngắn cho tính năng *"Đặt lại đơn cũ"*, xử lý tự động món bị hết hàng và minh bạch giá với món đổi giá.
- Dựng **Wireframe** màn hình *Xem lại giỏ* (tông đen - trắng - xám, tiếng Việt) theo 2 nguyên tắc Nielsen's Heuristics:
  - **Heuristic #1 (Visibility of System Status):** Hiển thị rõ trạng thái giỏ hàng sau khi hệ thống tự động gỡ món hết hàng và cập nhật giá mới.
  - **Heuristic #10 (Help and Documentation):** Cung cấp điểm truy cập trợ giúp ngay trên màn hình để hỗ trợ khách khi đơn có thay đổi.
- Tính toán chính xác tiền món, ưu đãi phí giao hàng và tổng thanh toán trước khi khách xác nhận đặt đơn.

---

## Bước 1: Tính tiền chi tiết (Khung Ghi chú trên FigJam)

### Bảng đối chiếu đơn cũ và thực tế hôm nay (14:00)
| Món ăn / Khoản phí | Số lượng | Đơn cũ | Thực tế hôm nay | Thành tiền | Trạng thái |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Cơm gà** | 2 phần | 45.000đ/phần | 48.000đ/phần | **96.000đ** | Tăng giá (+3.000đ/phần) |
| **Nước cam** | 1 ly | 20.000đ/ly | 20.000đ/ly | **20.000đ** | Không đổi giá |
| **Trà đá** | 1 ly | 5.000đ/ly | Hết hàng | **0đ** | Tự động gỡ khỏi giỏ |

### Phép tính tổng thanh toán
1. **Tiền món thực tế (sau khi loại Trà đá):**
   $$2 \times 48.000\text{đ} + 20.000\text{đ} = 96.000\text{đ} + 20.000\text{đ} = 116.000\text{đ}$$
2. **Điều kiện giảm phí giao hàng:**
   - Tiền món đạt **116.000đ** (thỏa điều kiện **>= 100.000đ**) $\rightarrow$ được **giảm 15.000đ** phí giao hàng.
   - Khách đặt lúc **14:00** (giờ thường, không có phụ phí cao điểm) $\rightarrow$ phí giao hàng tiêu chuẩn là **22.000đ**.
   - Phí giao hàng sau giảm: $22.000\text{đ} - 15.000\text{đ} = 7.000\text{đ}$.
3. **Tổng thanh toán cuối cùng:**
   $$116.000\text{đ} + 22.000\text{đ} - 15.000\text{đ} = 123.000\text{đ}$$

---

## Bước 2: User Flow ngắn (6 ô, 1 hình thoi)

### Danh sách 6 nút trong luồng
1. **[Oval]** Bấm "Đặt lại đơn" (Lịch sử đơn hàng)
2. **[Hình thoi]** Món còn hàng?
3. **[Hình chữ nhật - Nhánh Hết]** Loại món & báo hết hàng
4. **[Hình chữ nhật - Nhánh Còn]** Giữ món trong giỏ
5. **[Hình chữ nhật]** Màn hình Xem lại giỏ
6. **[Hình chữ nhật]** Bấm Đặt đơn (123.000đ)

### Sơ đồ luồng xử lý
```mermaid
flowchart TD
    Step1([1. Bấm 'Đặt lại đơn' - Lịch sử đơn hàng]) --> Step2{2. Món còn hàng?}
    Step2 -- Hết --> Step3[3. Loại món & báo hết hàng]
    Step2 -- Còn --> Step4[4. Giữ món trong giỏ]
    Step3 --> Step5[5. Màn hình Xem lại giỏ]
    Step4 --> Step5
    Step5 --> Step6[6. Bấm Đặt đơn - 123.000đ]
```

---

## Bước 3: Wireframe màn hình Xem lại giỏ (Đen - Trắng - Xám)

### Mô tả bố cục & thành phần UI
- **Thanh tiêu đề (Header):** Nút quay lại `[<-]`, tiêu đề `Xem lại giỏ hàng`, nút `[?] Trợ giúp` bên phải (**Heuristic #10**).
- **Banner thông báo đầu trang:** *"Trà đá đã hết hàng và được gỡ khỏi giỏ."* (**Heuristic #1**).
- **Danh sách món trong đơn:**
  - `2x Cơm gà`: Hiển thị rõ giá cũ gạch ngang `45.000đ` $\rightarrow$ giá mới `48.000đ/phần` (Thành tiền: `96.000đ`).
  - `1x Nước cam`: Đơn giá `20.000đ/ly` (Thành tiền: `20.000đ`).
- **Khối chi tiết thanh toán:**
  - Tiền món: `116.000đ`
  - Phí giao hàng: `22.000đ`
  - Giảm phí giao hàng: `-15.000đ`
  - **Tổng thanh toán:** `123.000đ`
- **Nút hành động cố định ở đáy (CTA):** `Đặt đơn · 123.000đ` — chiều cao tối thiểu **>= 48dp** (kích thước vùng chạm từ `48 x 48 dp` trở lên).

### Phác thảo ASCII Wireframe
```text
+-------------------------------------------------------+
| [<-]   Xem lại giỏ hàng                   [?] Trợ giúp|
+-------------------------------------------------------+
| [!] Trà đá đã hết hàng và được gỡ khỏi giỏ.           |
+-------------------------------------------------------+
| MÓN TRONG ĐƠN                                         |
|                                                       |
| [x] 2x Cơm gà                                         |
|     Giá cũ: 45.000đ -> Giá mới: 48.000đ/phần          |
|     Thành tiền: 96.000đ                               |
|                                                       |
| [x] 1x Nước cam                                       |
|     Đơn giá: 20.000đ/ly                               |
|     Thành tiền: 20.000đ                               |
+-------------------------------------------------------+
| CHI TIẾT THANH TOÁN                                   |
| Tiền món                                      116.000đ|
| Phí giao hàng                                  22.000đ|
| Giảm phí giao hàng                            -15.000đ|
| ----------------------------------------------------- |
| Tổng thanh toán                               123.000đ|
+-------------------------------------------------------+
| [             Đặt đơn · 123.000đ (48dp+)            ] |
+-------------------------------------------------------+
```
