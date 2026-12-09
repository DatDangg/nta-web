Agent: reviewer

# Review — CR-048 products-card-arrow-corner — phase 1 task 01 — round 1

- **Review level:** STRICT
- **Reason:** `ListingCard` là shared component (products / solutions ai + enterprise / case-studies). Theo AGENTS.md § Reviewer rules, shared component → STRICT.
- **Blast radius:**
  - `/[locale]/products` — media `phone` (textWidth `sm:max-w-[60%]`). Đây là màn mục tiêu.
  - `/[locale]/solutions/ai`, `/[locale]/solutions/enterprise` — media `window` (`src/lib/content/solution-listing.ts:30`) → nhánh default của `CardMedia` (khung cửa sổ absolute `sm:-right-[18%] sm:top-[26%] sm:w-[68%]`), textWidth `sm:max-w-[50%]`.
  - `/[locale]/case-studies` — media `photo` → textWidth `''`.
  - Thẻ không chip (mọi route): trước đó nút nằm bên TRÁI (`justify-between` với 1 con), giờ nằm bên phải (`ml-auto`) — thay đổi có chủ đích (Acceptance #3).
  - `ListingCtaCard` (ProductStrip) — không bị đụng.

## Verify commands + result
| Lệnh | Kết quả |
|---|---|
| `npm run typecheck` (reviewer chạy lại) | PASS |
| `npm run lint` | PASS theo primary (0 error, 1 warning cũ `mdx/index.tsx`) — reviewer không chạy lại |
| `npm run build` | primary đang chạy, reviewer chưa có kết quả → chưa xác nhận |
| Đo trình duyệt | Primary chỉ đo `/products` (1305px, 1024px, 375px). Không có số đo cho `/solutions/*` |

## Findings
1. **[HIGH] Có khả năng hồi quy chưa được kiểm ở `/solutions/ai` + `/solutions/enterprise` (media `window`, sm+).**
   Trước đây nút mũi tên nằm trong cột chữ `sm:max-w-[50%]`, nên luôn ở nửa trái thẻ. Giờ hàng dưới trải hết thẻ + `ml-auto` nên nút sang góc phải dưới, tức x ∈ [W-72, W-28].
   Khung cửa sổ phủ x ≥ 0.5W (bị cắt ở mép phải) và y từ 0.26H đến ≈0.26H + 0.425W + ~30px (khung trình duyệt). Với `min-h-[350px]` và bề rộng thẻ ~500–600px, đáy khung vượt H-72, nên nút gần như chắc chắn nằm đè lên ảnh chụp màn hình. Nội dung chữ có z-10 nên nút ở trên ảnh, nhưng điều đó vẫn vi phạm Acceptance #1 "không đè ảnh/chip".
   Phần này chưa có số đo trên trình duyệt, vì primary đã dừng dev server để build nên reviewer chưa xác minh trực quan được.
   → Cần một trong hai:
   (a) đo `/solutions/ai` + `/solutions/enterprise` ở 1305px, 1024px và 640–768px, chứng minh nút không đè khung cửa sổ (hoặc user chấp nhận nút đè lên ảnh);
   (b) giới hạn thay đổi cho media `phone`, ví dụ chỉ bỏ giới hạn bề rộng hàng dưới khi `kind === 'phone'`, còn `window` giữ bố cục cũ.
2. **[INFO] media `photo` (case-studies):** textWidth `''` → wrapper `<div className="">` và `ul` có thêm 1 dấu cách thừa, không ảnh hưởng hiển thị. `ml-auto` cho kết quả giống `justify-between` khi có chip, nên không thấy hồi quy.
3. **[INFO] Mobile (<sm):** mọi class mới đều có tiền tố `sm:`, còn `ml-auto` cho kết quả giống `justify-between`, nên bố cục không đổi. Khớp với số đo 375px của primary.
4. **[INFO] Thẻ không chip:** nút chuyển từ trái sang phải ở MỌI route, khớp Acceptance #3. Nên ghi rõ trong change doc vì ảnh hưởng cả solutions và case-studies.
5. **[LOW] Change doc đã ở `archive/` với `status: done` và đã điền đường dẫn report reviewer TRƯỚC khi review PASS.** Điều này trái quy trình close-out (đóng sau Reviewer PASS). Nếu FAIL thì phải đưa change doc về trạng thái chưa xong.
6. Diff gọn, đúng ý đồ, chỉ đổi 1 file. Comment tiếng Việt mô tả lý do, không phải comment kể lể. Không có slop.

## Verdict: **FAIL**
Lý do: blast radius sang `/solutions/*` (media `window`) chưa được verify, và phân tích hình học cho thấy nút có khả năng đè lên khung ảnh, trái Acceptance #1. Build chưa có kết quả.
Để PASS round 2: bổ sung số đo/ảnh chụp `/solutions/ai` (hoặc `/solutions/enterprise`) ở sm/lg/xl cho thấy không đè, hoặc giới hạn thay đổi cho `phone`, cộng với kết quả build PASS.
