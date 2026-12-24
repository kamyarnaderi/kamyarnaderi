<div dir="rtl" lang="fa">

# کامیار نادری

[English](https://github.com/kamyarnaderi)

برای فرَپه و ERPNext ابزارهای متن‌باز می‌سازم و با آزمایش‌های تعاملی، مفاهیم تصویربرداری پزشکی را توضیح می‌دهم.

به مسئله‌هایی علاقه دارم که در نگاه اول به چشم نمی‌آیند. برای مثال، مبلغ دو ساعت کار با نرخ ساعتی ۵۰ یورو با مبلغ یک ساعت کار با نرخ ۱۰۰ یورو برابر است. اگر پس از تأیید صورتحساب، تعداد ساعت و نرخ هر دو تغییر کنند، آیا تأیید قبلی هنوز معتبر است؟ همین پرسش انگیزهٔ ساخت ابزار بازبینی صورتحساب شد.

## آزمایش بازسازی تصویر

[![بازسازی یک جسم ساختگی از ۶، ۶۰ و ۱۸۰ نما. با افزایش تعداد نماها خطای بازسازی کمتر می‌شود.](https://raw.githubusercontent.com/kamyarnaderi/kamyarnaderi/main/assets/ct-views.png)](https://github.com/kamyarnaderi/ct-projection-lab/blob/main/docs/fa.md)

در [آزمایشگاه سی‌تی](https://github.com/kamyarnaderi/ct-projection-lab/blob/main/docs/fa.md) تعداد نماها را زیاد کنید و به رگه‌های اطراف دایره‌های کوچک دقت کنید. سپس فیلتر را خاموش کنید و ببینید لبه‌ها چطور تغییر می‌کنند. برای شروع، [نسخهٔ آفلاین](https://github.com/kamyarnaderi/ct-projection-lab/releases/latest/download/ct-projection-lab.html) را در مرورگر باز کنید و «فارسی» را بزنید.

## ابزارهای فرَپه و ERPNext

- [بازبینی صورتحساب](https://github.com/kamyarnaderi/erpnext-invoice-review/blob/main/docs/fa.md) تغییرات هر فیلد را از زمان بازبینی تا ثبت نهایی نشان می‌دهد، حتی اگر مبلغ کل ثابت بماند.
- [گارانتی تجهیزات](https://github.com/kamyarnaderi/erpnext-equipment-warranty/blob/main/docs/fa.md) با توجه به تاریخ اعلام مشکل و اطلاعات شمارهٔ سریال، مسیر رسیدگی به درخواست را پیشنهاد می‌دهد و موارد مبهم را برای بررسی مشخص می‌کند.
- [بررسی ارجاع به تصاویر](https://github.com/kamyarnaderi/frappe-imaging-refs/blob/main/docs/fa.md) پیش از ثبت گزارش آزمایشی، شناسه‌های مطالعه، سری و نمونهٔ DICOM و شمارهٔ فریم را بررسی می‌کند.
- [چاپ فارسی](https://github.com/kamyarnaderi/frappe-persian-print/blob/main/docs/fa.md) صورتحساب دوزبانه با ارقام فارسی تولید می‌کند و ترتیب شناسه‌ها را در متن راست‌به‌چپ حفظ می‌کند.

## مشارکت در توسعهٔ فرَپه و ERPNext

هر دو خطا را در محیط آزمایشی بازتولید کردم. برای هر کدام، اصلاح پیشنهادی و آزمون‌هایی برای جلوگیری از تکرار خطا در مخزن خودم منتشر کرده‌ام.

- [گزارش شمارهٔ ۵۰۰۰۱ فرَپه](https://github.com/frappe/frappe/issues/50001) دربارهٔ نمایش نادرست مبالغ بسیار کوچک و بزرگ است. [اصلاح پیشنهادی و آزمون‌ها](https://github.com/kamyarnaderi/frappe/commit/00adfd556c4e822ae4e27bf029e03e5e26a94391)
- [گزارش شمارهٔ ۷۲۹۵۵ در ERPNext](https://github.com/frappe/erpnext/issues/72955) به باقی ماندن وضعیت «تحت گارانتی» پس از حذف آخرین تاریخ انقضا می‌پردازد. [اصلاح پیشنهادی و آزمون‌ها](https://github.com/kamyarnaderi/erpnext/commit/9801e28b015b44be76083820d21f55007134ee4a)

از گزارش خطا به فارسی یا انگلیسی استقبال می‌کنم. لطفاً فقط از داده‌های ساختگی استفاده کنید. هر دو پروژهٔ تصویربرداری برای آموزش طراحی شده‌اند.

</div>
