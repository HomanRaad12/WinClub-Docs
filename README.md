# 🏆 WinClub - Web3-Ready Football Prediction Platform with AI & Telegram Mini App

<p align="center">
  <a href="#english">English Version</a> • 
  <a href="#persian">نسخه فارسی</a>
</p>

---

<a name="english"></a>
# 🇬🇧 English Version

**WinClub** is a premium, modern Sports Tech and Social Gaming platform. By merging the excitement of football match prediction, the power of Artificial Intelligence (GPT-4 & Gemini), and the seamless accessibility of Telegram Mini Apps (TMA), we have built an engaging ecosystem where sports prediction becomes a data-driven, analytical game.

> **Tagline:** "Predict matches, analyze with AI, compete globally, and climb the leaderboard."

---

## 🚀 Key Features

### 1. 🧠 AI-Powered Match Verdicts (AI Assistant)
Before kickoff, our integration with advanced LLMs (GPT-4 & Gemini) processes head-to-head history, team stats, injured players, and recent form to generate a comprehensive **AI Verdict**. This assists users in making informed, analytical predictions.

### 2. 🎮 Play-to-Earn Gamification (P2E)
A multi-tier economic model where users earn "Coins" for daily attendance, successful predictions, and referring friends. These coins determine their ranking on the global leaderboard, boosting retention and engagement.

### 3. 🏆 Global Leaderboard & Social Status
A competitive ranking system that drives user retention. Top predictors receive badges, higher rank tiers, and bragging rights in the community.

### 4. ⚡ Telegram Mini App (TMA) Integration
Built with Telegram WebApp SDK, eliminating the friction of downloading app store applications. The app loads instantly (< 3 seconds) directly within Telegram.

### 5. 🤖 Comprehensive Operations Automation
* **Automated Match Sync & Question Generation:** System retrieves fixtures from professional football APIs and designs prediction questions.
* **Auto-Settlement:** Immediately after the final whistle, the backend fetches results and distributes coins to winning predictions.
* **Global Notifications & Marketing:** Admin panel to broadcast alerts, updates, and custom notifications to target groups.

---

## 🛠️ Technical Stack

| Layer | Technologies | Key Reasons for Choice |
| :--- | :--- | :--- |
| **Frontend** | Next.js 14, React, Tailwind CSS | High performance, server-side rendering (SSR), and smooth transitions |
| **Backend** | Node.js, Express.js | High-throughput, asynchronous event-driven architecture |
| **Database** | PostgreSQL | Enterprise-grade reliability for transaction history and user balance tracking |
| **Telegram Bot** | Telegraf API | Robust framework for custom Telegram bot features and Mini App linkage |
| **AI Processing** | OpenAI GPT-4 & Google Gemini | Advanced data synthesis and localized football insights generator |

---

## 📂 Project Structure

```
d:/Webapp/
├── backend/                  # Node.js backend
│   ├── bot/                  # Telegram Bot command handlers
│   ├── config/               # Database and Env configurations
│   ├── controllers/          # API Controllers
│   ├── middleware/           # Auth and Rate Limit guards
│   ├── models/               # Sequelize/PostgreSQL DB Models
│   ├── routes/               # API Router endpoints
│   ├── scripts/              # Migration, Seeding, and Cron Scripts
│   ├── services/             # Football APIs, AI, and Notification services
│   ├── tests/                # Core tests (health, API integrations)
│   ├── server.js             # Express application entrypoint
│   └── telegram-bot.js       # Telegram Bot launcher
├── next-app/                 # Next.js frontend
│   ├── src/
│   │   ├── app/              # Localized routing ([locale]/...)
│   │   ├── components/       # High-performance glassmorphic UI components
│   │   ├── hooks/            # Custom React hooks
│   │   └── utils/            # Frontend API client and helpers
│   └── package.json
└── README.md
```

---

## ⚙️ Installation & Configuration

### Prerequisites
* **Node.js** (v18.0.0 or higher)
* **PostgreSQL** (v14 or higher)

### 1. Environment Configuration

Create a `.env` file inside the `backend/` folder based on `backend/.env.example`:

```env
PORT=5000
DATABASE_URL=postgres://user:password@localhost:5432/winclub
JWT_SECRET=your_jwt_secret_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
FOOTBALL_API_KEY=your_football_data_provider_api_key
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### 2. Run the Application

```bash
# 1. Install dependencies for root, backend, and frontend
npm install
cd backend && npm install
cd ../next-app && npm install

# 2. Setup the database tables and schemas
cd ../backend
node scripts/init_tables.js

# 3. Seed initial prompts and configs
node scripts/import-prompts.js

