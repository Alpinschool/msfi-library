# کتابخانه دیجیتال فدراسیون کوهنوردی و صعودهای ورزشی جمهوری اسلامی ایران

# MSFI Digital Library Mirror

## فارسی

این مخزن رونوشتی از فایل‌های [کتابخانه دیجیتال فدراسیون کوهنوردی و صعودهای ورزشی](https://msfi.ir/DigitalLibrary) است که با اجازهٔ فدراسیون، بنا بر اعلام مالک سایت (کاوه رضایی)، برای دسترسی پایدار بازنشر شده‌اند.

- منبع اصلی: [https://msfi.ir/DigitalLibrary](https://msfi.ir/DigitalLibrary)
- فایل‌ها متعلق به فدراسیون کوهنوردی و صعودهای ورزشی هستند.
- هیچ مجوز (لایسنس) آزاد یا اختصاصی در این مخزن ادعا یا اختراع نشده است؛ بازنشر صرفاً با اجازهٔ اعلام‌شده انجام شده است.
- فهرست کامل فراداده در `manifest.json` و `manifest.csv` آمده است.
- برخی فایل‌های فهرست‌شده در مبدأ در زمان آینه‌سازی در دسترس نبودند (HTTP 404) و در مانیفست با وضعیت `unavailable at origin` ثبت شده‌اند.

## English

This repository hosts a mirror of files from the [Iranian Mountaineering & Sport Climbing Federation digital library](https://msfi.ir/DigitalLibrary), republished with the federation’s permission as stated by the site owner (Kaveh Rezaei).

- Canonical source: [https://msfi.ir/DigitalLibrary](https://msfi.ir/DigitalLibrary)
- The files belong to the Iranian Mountaineering & Sport Climbing Federation (MSFI).
- No license is claimed or invented in this repository; republication is solely under the stated permission.
- Full metadata is in `manifest.json` and `manifest.csv`.
- Files that returned HTTP 404 at the origin at mirror time are listed with availability `unavailable at origin` and are not hosted here.

## Layout

- `files/<category-slug>/<readable-ascii-name>-<id>.<ext>` — hosted binaries (stable `id` from the original `file.msfi.ir` filename)
- `manifest.json` / `manifest.csv` — title, category, original URL, hosted path, type, size, sha256, availability
- `.nojekyll` — serve all paths as-is on GitHub Pages

## GitHub Pages

When Pages is enabled from the `main` branch root, files are served under:

`https://alpinschool.github.io/msfi-library/`

Example: `https://alpinschool.github.io/msfi-library/files/...`
