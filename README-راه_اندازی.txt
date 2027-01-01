# Paqet Tunnel Custom — alpha.21 pinned

## رفتار این نسخه
- نسخه Paqet ثابت `v1.0.0-alpha.21` است و نسخه جدیدتر خودکار انتخاب نمی‌شود.
- باینری فقط از Release مخزن `SinaHadi/paqet-tunnel-custom` دریافت می‌شود.
- اسکریپت فقط از شاخه `main` همین مخزن به‌روزرسانی می‌شود.
- KCP پیش‌فرض `normal` و پنجره‌های دو سمت 1024/1024 است.
- PCAP sockbuf در هر دو سمت 1 MiB است؛ sysctl، بافرهای سیستم‌عامل، NIC ring/offload و qdisc خودکار تغییر نمی‌کنند.
- کلید سمت Client باید دقیقاً کلید سمت Server باشد؛ کلید خالی یا تولید کلید مستقل در Client مجاز نیست.
- ساختار رمزنگاری alpha.21 حفظ شده: `block` و `key` زیر `transport.kcp` هستند.

## اقدام لازم در GitHub قبل از نصب
صفحه مخزن فعلی عمومی است اما Releases آن خالی است. باید یک‌بار Release بسازی:

1. در `SinaHadi/paqet-tunnel-custom` یک Release با tag دقیق `v1.0.0-alpha.21` بساز.
2. آرشیو رسمی Paqet نسخه alpha.21 را به همان Release اضافه کن. برای VPSهای x86_64/amd64 نام asset باید دقیقاً این باشد:

   `paqet-linux-amd64-v1.0.0-alpha.21.tar.gz`

3. داخل آرشیو، فایل اجرایی با نام `paqet` باشد (در ریشه یا یک پوشه داخلی).
4. در صورت نیاز معماری‌های دیگر، این نام‌ها را نیز بارگذاری کن:
   - `paqet-linux-arm64-v1.0.0-alpha.21.tar.gz`
   - `paqet-linux-armv7-v1.0.0-alpha.21.tar.gz`
   - `paqet-linux-i686-v1.0.0-alpha.21.tar.gz`

این اسکریپت هیچ fallbackی به upstream ندارد. تا وقتی Release و asset در مخزن خودت بارگذاری نشده، دانلود هسته عمداً fail می‌شود.

## انتشار اسکریپت
فایل `deploy-tunnel.sh` را در ریشه شاخه `main` مخزن قرار بده و Commit کن. مسیر raw مورد استفاده:

`https://raw.githubusercontent.com/SinaHadi/paqet-tunnel-custom/main/deploy-tunnel.sh`

## نصب
پس از ثبت فایل و ساخت Release:

```bash
curl -fsSL https://raw.githubusercontent.com/SinaHadi/paqet-tunnel-custom/main/deploy-tunnel.sh -o deploy-tunnel.sh
chmod 700 deploy-tunnel.sh
sudo ./deploy-tunnel.sh
```

به‌روزرسانی اسکریپت از GitHub خودت:

```bash
sudo ./deploy-tunnel.sh --update-script
```

نصب مجدد هسته ثابت alpha.21 از Release خودت:

```bash
sudo ./deploy-tunnel.sh --update-core
```

`--update-core` سرویس‌های فعال Paqet را پس از جایگزینی باینری Restart می‌کند؛ فقط وقتی هر دو سمت برای alpha.21 هماهنگ‌اند اجرا کن.

## تست
```bash
bash -n deploy-tunnel.sh
./deploy-tunnel.sh --help
```

تست syntax و کنترل ایستای فایل انجام شده؛ اجرای واقعی روی VPS و تست end-to-end انجام نشده است. ابتدا روی VPS آزمایشی بررسی کن.
