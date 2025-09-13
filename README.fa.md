<div dir="rtl" align="center">

# حذف TR-069 و بازیابی اینترنت — FiberHome AN5506-04-F (RP2609)

![Device](https://img.shields.io/badge/Device-FiberHome%20AN5506--04--F-blue)
![FS](https://img.shields.io/badge/FS-JFFS2-informational)
![Status](https://img.shields.io/badge/Status-Working-success)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

> **چرا این مخزن؟**  
> آی‌اس‌پی با **TR-069** پیکربندی اشتباه پوش کرد؛ اینترنت قطع شد ولی VoIP کار می‌کرد.  
> از پارتیشن‌ها بکاپ گرفتم، `app_extend` را از JFFS2 خارج کردم، فایل‌های `/tr069/bin` را صفر بایت کردم، دوباره بسته‌بندی و فلش کردم و با برگرداندن اطلاعات، مودم درست شد.

---

## خلاصهٔ سریع

- دسترسی روت از طریق تلنت
- بکاپ کامل همهٔ MTDها روی فلش USB
- در لینوکس: بازکردن JFFS2 (`app_extend` و `app_extend_update`)، صفر کردن فایل‌های `/tr069/bin`
- ساخت مجدد با `mkfs.jffs2` و `sumtool`، فلش و ریبوت
- برگرداندن اطلاعات WAN/VoIP؛ اینترنت برمی‌گردد و TR-069 حذف می‌شود

---

## مشخصات دستگاه

| فیلد              | مقدار             |
|-------------------|-------------------|
| مدل               | AN5506-04-F       |
| نسخهٔ سخت‌افزار   | WKF2.134.285F4G   |
| نسخهٔ نرم‌افزار   | RP2609            |
| توضیح             | GPON              |

> **هشدار قانونی و فنی**  
> احتمال بریک شدن وجود دارد. پشتیبانی آی‌اس‌پی ممکن است از کار بیفتد. فقط روی سخت‌افزار خودتان و با رعایت قوانین انجام دهید.

---

## پیش‌نیازها

**روی مودم (دستگاه):**
- دسترسی تلنت (پورت‌های 23 و 26 طبق مراحل)
- فلش USB با فرمت FAT

**روی کامپیوتر (اوبونتو):**
```bash
sudo apt update
sudo apt install -y python3-venv python3-full build-essential      liblzma5 xz-utils liblzo2-dev mtd-utils
python3 -m venv ~/jffs2-env
source ~/jffs2-env/bin/activate
python -m pip install --upgrade pip setuptools wheel
pip install jefferson
```

---

## مرحله ۱ — دسترسی روت (همان دستورات)

```text
telnet 192.168.1.1 23
gepon
gepon
ddd
shell
tshell
telnet 192.168.1.1 26
root
GEPON
```

---

## مرحله ۲ — مونت USB و بکاپ‌گیری از همهٔ پارتیشن‌ها

روی دستگاه:
```bash
mkdir -p /mnt/usb
mount -t vfat /dev/sda /mnt/usb

# نمایش نقشهٔ پارتیشن‌ها
cat /proc/mtd

for p in /dev/mtd[0-7]; do
    name=$(grep "^${p#/dev/}:" /proc/mtd | awk -F '"' '{print $2}')
    echo "Dumping $name..."
    dd if=$p of=/mnt/usb/${name}.bin bs=1M
done
sync
```

> **نکتهٔ ایمنی**  
> قبل از فلش کردن هرچیز، نام پارتیشن‌ها را با `/proc/mtd` چک کنید. شماره‌ها ممکن است متفاوت باشند.

---

## مرحله ۳ — خارج کردن JFFS2 در لینوکس

```bash
jefferson app_extend.bin ./app_extend
jefferson app_extend_update.bin ./app_extend_update  # اگر وجود دارد
deactivate
```

---

## مرحله ۴ — بی‌اثر کردن فایل‌های TR-069

در هر دو مسیر استخراج‌شده (مثلاً `app_extend` و `app_extend_update`):

```
/tr069/bin/
```

فایل‌ها را **صفر بایت** کنید (نام‌ها دست‌نخورده بماند)، سپس سطح دسترسی/مالکیت:

```bash
# نمونه برای app_extend (روی میزبان اجرا کنید):
find app_extend -type d -iname tr069 -exec bash -lc 'find "$0/bin" -type f -exec sh -c '> "$1"' _ {} \;' {} \;

sudo chown -R 0:0 app_extend
sudo chmod -R 755 app_extend
```

---

## مرحله ۵ — بسته‌بندی مجدد JFFS2

```bash
mkfs.jffs2 -r ./app_extend            -o app_extend.jffs2            -e 0x20000            -b -n

sumtool -e 0x20000         -i app_extend.jffs2         -o app_extend.sum.jffs2 -b

# برای app_extend_update هم تکرار کنید
mkfs.jffs2 -r ./app_extend_update            -o app_extend_update.jffs2            -e 0x20000            -b -n

sumtool -e 0x20000         -i app_extend_update.jffs2         -o app_extend_update.sum.jffs2 -b
```

---

## مرحله ۶ — فلش کردن روی دستگاه

```bash
umount -l /fh/extend || true
umount -l /fh/extend_update || true

mkdir -p /mnt/usb
mount -t vfat /dev/sda /mnt/usb

# هشدار: شمارهٔ mtd را ابتدا با /proc/mtd تأیید کنید
flash_erase /dev/mtd4 0 0
flash_erase /dev/mtd5 0 0

nandwrite -p /dev/mtd4 /mnt/usb/new/app_extend.sum.jffs2
nandwrite -p /dev/mtd5 /mnt/usb/new/app_extend_update.sum.jffs2

reboot
```

بعد از بوت، در صورت نیاز اطلاعات WAN/VoIP را برگردانید.

---

## بررسی حذف TR-069

روی دستگاه:
```bash
ps | grep -i tr069
netstat -tulpn | grep -E '7547|tr069' || echo "No TR-069 listeners"
```

---

## بازیابی

- بکاپ کامل MTDها را دارید. برای بازگشت، همان پارتیشن‌ها را `flash_erase` و بکاپ اصلی را `nandwrite` کنید.  
- اگر دستگاه بوت نشد: حالت بازیابی کارخانه/UART — **خارج از این راهنما** است.

## مجوز

MIT
