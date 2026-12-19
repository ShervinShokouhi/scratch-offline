# مشارکت و مرج تغییرات / Contributing & Merging Changes

---

## فارسی

کپی کردن، فورک کردن و تغییر دادن این پروژه طبق لایسنس [GPL-3.0](LICENSE) کاملاً آزاد است. تنها انتظار این است که بهبودها از طریق Pull Request به **ریپوی اصلی** بازگردانده شوند تا در اختیار همهٔ کاربران قرار بگیرند.

### مراحل ارسال تغییر

1. در بالای همین صفحه روی دکمهٔ **Fork** کلیک کنید.
2. ریپوی خودتان را کلون کنید:
   ```bash
   git clone https://github.com/<نام-کاربری-شما>/scratch-offline.git
   cd scratch-offline
   ```
3. یک شاخهٔ جدید بسازید:
   ```bash
   git checkout -b feature/my-change
   ```
4. فایل `index.html` را ویرایش کنید (کل برنامه در همین یک فایل است).
5. تغییرات را در مرورگر تست کنید — کافی است فایل را مستقیم باز کنید.
6. کامیت و پوش کنید:
   ```bash
   git add index.html
   git commit -m "توضیح کوتاه تغییر"
   git push -u origin feature/my-change
   ```
7. از صفحهٔ ریپوی خودتان روی **Compare & pull request** کلیک کنید و PR را به شاخهٔ `main` ریپوی اصلی بفرستید.
8. پس از بازبینی، تغییرات شما مرج می‌شود و در نسخهٔ اصلی منتشر خواهد شد.

### نکات

- تغییرات را **کوچک و متمرکز** نگه دارید؛ برای هر موضوع جداگانه PR بزنید.
- رابط کاربری را **در هر دو زبان** (فارسی راست‌به‌چپ و انگلیسی چپ‌به‌راست) بررسی کنید.
- اگر متن جدیدی به رابط اضافه می‌کنید، آن را در **هر دو زبان** (بخش `STRINGS` در `index.html`) اضافه کنید.
- باگ‌ها و پیشنهادها را از بخش **Issues** گزارش کنید.

### سیاست مرج

هر نسخهٔ تغییریافته‌ای که توزیع می‌شود باید طبق GPL-3.0 با کد منبع کامل و همان لایسنس منتشر شود. مسیر پیشنهادی و انتظارِ این پروژه آن است که تغییرات به شاخهٔ `main` همین ریپو مرج شود.

---

## English

Copying, forking and modifying this project is completely free under the [GPL-3.0](LICENSE) license. The only expectation is that improvements are sent back to the **main repository** via Pull Requests, so they reach all users.

### How to submit a change

1. Click **Fork** at the top of this page.
2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/scratch-offline.git
   cd scratch-offline
   ```
3. Create a new branch:
   ```bash
   git checkout -b feature/my-change
   ```
4. Edit `index.html` (the whole application lives in this single file).
5. Test your change in a browser — just open the file directly.
6. Commit and push:
   ```bash
   git add index.html
   git commit -m "Short description of the change"
   git push -u origin feature/my-change
   ```
7. Open a **Pull Request** from your fork into the `main` branch of this repository.
8. After review, your change is merged and ships with the main version.

### Guidelines

- Keep changes **small and focused**; one PR per topic.
- Check the UI in **both languages** (Persian RTL and English LTR).
- If you add UI text, add it to **both languages** (the `STRINGS` map inside `index.html`).
- Report bugs and ideas under **Issues**.

### Merge policy

Any distributed modified version must be published under GPL-3.0 with full source code. The expected path in this project is to merge changes back into the `main` branch of this repository.
