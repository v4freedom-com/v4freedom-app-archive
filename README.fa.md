# v4freedom

اپلیکیشن رایگان و چندپلتفرمی برای دسترسی امن و خصوصی به اینترنت. از سرورهای رایگان استفاده کن، پرمیوم بگیر یا سرورهای خودت را بیاور: Xray و sing-box با بیش از ۲۵ پروتکل، روی اندروید، iOS، macOS، ویندوز و لینوکس.

🌐 **وب‌سایت**: [v4freedom.com](https://v4freedom.com/fa/) · 🇬🇧 [English](README.md)

<!-- whats-new:start -->
## تازه‌های نسخهٔ v4.4.3

- **VPN فایرفاکس**: صفحهٔ جزئیات هر حساب مصرف داده‌اش را نشان می‌دهد و سهمیهٔ باقی‌مانده همان‌طور نمایش داده می‌شود که فایرفاکس نشان می‌دهد.
- **VPN فایرفاکس**: اگر شبکه برای پراکسی گواهی جعلی نشان بدهد یا مسیر مستقیم را ببندد، اپ خودش به WARP می‌رود.
- **اندروید**: VPN با عوض شدن شبکه (وای‌فای و دیتای موبایل) سریع‌تر هماهنگ می‌شود.
- **Psiphon** در شبکه‌های کند زمان بیشتری برای اتصال دارد.
- دکمه‌های ورود حتی وقتی گزینه‌های ورود بارگذاری نشوند در دسترس می‌مانند.
- در دسکتاپ، کاربرانی که دورهٔ آزمایشی رایگانشان تمام شده به اپ موبایل راهنمایی می‌شوند.

همهٔ نسخه‌ها و یادداشت‌هایشان: [Releases](https://github.com/v4freedom-com/v4freedom-app-archive/releases)
<!-- whats-new:end -->

## دانلود

### فروشگاه‌های رسمی (پیشنهادی)

- **گوگل پلی**: [اندروید](https://play.google.com/store/apps/details?id=com.cilix.v4freedom)
- **اپ استور**: [آیفون، آیپد و مک](https://apps.apple.com/app/v4freedom/id6748381720)
- **مایکروسافت استور**: [ویندوز](https://apps.microsoft.com/detail/9n39w0chlgb9)
- **اسنپ استور**: [لینوکس](https://snapcraft.io/v4freedom)

### دانلود مستقیم (آخرین نسخه)

این لینک‌ها همیشه به جدیدترین نسخه اشاره می‌کنند:

- **اندروید**: [v4freedom.apk](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.apk)
- **مک**: [v4freedom.dmg](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.dmg) یا [v4freedom.pkg](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.pkg)
- **ویندوز**: [v4freedom.exe](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.exe) (بدون نصب) یا [v4freedom.msix](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom.msix) (نصب‌کننده)
- **لینوکس**: [deb](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_amd64.deb)، [rpm](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_x86_64.rpm) یا [AppImage](https://github.com/v4freedom-com/v4freedom-app-archive/releases/latest/download/v4freedom_x86_64.AppImage)

نسخه‌های قبلی در صفحهٔ [Releases](https://github.com/v4freedom-com/v4freedom-app-archive/releases) هستند. فایل‌های هر نسخه در مسیر `releases/download/vX.Y.Z/<file>` قرار دارند.

### بررسی فایل دانلودشده

هر نسخه یک فایل `checksums.txt` دارد که برای هر نسخه در همین مخزن هم ثبت می‌شود. آن را با فایل خودت مقایسه کن:

```bash
shasum -a 256 v4freedom.apk          # macOS / Linux
certutil -hashfile v4freedom.exe SHA256   # Windows
```

## نصب

**اندروید**: فایل `v4freedom.apk` را باز کن و وقتی پرسید، نصب از این منبع را مجاز کن.

**مک**: فایل `v4freedom.dmg` را باز کن و v4freedom را به Applications بکش، یا `v4freedom.pkg` را اجرا کن.

**ویندوز**: فایل `v4freedom.exe` را مستقیم اجرا کن (بدون نصب)، یا با دوبار کلیک روی `v4freedom.msix` نصبش کن.

**لینوکس**:

```bash
sudo apt install ./v4freedom_amd64.deb          # Debian / Ubuntu
sudo dnf install ./v4freedom_x86_64.rpm         # Fedora / RHEL
chmod +x v4freedom_x86_64.AppImage && ./v4freedom_x86_64.AppImage   # any distribution
```

## حداقل سیستم مورد نیاز

- **اندروید** ۶٫۰ یا جدیدتر
- **iOS / iPadOS** ۱۵٫۵ یا جدیدتر
- **macOS** ۱۵٫۰ یا جدیدتر
- **ویندوز** ۱۰ یا جدیدتر
- **لینوکس** ۶۴ بیتی با glibc ۲٫۱۷ یا جدیدتر

## ایجنت‌های هوش مصنوعی (MCP)

با کانکتور MCP به Claude، Cursor و بقیهٔ ایجنت‌های هوش مصنوعی از پلن v4freedom خودت IP بده: `npx -y @v4freedom/mcp login`. راه‌اندازی و مثال‌ها: [v4freedom.com/fa/agents](https://v4freedom.com/fa/agents). فایل‌های آن در releaseهای `mcp-v*` هستند.

## ترجمه‌ها

پوشهٔ `arb/` متن‌های اپ را دارد، برای هر زبان یک فایل (`arb/app_en.arb`، `arb/app_fa.arb` و بقیه)، و با هر نسخه به‌روز می‌شود. برای اصلاح ترجمه یا اضافه کردن زبان جدید، فایل `app_*.arb` همان زبان را ویرایش یا اضافه کن و یک pull request باز کن یا آن را برای ما بفرست.

## پشتیبانی و شبکه‌های اجتماعی

- پشتیبانی: [ربات تلگرام @v4freedombot](https://t.me/v4freedombot) · [support@v4f.info](mailto:support@v4f.info) · [صفحهٔ تماس](https://v4freedom.com/fa/contact)
- تلگرام: [t.me/v4freedomvpn](https://t.me/v4freedomvpn)
- اینستاگرام: [instagram.com/v4freedom](https://www.instagram.com/v4freedom)
- یوتیوب: [@v4freedomvpn](https://www.youtube.com/@v4freedomvpn)
- ایکس: [@v4freedomvpn](https://x.com/v4freedomvpn)

## نکتهٔ امنیتی

v4freedom را فقط از فروشگاه‌های رسمی، releaseهای همین مخزن یا [v4freedom.com](https://v4freedom.com/fa/) دانلود کن. checksum فایل را بررسی کن و اپ را به‌روز نگه دار.
