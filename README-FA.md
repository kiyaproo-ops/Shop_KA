# ویترین + Backendless (مناسب GitHub Pages)

این نسخه فروشگاه و پنل مدیریت را با Backendless متصل می‌کند. فایل‌ها:
- `index.html` فروشگاه
- `admin/index.html` پنل مدیریت
- `config.js` اطلاعات اتصال عمومی Backendless

## فقط یک‌بار Backendless را بساز
1. وارد https://backendless.com شوید و یک App بسازید.
2. از Manage → App Settings مقدار **Application ID** و **JavaScript API Key** را بردارید. کلیدهای Secret/REST/Server-side را در سایت نگذارید.
3. در Backendless → Users یک کاربر برای خودتان ایجاد کنید.
4. در بخش Roles یک نقش به نام `StoreAdmin` بسازید و آن را فقط به کاربر مدیر اختصاص دهید.
5. در Data، جدول‌های `Products` و `Orders` را ایجاد کنید یا اجازه دهید با اولین ذخیره‌سازی ایجاد شوند. ستون‌های هر جدول به‌صورت خودکار از فیلدهای برنامه ساخته می‌شوند.
6. در Data → Permissions تنظیم کنید:
   - Products: Find برای `Anyone`; Create, Update, Delete فقط برای `StoreAdmin`.
   - Orders: Create برای `Anyone`; Find و Update فقط برای `StoreAdmin`.
   - مطمئن شوید مجوزهای عمومی Create/Update/Delete در Products خاموش هستند.
7. در Files، پوشه `products` را برای خواندن عمومی مجاز کنید و آپلود/حذف را فقط برای `StoreAdmin` قرار دهید.
8. برای منطقه EU، برنامه از endpoint اروپا استفاده می‌کند. اگر اپ شما در منطقه آمریکا ساخته شده، گزینه US را انتخاب کنید.

## اتصال در ساده‌ترین حالت
1. در GitHub Pages، آپلود کن تمام فایل‌ها و پوشه‌ها را در ریشه repository.
2. آدرس `/admin/` را باز کن و از تب «اتصال Backendless» Application ID و JavaScript API Key را وارد کن.
3. «ساخت فایل اتصال» را بزن و `config.js` را دانلود کن.
4. فایل `config.js` دانلودشده را در ریشه repository در GitHub جایگزین فایل قبلی کن (commit).
5. صفحه فروشگاه و پنل را تازه‌سازی کن. حالا با ایمیل و رمز کاربر مدیر وارد شو.

## آدرس‌ها
- فروشگاه: `https://USERNAME.github.io/REPOSITORY/`
- پنل: `https://USERNAME.github.io/REPOSITORY/admin/`

## نکته‌های مهم
- GitHub Pages فقط فایل‌های سایت را میزبانی می‌کند؛ Backendless داده و تصاویر را نگه می‌دارد.
- `Application ID` و `JavaScript API Key` برای استفاده در برنامه مرورگر هستند؛ هرگز رمز حساب یا کلید Secret را وارد نکن.
- ثبت سفارش فعلاً پرداخت در محل/ثبت سفارش است؛ درگاه پرداخت آنلاین وصل نشده.
- پیش از استفاده واقعی، مجوزهای امنیتی جدول‌ها و فایل‌ها را دقیق تنظیم و با یک حساب غیرمدیر آزمایش کن.
- مستندات رسمی: https://backendless.com/docs/js/setup.html
