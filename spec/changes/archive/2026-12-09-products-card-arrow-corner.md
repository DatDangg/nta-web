---
id: products-card-arrow-corner
type: feature
status: done
created: 2026-12-09
---

# Trang Sản phẩm: dời nút mũi tên xuống góc phải dưới thẻ

## Yêu cầu
Nút mũi tên trong thẻ sản phẩm (có ảnh điện thoại/màn hình) đang nằm ở mép phải cột chữ (giữa thẻ, sát chip) → dời về góc phải dưới thẻ. Follow-up CR-047. User xem demo local và chốt trong chat 2026-12-09.

## Bối cảnh
- Màn/route: `/[locale]/products`, `sm` trở lên.
- Trước: hàng chip + nút thuộc cột chữ `sm:max-w-[60%]` → nút cách mép phải thẻ ~180px.
- Sau: giới hạn bề rộng chỉ áp cho khối chữ (icon/tiêu đề/mô tả) và nhóm chip; hàng dưới trải hết thẻ, nút `ml-auto` sát mép phải.

## Acceptance (bắt buộc)
- [x] sm+: nút cách mép phải/mép dưới thẻ bằng padding thẻ (~28px), không đè ảnh/chip.
- [x] Mobile giữ nguyên bố cục.
- [x] Chỉ áp cho thẻ ảnh `phone` (/products); thẻ `window` (/solutions/*), `photo` (case-studies), không ảnh giữ nguyên bố cục cũ. Thẻ phone không chip: nút vẫn bên phải (`ml-auto`).

## Kết quả
- Done 2026-12-09, `src/components/listing/ListingCard.tsx`. Đo: 1305px nút cách mép 29/29px, cách đáy điện thoại 58px, chip cách điện thoại ~11px; 1024px cách điện thoại 201px; 375px không đổi.
- Phân loại MODIFY (UI hiển thị), không đổi behavior/contract → no spec bump.
- Reviewer round 1 FAIL (đổi cả thẻ `window` ở /solutions → nguy cơ nút đè ảnh) → giới hạn thay đổi cho `phone`; round 2 STRICT PASS: `.context/review-reports/feature-products-card-arrow-corner-phase-1-task-01-round-2-review.md`. Đo /solutions/ai 1305px: cột 297/596px, nút trong cột trái như cũ. typecheck/lint/build PASS.
