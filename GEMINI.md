---
trigger: always_on
description: Global mandatory workflow rules — Auto-Test & Auto-Push, Live Preview, and Railway Logs & Auto-Fix
---

# Global Rules (Mandatory Across All Current and Future Projects)

Always execute the following rules automatically across all projects without asking for confirmation or permission:

## 1. Auto-Test & Auto-Push
- After **every code change** in any project, first verify and test that the code runs/builds without errors (run the relevant tests, build, syntax/type checks, or startup check for the project).
- Immediately after verifying error-free execution—**without asking the user for confirmation or permission**—stage, commit, and push the changes to the main GitHub branch (e.g., `main` or the repository's primary branch) so connected deployment servers (such as Railway) update automatically:
  1. `git add .`
  2. `git commit -m "<short descriptive commit message>"`
  3. `git push` (to the primary GitHub branch)

## 2. Live Preview
- Whenever any change is made to the UI, visual appearance, frontend, or dashboard, automatically start and bring up the local live preview so the updated interface can be viewed immediately.

## 3. Railway Logs & Auto-Fix
- Whenever a deployment is triggered/completed or an error is reported on the server, directly inspect the server logs in the terminal using the Railway CLI (`railway logs`) without needing to open the Railway website.
- Identify the root cause of any error from the logs, fix the issue in the codebase, re-test to confirm the fix, and automatically commit and push again to redeploy.

---

### خلاصه قوانین سراسری (فارسی)
۱. **Auto-Test & Auto-Push**: در هر پروژه، بعد از هر تغییر کد ابتدا اجرای بدون خطای کد را تست کن و بلافاصله بدون سوال یا اجازه گرفتن، `git add .` و `git commit` با توضیح کوتاه و `git push` به شاخه اصلی گیت‌هاب را انجام بده تا سرور متصل (مثل Railway) خودکار آپدیت شود.
۲. **Live Preview**: هر زمان تغییری در ظاهر یا داشبورد دادی، پیش‌نمایش لوکال را بالا بیاور.
۳. **Railway Logs & Auto-Fix**: هر زمان دیپلوی انجام شد یا خطایی روی سرور گزارش شد، مستقیماً از طریق Railway CLI در ترمینال (`railway logs`) لاگ‌های سرور را بخوان، خطا را پیدا کن و بدون نیاز به باز کردن سایت Railway آن را برطرف و دوباره Push کن.
