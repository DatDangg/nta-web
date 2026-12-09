Agent: reviewer

# Review — CR-048 products-card-arrow-corner — phase 1 task 01 — round 2

- **Review level:** STRICT
- **Reason:** `ListingCard` là shared component (products / solutions ai+enterprise / case-studies).
- **Blast radius (sau fix hướng b):**
  - `phone` (`/products`): cột nội dung không giới hạn; khối chữ + `ul` chip `sm:max-w-[60%]`; nút `ml-auto` → góc phải dưới. Đây là thay đổi có chủ đích.
  - `window` (`/solutions/ai`, `/solutions/enterprise`): `columnWidth = 'sm:max-w-[50%]'` trên cột như trước, `textWidth = ''`, không `ml-auto` → DOM/class tương đương bản gốc (chỉ thêm wrapper `<div className="">` không style).
  - `photo` (`/case-studies`) và thẻ không media: `columnWidth = textWidth = ''`, không `ml-auto` → tương đương bản gốc. Thẻ không chip vẫn để nút bên trái như cũ.
  - Mobile: mọi class giới hạn đều có tiền tố `sm:`; ở phone `ml-auto` cho kết quả giống `justify-between` khi có chip → không đổi.

## Verify commands + result
| Lệnh | Kết quả |
|---|---|
| `npm run typecheck` | PASS (primary, round 2) |
| `npm run lint` | 0 error, 1 warning cũ `mdx/index.tsx` (primary) |
| `npm run build` | PASS (primary) |
| Đo trình duyệt 1305px | `/vi/products`: nút cách mép phải 29px. `/vi/solutions/ai`: cột 297/596px, nút cách mép phải 326px, nằm trong cột trái như trước → không đè khung cửa sổ |

## Findings
1. Finding HIGH của round 1 (window bị đè) đã xử lý: nhánh `window` giữ nguyên bố cục cũ, có số đo chứng minh.
2. **[INFO]** Wrapper `<div className="">` và `ul` có thêm một dấu cách thừa khi `textWidth` rỗng. Không ảnh hưởng hiển thị, không cần sửa.
3. **[INFO]** Acceptance #3 (thẻ không chip, nút bên phải) nay chỉ đúng cho thẻ `phone`. Đây là đúng phạm vi `/products`. Nên ghi một dòng trong change doc rằng `window`/`photo` giữ nguyên.
4. **[INFO]** Change doc đã ở `archive/` trước PASS. Primary xác nhận archive nằm cùng commit sau PASS, chưa commit gì → chấp nhận.
5. Diff gọn, chỉ 1 file, comment nêu lý do. Không có slop.

## Verdict: **PASS**
