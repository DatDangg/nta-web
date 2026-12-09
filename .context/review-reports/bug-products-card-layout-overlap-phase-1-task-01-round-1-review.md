# Review — bug-products-card-layout-overlap · phase-1 task-01 · round 1

Agent: reviewer
Date: 2026-12-09
Change doc: `spec/changes/2026-12-09-products-card-layout-overlap.md` (CR-047)
Scope: `git diff -- src/components/listing/` (ListingExplorer.tsx, ListingCard.tsx — chỉ đổi class Tailwind)

## Review level
NORMAL

## Reason
Diff chỉ đổi class Tailwind (layout/hiển thị), không đụng auth/API/schema/data. `ListingCard`/`ListingExplorer` là component dùng chung cho 4 trang (products, case-studies, solutions/ai, solutions/enterprise) nên không chọn FAST; nhưng thay đổi bị khoanh trong nhánh `columns === 3` và nhánh `media.kind === 'phone'`, nên không cần STRICT.

## Blast radius
- `gridClass` nhánh `columns === 3`: chỉ `src/app/[locale]/products/page.tsx` (dùng mặc định `columns = 3`). case-studies, solutions/ai, solutions/enterprise đều truyền `columns={2}`, không bị ảnh hưởng.
- `kind: 'phone'`: chỉ được tạo ở `src/app/[locale]/products/page.tsx:67`. Nhánh 'window' (thẻ màn hình, `sm:max-w-[50%]` + CardMedia mặc định) và 'photo' không đổi một ký tự nào. `ProductStrip` (trang chủ) chỉ import `ListingCtaCard`, không bị ảnh hưởng.
- Mobile (<sm): các class gốc của khung điện thoại (`w-[50%] max-w-[200px] -mb-24 mt-2 mx-auto`) giữ nguyên, nên mobile giữ bố cục cũ.

## Verify commands + result
| Command | Result |
|---|---|
| `npm run typecheck` (reviewer tự chạy) | PASS |
| `npm run lint` (reviewer tự chạy) | PASS: 0 lỗi, 1 cảnh báo có sẵn ở `src/components/mdx/index.tsx:26` (ngoài diff) |
| `npm run build` | PASS (primary chạy; không chạy lại theo brief) |
| aislop | skip: chưa cài, diff chỉ đổi chuỗi class |
| oxlint | skip: chưa cấu hình oxlint |
| ocr | skip: chưa cài ocr |
| Repro bằng trình duyệt | primary đo bounding rect sau khi xoay: khoảng hở chữ↔điện thoại dương (27–50px) ở 640/820/1024/1280/1730px; các thẻ cùng rộng |

## Findings

### Root cause ↔ fix
- Lưới: `1fr 1fr 0.74fr` → `lg:grid-cols-3`, cột đều nhau. Đúng root cause #1 (sản phẩm thứ 3 rơi vào cột hẹp).
- Chồng lấn: trước đây 64% + 37% + 5% = 106%. Nay 60% + 32% + 4% = 96%, dư 4% chiều rộng thẻ. Xoay 5° làm bounding box rộng thêm khoảng 0.176·w (w = rộng khung, tỉ lệ 9/18.5), tức mỗi bên khoảng 0.088·w ≈ 2.8% thẻ khi w = 32%. Như vậy mép trái sau khi xoay vẫn còn cách mép cột chữ khoảng 1.2% thẻ. Thêm `sm:p-7` (28px) đệm phải bên trong cột chữ, nên khoảng hở thực tế luôn dương. Khi `max-w-[190px]` chặn (thẻ rộng), khoảng hở còn lớn hơn. Kết quả này khớp số đo 27–50px của primary.
- Hàng chip + nút mũi tên nằm trong cột chữ (60%), nên không còn bị điện thoại che theo phương ngang.

### Logic ctaSpan (ListingExplorer.tsx:62), với lưới 3 cột đều
- md (2 cột): N chẵn → CTA `md:col-span-2` chiếm trọn hàng mới; N lẻ → CTA lấp ô trống. Hợp lý.
- lg (3 cột): CTA luôn chiếm 1 ô. N ≡ 2 (mod 3) → lấp ô cuối. N ≡ 1 → nằm cạnh thẻ cuối, còn 1 ô trống. N ≡ 0 (vd 3 sản phẩm hiện tại) → CTA xuống hàng mới, đứng một mình ở cột 1 và để trống 2 ô. Kết quả này đúng acceptance "lấp ô trống / xuống hàng mới" và không có lỗi chức năng. Biểu thức `N % 2` mới chỉ phản ánh đúng breakpoint md; ở lg nó chỉ tình cờ cho kết quả chấp nhận được.

### MINOR (không chặn PASS)
1. **JSDoc lỗi thời**: `src/components/listing/ListingExplorer.tsx:15` vẫn ghi `3` là "2 thẻ lớn + thẻ CTA hẹp trên 1 hàng". Sau fix không còn cột CTA hẹp, lưới là 3 cột đều. Comment sai dễ khiến người/AI sau này đưa cột hẹp trở lại. Đề xuất sửa thành kiểu "lưới 3 cột đều (lg), 2 cột (md); CTA lấp ô trống hoặc xuống hàng mới".

### NIT / ngoài scope (đề xuất task riêng nếu muốn)
2. Với N % 3 === 0 ở lg, thẻ CTA đứng lẻ một mình ở hàng cuối, trông hơi trống. Có thể cân nhắc thêm biến thể `lg:col-span-3` + `wide` cho trường hợp này. Đây là thẩm mỹ, không thuộc acceptance.
3. `sizes="(min-width: 1024px) 210px, 60vw"` (ListingCard.tsx:25): rộng tối đa nay là 190px, nên 210px vẫn ≥ thực tế, ảnh không bị mờ. Ở dải sm–md, 60vw vẫn tải dư ảnh, nhưng lỗi này có từ trước.

### Surgical diff / AI-readable
- Có đúng 4 thay đổi giá trị class, tất cả truy được về root cause. Không có refactor tiện tay hay logic mới.
- AI-chaos indicators: 1 (comment lỗi thời, mục 1), dưới ngưỡng 3.

### Responsive gate (diff đụng UI)
- 375 (mobile): class gốc không đổi, khung điện thoại vẫn nằm dưới chữ. Đạt.
- 768 (md, 2 cột) và 1280 (lg, 3 cột đều): primary đo 820/1024/1280/1730, khoảng hở dương. Đạt.
- Phép tính hình học ở trên xác nhận độc lập rằng khoảng hở dương với mọi bề rộng thẻ ≥ sm.

### AI-friendly web gate
N/A: không đổi route, metadata, robots hay sitemap.

## Verdict
**PASS**: đáp ứng cả 4 acceptance. Mục 1 (JSDoc lỗi thời) là MINOR; nên sửa luôn trong task này trước khi commit, nhưng không bắt buộc để PASS.