# 4. Start backend & frontend in development mode
# From the root directory:
npm run dev
```

---

<a name="persian"></a>
# 🇮🇷 نسخه فارسی

**WinClub** یک پلتفرم نوین و پیشرو در حوزه فناوری‌های ورزشی (Sports Tech) و بازی‌های اجتماعی (Social Gaming) است. ما با تلفیق هیجان ذاتی فوتبال، قدرت هوش مصنوعی (GPT-4 و Gemini) و دسترسی‌پذیری آسان مینی‌اپلیکیشن‌های تلگرام (TMA)، اکوسیستمی خلق کرده‌ایم که پیش‌بینی مسابقات را از یک حدس ساده به یک فعالیت تحلیلی و دانش‌محور تبدیل می‌کند.

---

## 🚀 قابلیت‌های کلیدی

### ۱. 🧠 تحلیل و پیش‌بینی مسابقات با هوش مصنوعی
سیستم با پردازش داده‌های آماری، تاریخچه تقابل‌ها، مصدومیت‌ها و فرم اخیر تیم‌ها با استفاده از مدل‌های زبانی بزرگ (LLMs)، یک **حکم نهایی (AI Verdict)** صادر می‌کند تا کاربر با تحلیل عمیق‌تری پیش‌بینی خود را ثبت کند.

### ۲. 🎮 گیمیفیکیشن و مدل اقتصادی پاداش‌دهی
کاربران برای فعالیت‌های مختلف خود مانند ورود روزانه، دعوت از دوستان و پیش‌بینی‌های صحیح، سکه دریافت می‌کنند. این سکه‌ها رتبه اعتباری آن‌ها را در جدول جهانی مشخص می‌کنند.

### ۳. 🏆 جدول رده‌بندی جهانی و نشان‌های افتخار
سیستم رتبه‌بندی رقابتی که نرخ بازگشت کاربران را افزایش می‌دهد. کاربران برتر نشان‌های افتخار و جوایز دوره‌ای دریافت می‌کنند.

### ۴. ⚡ مینی‌اپلیکیشن تلگرام (Telegram Mini App)
توسعه یافته با تلگرام SDK که نیاز به نصب اپلیکیشن‌های جانبی را حذف کرده و ورود به برنامه را در کمتر از ۳ ثانیه امکان‌پذیر می‌سازد.

### ۵. 🤖 اتوماسیون کامل مدیریت عملیاتی مسابقات
* **تولید خودکار سوالات:** دریافت مسابقات از APIهای ورزشی معتبر و طراحی خودکار سوالات پیش‌بینی.
* **تسویه حساب خودکار:** بلافاصله پس از اتمام مسابقات، نتایج دریافت شده و سکه‌های برندگان واریز می‌گردد.
* **پنل مدیریت پیشرفته:** مدیریت کمپین‌های تبلیغاتی، ارسال اعلان‌های سراسری هدفمند و مشاهده شاخص‌های کلیدی عملکرد پلتفرم.

---

## 🛠️ پشته تکنولوژی (Tech Stack)

| لایه | تکنولوژی‌ها | دلیل انتخاب |
| :--- | :--- | :--- |
| **فرانت‌اند** | Next.js 14, React, Tailwind CSS | کارایی فوق‌العاده بالا، رندرینگ سمت سرور (SSR) و رابط کاربری مدرن |
| **بک‌اند** | Node.js, Express.js | هندل کردن بهینه و مقیاس‌پذیر درخواست‌های همزمان و ساختار رویدادمحور |
| **دیتابیس** | PostgreSQL | پایداری عالی برای نگهداری تراکنش‌ها و کیف پول سکه کاربران |
| **فریم‌ورک ربات** | Telegraf API | ارتباط مطمئن و پایدار با پلتفرم تلگرام و مینی‌اپ |
| **پردازش هوش مصنوعی** | OpenAI GPT-4 & Google Gemini | تولید تحلیل‌های باکیفیت و محتوای بومی‌سازی شده ورزشی |

---

## ⚙️ راهنمای راه‌اندازی و نصب

### پیش‌نیازها
* **Node.js** (نسخه ۱۸.۰.۰ یا بالاتر)
* **PostgreSQL** (نسخه ۱۴ یا بالاتر)

### ۱. تنظیم متغیرهای محیطی

یک فایل به نام `.env` در پوشه `backend/` بسازید و اطلاعات زیر را طبق نمونه در آن قرار دهید:

```env
PORT=5000
DATABASE_URL=postgres://user:password@localhost:5432/winclub
JWT_SECRET=your_jwt_secret_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
FOOTBALL_API_KEY=your_football_data_provider_api_key
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### ۲. نصب و اجرای پروژه

```bash
# ۱. نصب وابستگی‌های پروژه
npm install
cd backend && npm install
cd ../next-app && npm install

# ۲. ایجاد جدول‌ها و پایگاه داده
cd ../backend
node scripts/init_tables.js

# ۳. وارد کردن داده‌های اولیه پرامپت‌ها
node scripts/import-prompts.js

# ۴. اجرای همزمان بک‌اند و فرانت‌اند در محیط توسعه
# از ریشه اصلی پروژه:
npm run dev
```

---
> [!IMPORTANT]
> © 2026 WinClub Dev Team. Licensed under MIT. All documentation rights reserved.
