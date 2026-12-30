# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | `nightly: list[int]`, `k: int` | `list[int]` gồm `len(nightly) - k + 1` tổng giá; phần tử thứ `d` là tổng `k` đêm nhận phòng ngày `d`. | - **`k <= 0`:** ném `ValueError("số đêm phải lớn hơn 0")`.<br>- **`k > len(nightly)` hoặc `nightly` rỗng:** trả `[]`.<br>- **`k = 1`:** trả bản sao bảng giá `nightly`; **`k = len(nightly)`:** trả list 1 phần tử.<br>- **`n = 365.000, k = 90.000`:** chạy xong `< 2 giây`. |
| `cheapest_stay` | `nightly: list[int]`, `k: int` | `(best_day, best_total)` — cặp `(int, int)` ngày nhận phòng và tổng giá thấp nhất. | - **Bằng giá:** chỉ dùng `<` nên giữ ngày nhận phòng **sớm nhất** (ví dụ `[500, 300, 300, 500, 300, 300], k=2` -> `(1, 600)`).<br>- **`k > len(nightly)` / rỗng:** trả `None`.<br>- **`k <= 0`:** ném `ValueError("số đêm phải lớn hơn 0")`. |
| `stays_within` | `nightly: list[int]`, `k: int`, `budget: int` | `list[int]` các ngày nhận phòng (tăng dần) có tổng giá `<= budget`. | - **Bằng ngân sách:** vẫn được tính.<br>- **Không ngày nào đạt / `k > len(nightly)`:** trả `[]`.<br>- **`k <= 0`:** ném `ValueError("số đêm phải lớn hơn 0")`. |
| `stay_report` | `nightly: list[int]`, `k: int`, `budget: int` | `list[str]` gồm 2 dòng:<br>`"{k} đêm rẻ nhất: nhận ngày {best_day}, tổng {best_total}"`<br>`"Vừa ngân sách {budget}: nhận ngày {danh_sách}"`. | - **`k > len(nightly)` / rỗng:** trả 1 dòng `"{k} đêm: bảng giá chỉ có {len(nightly)} đêm"`.<br>- **Không có ngày nào vừa ngân sách:** dòng 2 ghi `"Vừa ngân sách {budget}: nhận ngày không có ngày nào"`.<br>- **`k <= 0`:** ném `ValueError("số đêm phải lớn hơn 0")`. |

## 2. Quy trình bốn bước

Theo quy trình 4 bước thiết kế thuật toán (Lesson 01):
1. **Bước 1 — Lời giải tính lại từ đầu (vét cạn):** Với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, tính `sum(nightly[d : d + k])`. Cách này đúng tuyệt đối nhưng tốn `O(k * (n - k + 1))`.
2. **Bước 2 — Tìm phần việc lặp thừa:** Hai kỳ nghỉ `k` đêm liên tiếp bắt đầu ở ngày `d` và `d + 1` dùng chung tới **`k - 1` đêm ở giữa** (`nightly[d + 1 .. d + k - 1]`), chỉ khác nhau đúng 1 đêm đầu bị bỏ ra (`nightly[d]`) và 1 đêm mới được thêm vào (`nightly[d + k]`). Việc cộng lại `k - 1` đêm chung ở mỗi bước là hoàn toàn dư thừa.
3. **Bước 3 — Cửa sổ trượt bỏ phần lặp:** Tính tổng `k` đêm đầu tiên một lần (`current_total = sum(nightly[:k])`), sau đó mỗi bước trượt sang phải 1 đêm chỉ cập nhật `current_total += nightly[i] - nightly[i - k]` trong thời gian `O(1)`.
4. **Bước 4 — Đối chiếu kiểm chứng:** Chạy ngẫu nhiên 300 bộ nhỏ so sánh kết quả của `window_totals`, `stays_within`, `cheapest_stay` với lời giải tính lại từ đầu `sum(a[i:i+k])` để bảo đảm không sai lệch ở biên hay khi bằng giá.

## 3. Giải thuật window_totals và lưu đồ

### Các bước giải thuật
1. **B1:** Nếu `k <= 0`, ném `ValueError("số đêm phải lớn hơn 0")`.
2. **B2:** Nếu `k > len(nightly)`, trả về `[]`.
3. **B3:** Tính tổng cửa sổ đầu tiên `current_total = sum(nightly[:k])` và khởi tạo `totals = [current_total]`.
4. **B4:** Với mỗi chỉ số `i` từ `k` đến `len(nightly) - 1`:
   - Cập nhật `current_total += nightly[i] - nightly[i - k]`.
   - Thêm `current_total` vào `totals`.
