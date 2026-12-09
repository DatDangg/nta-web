---
id: products-card-layout-overlap
type: bug
status: done
created: 2026-12-09
---

# Trang Sản phẩm: thẻ thứ 3 bị hẹp + ảnh điện thoại che chữ mô tả

## Yêu cầu
Sửa bố cục lưới thẻ ở trang `/products` (desktop): 3 cột rộng bằng nhau; ảnh điện thoại trong thẻ không đè lên chữ.

## Bối cảnh / tái hiện (bug)
- Màn/route/role: `/[locale]/products`, khách (public), desktop ≥ lg (ảnh user chụp ~1730px).
- Bước tái hiện: mở trang Sản phẩm, xem lưới "Tất cả".
- Expected: 3 thẻ sản phẩm rộng bằng nhau; chữ mô tả/chip không bị ảnh điện thoại hay nút mũi tên che.
- Actual: thẻ "Em bé tương lai AI" nằm ở cột hẹp (lưới `1fr 1fr 0.74fr`) → tiêu đề xuống dòng, chip "Miễn phí mỗi ngày" chui dưới nút mũi tên; ở cả 3 thẻ khung điện thoại (absolute, rộng 37%, right 5%) chồng lên cột chữ (max-w 64%) → mô tả bị che.

## Root cause
- `src/components/listing/ListingExplorer.tsx:59` — lưới 3 cột `minmax(0,1fr)_minmax(0,1fr)_minmax(0,0.74fr)` thiết kế cho thẻ CTA ở cột 3; khi có 3 sản phẩm, sản phẩm thứ 3 rơi vào cột hẹp.
- `src/components/listing/ListingCard.tsx:21,76` — 64% (chữ) + 37% (điện thoại) + 5% (lề phải) = 106% > 100% → chồng ~6% rộng thẻ, cộng thêm xoay 5°.

## Acceptance (bắt buộc)
- [x] Desktop (lg+): lưới 3 cột bằng nhau; mọi thẻ sản phẩm cùng chiều rộng, kể cả khi thêm sản phẩm.
- [x] Ảnh điện thoại không đè lên tiêu đề/phụ đề/mô tả/chip ở sm, md, lg.
- [x] Mobile giữ nguyên bố cục (điện thoại nằm dưới chữ).
- [x] Thẻ CTA giữ hành vi hiện tại (lấp ô trống / xuống hàng mới).

## Ghi chú
Chỉ đổi class Tailwind, không đổi nội dung/behavior → no spec bump (bug hiển thị). User duyệt hướng sửa trong chat 2026-12-09.

## Kết quả
- Done 2026-12-09: lưới `lg:grid-cols-3`; thẻ phone: chữ `sm:max-w-[60%]`, điện thoại `sm:w-[32%] sm:right-[4%] sm:max-w-[190px]`. Khoảng hở chữ↔điện thoại đo được 27–50px ở 640/820/1024/1280/1730px. typecheck/lint/build PASS. Reviewer NORMAL PASS round 1: `.context/review-reports/bug-products-card-layout-overlap-phase-1-task-01-round-1-review.md`. No spec bump (bug hiển thị, không đổi behavior).
