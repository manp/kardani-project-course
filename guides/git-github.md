# آموزش گیت و GitHub — راهنمای پروژهٔ کاردانی

> این راهنما برای دانشجویان پروژهٔ کاردانی است تا بتوانند مخزن پروژهٔ خود را بسازند، با گیت کار کنند و مستندات را مدیریت کنند.

## ۱. گیت چیست و چرا لازم است؟

**گیت** یک سیستم کنترل نسخه است که تغییرات فایل‌های شما را در طول زمان ثبت می‌کند:

| مزیت | توضیح |
|---|---|
| تاریخچه | همهٔ تغییرات با توضیح ثبت می‌شود؛ می‌توانید به هر نقطه برگردید |
| امنیت | نسخه‌ای از پروژه روی GitHub نگه داشته می‌شود (پشتیبان) |
| همکاری | چند نفر می‌توانند هم‌زمان روی پروژه کار کنند |
| حرفه‌ای | GitHub رزومهٔ شما و معیار داوری پروژه است |

**رپازیتوری (Repository)** همان پوشهٔ پروژه به‌همراه تاریخچهٔ کامل تغییرات است. گیت تاریخچه را در پوشهٔ مخفی `.git/` نگه می‌دارد.

سه ناحیه همیشه در ذهن داشته باشید:

```mermaid
flowchart LR
    W[Working Directory<br/>فایل‌هایی که ویرایش می‌کنید] -->|git add| S[Staging Area<br/>آماده‌سازی تغییرات]
    S -->|git commit| R[Repository<br/>ثبت در تاریخچه]
    R -->|git push| RG[GitHub<br/>راه دور]
    RG -->|git pull| W
```

## ۲. نصب و تنظیم اولیه

لینوکس:
```bash
sudo apt update && sudo apt install -y git
```
ویندوز: از https://git-scm.com/download/win و سپس از **Git Bash** استفاده کنید.
macOS:
```bash
brew install git
```

تنظیم هویت (یک‌بار):
```bash
git config --global user.name 'Your Name'
git config --global user.email 'your-email@example.com'
```
> ایمیل باید همان ایمیلی باشد که در GitHub ثبت می‌کنید.

## ۳. ساخت حساب GitHub و تنظیمات اولیه

1. به https://github.com بروید و Sign up بزنید.
2. نام کاربری کوتاه و خوانا انتخاب کنید (مثلاً `zahra-mohammadi`).
3. تنظیمات پیشنهادی:
   - **Keep my email addresses private** را فعال کنید و ایمیل `users.noreply.github.com` را در گیت تنظیم کنید.
   - **Two-factor authentication (2FA)** را فعال کنید (الزامی).
   - در **Settings ← SSH and GPG keys** کلید SSH را اضافه کنید.

### اتصال امن با SSH (پیشنهادی)
```bash
ls -la ~/.ssh                # بررسی کلید
ssh-keygen -t ed25519 -C 'your-email@example.com'   # ساخت کلید
cat ~/.ssh/id_ed25519.pub    # نمایش کلید عمومی برای کپی
```
سپس کلید را در GitHub (Settings ← SSH and GPG keys ← New SSH key) اضافه کنید و تست کنید:
```bash
ssh -T git@github.com
```

## ۴. ساخت رپازیتوری روی GitHub

1. روی علامت **+** (بالا سمت راست) → **New repository**.
2. نام مخزن را وارد کنید (مثلاً `kardani-library-system`).
3. توضیح کوتاه بنویسید، **Public** را انتخاب کنید و دکمهٔ سبز **Create repository** را بزنید.

## ۵. چرخهٔ کاری روزانه

| دستور | کار |
|---|---|
| `git status` | وضعیت فایل‌های تغییرکرده |
| `git add .` | آماده‌سازی همهٔ تغییرات |
| `git commit -m 'پیام'` | ثبت تغییرات |
| `git push` | ارسال به GitHub |
| `git pull` | دریافت آخرین تغییرات از GitHub |

## ۶. شاخه‌ها (Branch) و درخواست Pull Request

- هر کار جدید را در یک شاخه انجام دهید:
```bash
git checkout -b feature/new-chapter
# ... تغییرات ...
git add . && git commit -m 'add: فصل جدید اضافه شد'
git push -u origin feature/new-chapter
```
- سپس در GitHub روی **Compare & pull request** کلیک کنید، توضیح بدهید و PR را ایجاد کنید.
- ادغام در شاخهٔ اصلی با **Merge pull request** انجام می‌شود.

## ۷. پیام commit خوب

- کوتاه و توصیفی (حداکثر ~۷۰ حرف)
- با فعل شروع شود: `add:`، `fix:`، `update:`، `docs:`، `remove:`
- مثال خوب: `docs: README به‌روزرسانی شد`
- مثال بد: `changes`، `aaaa`

## ۸. تمرین پیشنهادی

1. یک رپازیتوری عمومی به نام `kardani-test-repo` بسازید.
2. آن را کلون کنید، یک فایل README و یک پوشهٔ `docs/` بسازید.
3. تغییرات را commit و push کنید.
4. یک شاخه بسازید، در آن تغییر بدهید و با Pull Request ادغام کنید.

## ۹. منابع بیشتر

- [برگهٔ تقلب گیت](git-cheatsheet.md)
- [آموزش کامل Markdown](markdown-guide.md)
- [ساختار استاندارد رپازیتوری](../structure/repository-structure.md)