5. **B5:** Trả về `totals`.

### Lưu đồ thuật toán

```mermaid
flowchart TD
    A["Bắt đầu window_totals(nightly, k)"] --> B{"k <= 0?"}
    B -- "Có" --> C["Ném ValueError('số đêm phải lớn hơn 0')"]
    B -- "Không" --> D{"k > len(nightly)?"}
    D -- "Có" --> E["Trả về []"]
    D -- "Không" --> F["current_total = sum(nightly[:k]); totals = [current_total]; i = k"]
    F --> G{"i < len(nightly)?"}
    G -- "Có" --> H["current_total += nightly[i] - nightly[i - k]; totals.append(current_total); i += 1"]
    H --> G
    G -- "Không" --> I["Trả về totals"]
```

## 4. Chạy tay k = 3

Bảng giá mẫu: `nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`.
Cửa sổ đầu (`0..2`): `800 + 800 + 950 = 2550` (nhận ngày `0`).

| `i` | Thêm `nightly[i]` | Bớt `nightly[i - 3]` | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| `3` | `1200` | `800` | `2550 + 1200 - 800 = 2950` | `1` |
| `4` | `1200` | `800` | `2950 + 1200 - 800 = 3350` | `2` |
| `5` | `800` | `950` | `3350 + 800 - 950 = 3200` | `3` |
| `6` | `750` | `1200` | `3200 + 750 - 1200 = 2750` | `4` |
| `7` | `750` | `1200` | `2750 + 750 - 1200 = 2300` | `5` |
| `8` | `800` | `800` | `2300 + 800 - 800 = 2300` | `6` |
| `9` | `950` | `750` | `2300 + 950 - 750 = 2500` | `7` |

## 5. Bộ dữ liệu thử

| Bẫy kiểm tra | Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| Bằng giá lấy ngày sớm nhất | `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` | `(1, 600)` | `(1, 600)` (`PASSED`) |
| `k > len(nightly)` và rỗng | `stay_report(NIGHTLY, 15, 9999)` và `window_totals([], 2)` | `["15 đêm: bảng giá chỉ có 14 đêm"]` và `[]` | Khớp hoàn toàn (`PASSED`) |
| `k <= 0` | `window_totals(NIGHTLY, 0)` và `cheapest_stay(NIGHTLY, -1)` | Ném `ValueError("số đêm phải lớn hơn 0")` | Ném đúng `ValueError` (`PASSED`) |
| `k = 1` và `k = len(nightly)` | `window_totals(NIGHTLY, 1)` và `stay_report(NIGHTLY, 14, 14000)` | `NIGHTLY` và `["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"]` | Khớp hoàn toàn (`PASSED`) |
| Không có ngày vừa ngân sách | `stay_report(NIGHTLY, 3, 2000)` | `["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2000: nhận ngày không có ngày nào"]` | Khớp hoàn toàn (`PASSED`) |
| Dữ liệu lớn `n = 365.000, k = 90.000` | `cheapest_stay(a, 90000)` | Hoàn thành `< 2 giây` | Cả 6 test `pytest` hoàn thành trong `0.06s` (`PASSED`) |

## 6. Độ phức tạp, số phép cộng

- **Độ phức tạp thời gian:**
  - Cách tính lại từ đầu: `O(k * (n - k + 1))` (xấu nhất `O(n^2)` khi `k ≈ n / 2`).
  - Cách cửa sổ trượt (`window_totals`, `cheapest_stay`, `stays_within`, `stay_report`): **`O(n)`** vì mỗi đêm trong `nightly` chỉ được cộng vào tối đa 1 lần và trừ ra tối đa 1 lần.
- **Bộ nhớ phụ:** `O(n - k + 1)` để lưu list `totals` (tối đa `O(n)`).
- **Ước tính số phép cộng/trừ với `n = 365.000`, `k = 90.000`:**
  - **Tính lại từ đầu:** Có `365.000 - 90.000 + 1 = 275.001` kỳ nghỉ, mỗi kỳ cộng `89.999` lần -> tổng cộng `275.001 × 89.999 ≈ 24.750.000.000` (~`24,75 tỷ` phép cộng).
  - **Cửa sổ trượt:** Tính kỳ đầu tốn `89.999` phép cộng, sau đó `275.000` bước trượt mỗi bước `1` phép cộng + `1` phép trừ -> tổng cộng `89.999 + 550.000 = 639.999` phép toán số học (ít hơn khoảng **38.670 lần**).
