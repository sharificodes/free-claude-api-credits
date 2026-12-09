# ⚡ اعتبار رایگان CodeCraft API — شروع کدنویسی با ۳۳ مدل هوش مصنوعی (سازگار با OpenAI)

> 🇬🇧 English version: [README.md](README.md)

[![دریافت اعتبار رایگان](https://img.shields.io/badge/🎁_دریافت_اعتبار_رایگان-ثبت_نام_کن-00C853?style=for-the-badge)](https://codecraftapi.com/?ref=CCP6VTKH)

> یک endpoint سازگار با OpenAI برای Claude، GPT، Gemini، DeepSeek و ۲۹ مدل دیگر — با تعرفه رایگان ۰.۵M توکن در ماه، بدون نیاز به کارت.

## شروع سریع

👉 **[ثبت‌نام در CodeCraft API و دریافت تعرفه رایگان](https://codecraftapi.com/?ref=CCP6VTKH)**  
*(این یک لینک Referral است — استفاده از آن از این پروژه پشتیبانی می‌کند. شرایط Referral تابع سیاست رسمی CodeCraft API است.)*

- **Base URL:** `https://www.codecraftapi.com/v1`
- **API Key:** `cc_your_key_here` (با `cc_` شروع می‌شود)
- **تعرفه رایگان:** ۰.۵M توکن/ماه، بدون کارت

## 🔍 این ریپو درباره چیست؟

این ریپو دو gateway سازگار با OpenAI برای AI coding را پوشش می‌دهد:

1. **CodeCraft API** — ۳۳ مدل، تعرفه رایگان ۰.۵M توکن/ماه. ثبت‌نام: https://codecraftapi.com/?ref=CCP6VTKH
2. **Agent Router** — Claude 3.5 Sonnet، GPT-4o، DeepSeek، Gemini با اعتبار رایگان اولیه. ثبت‌نام: https://agentrouter.org/register?aff=mNp4

هر دو یک endpoint `/v1` یکپارچه دارند و با Kilo Code، Cursor، Cline، Claude Code، Continue، Aider کار می‌کنند.

CodeCraft API یک gateway سازگار با OpenAI است که ۳۳ مدل را از طریق یک endpoint واحد ارائه می‌دهد. از streaming (SSE)، tool/function calling، vision input، reasoning models و embeddings پشتیبانی می‌کند. ابزارهای تأییدشده: Kilo Code، Cline، Cursor، opencode، Claude Code، Continue، Aider.

## تعرفه رایگان و Referral

- پلن رایگان: **۰.۵M توکن/ماه**، ۱۰۰ RPM، ۱۰۰K TPM — بدون کارت.
- پلن‌های پولی از $3.50/ماه (۱۰۰M توکن).
- لینک Referral: https://codecraftapi.com/?ref=CCP6VTKH — پاداش‌های Referral (در صورت وجود) تابع سیاست رسمی CodeCraft API است که ممکن است تغییر کند. این ریپو ادعای تضمین‌شده‌ای درباره میزان پاداش ندارد.

## مدل‌های پشتیبانی‌شده

۳۳ مدل شامل Claude Fable 5، DeepSeek-V4، GPT-5.6 Luna، Qwen، Gemma و بیشتر. لیست کامل: https://www.codecraftapi.com/models. قابلیت‌ها: reasoning، vision، tools، streaming، JSON mode، web search. فیلتر از طریق `GET /v1/models`.

## شروع سریع ۶۰ ثانیه‌ای

1. ثبت‌نام: https://codecraftapi.com/?ref=CCP6VTKH
2. داشبورد → API Keys → Create Key (یک‌بار نمایش داده می‌شود، با `cc_` شروع می‌شود)
3. استفاده از base URL `https://www.codecraftapi.com/v1`

```bash
curl https://www.codecraftapi.com/v1/chat/completions \
  -H "Authorization: Bearer cc_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-4.8","messages":[{"role":"user","content":"Hello!"}]}'
```

## نمونه کد

نمونه‌های Python، JavaScript/TypeScript و C#/.NET در پوشه [`docs/`](docs/) قرار دارند.

## تنظیم ابزارهای کدنویسی

provider را "OpenAI Compatible"، base URL را `https://www.codecraftapi.com/v1`، API key را `cc_...` و model ID را از `/v1/models` تنظیم کنید. تأییدشده: Kilo Code، Cline، Cursor، opencode، Claude Code، Continue، Aider.

## سؤالات متداول

به [FAQ.md](FAQ.md) مراجعه کنید.

## رفع اشکال

- 401: کلید گمشده/نامعتبر/لغوشده.
- 402: تمام شدن موجودی و تعرفه.
- 403 insufficient_scope: کلید فاقد scope (models:read را نگه دارید).
- 404 model_not_found: شناسه مدل اشتباه.
- 429: محدودیت نرخ؛ `Retry-After` را بررسی کنید.

## 🔀 گزینه جایگزین: Agent Router

Agent Router دسترسی سازگار با OpenAI به Claude 3.5 Sonnet، Claude 3 Opus، GPT-4o، DeepSeek و موارد دیگر با اعتبار رایگان اولیه فراهم می‌کند.

- ثبت‌نام: https://agentrouter.org/register?aff=mNp4
- Base URL: `https://agentrouter.org/v1`
- API Key: `sk-your_token_here`
- مدل‌ها: `claude-3-5-sonnet-20241022`, `gpt-4o`, `deepseek-chat`, `gemini-1.5-pro` و …

```bash
curl https://agentrouter.org/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your_token_here" \
  -d '{"model":"claude-3-5-sonnet-20241022","messages":[{"role":"user","content":"Hello"}]}'
```

> لینک Referral — شرایط تابع سیاست Agent Router.

## سلب مسئولیت

این یک منبع غیررسمی جامعه است. وابسته به CodeCraft API نیست. تمام ادعاها درباره ویژگی‌ها، قیمت، مدل‌ها و محدودیت‌ها بر اساس مستندات رسمی codecraftapi.com است و ممکن است تغییر کند. لینک Referral توسط نگهدارنده ارائه شده؛ شرایط Referral تابع سیاست CodeCraft API است. هیچ API Key یا Secret در این ریپازیتوری ذخیره نشده است.

---

### ⭐ پشتیبانی

اگر کمک‌کننده بود، لطفاً به ریپو Star بدهید.

**لینک Referral:** https://codecraftapi.com/?ref=CCP6VTKH
