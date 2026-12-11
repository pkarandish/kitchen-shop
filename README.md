# بوشهر شاپ

نسخه فارسی و واکنش‌گرا با React و Vite.

## انتشار سریع در Netlify
فایل bushehr-netlify.zip را استخراج کنید. پوشه استخراج‌شده که index.html داخل آن است را در https://app.netlify.com/drop رها کنید. نیازی به نصب یا Build نیست.

## توسعه و انتشار از گیت
npm ci
npm run dev
npm run build

تنظیمات Netlify داخل netlify.toml است: دستور npm run build و پوشه dist.

## امکانات
جست‌وجو، فیلتر دسته‌بندی، مرتب‌سازی قیمت، جزئیات محصول، علاقه‌مندی‌ها، سبد خرید و ذخیره در localStorage.

## پیش از فروش واقعی
قیمت‌ها و توضیحات نمونه‌اند. مدیریت موجودی، ثبت سفارش، حساب کاربران، هزینه ارسال، درگاه پرداخت و اطلاعات واقعی تماس باید اضافه شوند. این نسخه هیچ پرداخت یا ثبت سفارش واقعی انجام نمی‌دهد.
تصویر اصلی لاویبل همراه فایل‌ها نبود؛ از تصاویر ارسالی استفاده شده است. فونت فارسی از Google Fonts بارگیری می‌شود و فونت جایگزین سیستم نیز تنظیم شده است.


## انتشار در Cloudflare Pages
در Cloudflare بخش Workers & Pages، یک پروژه Pages با اتصال GitHub بسازید و مخزن pkarandish/kitchen-shop را انتخاب کنید.

- Production branch: main
- Framework preset: Vite (یا React + Vite)
- Root directory: ریشه مخزن (خالی)
- Build command: npm run build
- Build output directory: dist
- Node.js: 22

این پروژه استاتیک است و نیازی به دستور Deploy برای Workers ندارد. بعد از اتصال اولیه و فعال بودن انتشار خودکار، هر push به main نسخه جدید را منتشر می‌کند. درگاه پرداخت و ثبت سفارش واقعی هنوز فعال نیستند.
