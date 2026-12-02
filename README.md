# 🎮 NEON LOBBY — لابی بازی آنلاین (v0.2)

پلتفرم لابی بازی تحت وب با تم **نئون گیمینگ**، رابط **دوزبانه (فارسی/انگلیسی)**، **ثبت‌نام با تایید ایمیل**، لابی **عمومی/خصوصی با کد اختصاصی**، **چت زنده و ایموجی**، **ربات**، **کیک با قفل ۱۰ ثانیه**، ظرفیت **۲ تا ۱۶ نفر**، لیست **بازی‌های در حال انجام** و **تابلوی برترین‌ها** — کاملاً استاتیک و آماده اجرا روی GitHub Pages.

A bilingual (FA/EN) neon-styled web game lobby platform: registration with email verification, public/private lobbies with unique codes, live chat + emoji reactions, bots, kick with 10s rejoin lock, 2–16 players, ongoing-games list and leaderboard. Static single-file app — runs on GitHub Pages.

---

## 🌐 نسخه زنده (Live)

> **https://amir2757.github.io/neon-lobby/**

## ✨ امکانات (v0.2)

| امکان | توضیح |
|---|---|
| ورود مهمان | فقط اسم بنویس و وارد شو؛ آمار همان مرورگر/کاربر Firebase حفظ می‌شود |
| ثبت‌نام + تایید ایمیل | تب «ثبت‌نام»: اسم + ایمیل + رمز → Firebase یک ایمیل تایید می‌فرستد؛ در پروفایل دکمه «بررسی تایید» و «ارسال دوباره» |
| حساب دائمی | از پروفایل، مهمان را با ایمیل + رمز ارتقا بده؛ آمار منتقل و ایمیل تایید ارسال می‌شود |
| لابی عمومی / خصوصی | موقع ساخت لابی انتخاب می‌شود؛ عمومی‌ها در لیست نمایش داده می‌شوند، خصوصی فقط با کد/لینک |
| کد لابی | کد ۶ حرفی یکتا (بدون حروف گنگ مثل O/0، I/1) + کپی کد و لینک دعوت `?lobby=CODE` |
| ظرفیت ۲ تا ۱۶ نفر | شروع بازی حداقل ۲ عضو (بازیکن یا ربات)؛ حداکثر ۱۶ عضو |
| ربات 🤖 | میزبان هر تعداد ربات تا پر شدن ظرفیت اضافه/حذف می‌کند (منطق بازی ربات‌ها در ماژول بازی) |
| چت زنده 💬 | در لابی و در حین بازی؛ پیام متنی + پیام‌های سیستمی (پیوستن/خروج/کیک/شروع) |
| ۴ ایموجی سریع | 😄 خوشحالی · 😢 نارحتی · 😡 عصبانیت · 😐 پوکر فیس |
| کیک ⛔ | میزبان هر بازیکن (غیر خودش و غیر میزبان) را کیک می‌کند؛ کیک‌شده تا **۱۰ ثانیه** نمی‌تواند به همان لابی برگردد |
| قفل ورود حین بازی | وقتی بازی شروع شده، هیچ نفر جدیدی به لابی پیوست نمی‌شود (عضو قبلی فقط می‌تواند برگردد) |
| لیست زنده | «لابی‌های عمومی آماده» و «بازی‌های در حال انجام» با تعداد بازیکنان — real-time |
| لیست بازیکنان زنده | heartbeat هر ۲۰ ثانیه؛ انتقال خودکار میزبانی اگر میزبان قطع شود |
| آمار بازیکن | تعداد بازی و برد (و نرخ برد) + تابلوی برترین‌ها (۲۰ نفر برتر) |
| دوزبانه | فارسی (RTL) / English (LTR) با یک کلیک |
| دسکتاپ + موبایل | صفحه‌ی تمام‌عرض و دوستونه در ویندوز/دسکتاپ؛ تک‌ستونه در موبایل |

## 🧪 حالت دمو (بدون Firebase)

اگر `FIREBASE_CONFIG` در `index.html` پر نشده باشد، برنامه در **حالت دمو** اجرا می‌شود: همه‌چیز کار می‌کند ولی داده‌ها فقط در `localStorage` همان مرورگر ذخیره می‌شوند (تست چند-تب با BroadcastChannel) و **ایمیل تایید شبیه‌سازی می‌شود** (دکمه «بررسی تایید» فوراً تایید می‌کند). برای لابی واقعی بین دستگاه‌ها، Firebase را وصل کن.

## 🔥 اتصال Firebase (۵ دقیقه)

1. به [console.firebase.google.com](https://console.firebase.google.com) برو → **Add project**.
2. **Project settings → Your apps → Web app (`</>`)** → کپی `firebaseConfig`.
3. در `index.html` مقدارهای `FIREBASE_CONFIG` را جایگزین placeholder ها کن.
4. **Authentication → Sign-in method** → فعال کن: **Anonymous** و **Email/Password**.
   - برای دامنه‌ی `amir2757.github.io` از منوی Authentication → Settings → Authorized domains اضافه کن.
   - ایمیل تایید با قالب پیش‌فرض Firebase ارسال می‌شود (از `noreply@PROJECT.firebaseapp.com`)؛ می‌توانی در Templates فارسی‌سازی‌اش کنی.
5. **Firestore Database → Create database** → **Production mode** → Region نزدیک.
6. تب **Rules** → محتوای [firestore.rules](firestore.rules) را جای‌گذاری کن → **Publish**.
7. Commit و push کن — تمام.

> Anonymous Auth و Firestore در پلن رایگان (Spark) پوشش داده می‌شوند؛ نیاز به کارت بانکی نیست.

## 🕹️ اتصال ماژول بازی (قدم بعدی)

بازی فقط لازم است با این API صحبت کند (همه در `window.GameAPI`):

```js
const lobby = GameAPI.getLobby();
// { code:'K7X2M9', hostUid:'...', players:[{uid,name,isBot,joinedAt,lastSeen}, ...] }  (شامل ربات‌ها)

const me = GameAPI.getMe();   // { uid, name, email, isGuest, emailVerified }

// ثبت نتیجه: همه‌ی playerIds یک بازی +۱ می‌گیرند، برنده +۱ برد
await GameAPI.recordResult(winnerUid);               // پیش‌فرض: همه‌ی اعضای فعال لابی
await GameAPI.recordResult(winnerUid, [uid1, uid2]); // یا لیست مشخص
```

میزبان دکمه «شروع بازی» را می‌زند → وضعیت لابی در Firestore به `playing` تغییر می‌کند و همه به صفحه بازی می‌روند (فعلاً placeholder). کافی است رندر بازی در بخش `s-game` جای‌گذاری شود و در پایان با `recordResult` نتیجه ثبت شود.

## 🚀 اجرای محلی

```bash
cd neon-lobby
python3 -m http.server 8080
# http://localhost:8080
```

## 📁 ساختار

```
neon-lobby/
├── index.html        # کل برنامه (HTML + CSS + JS در یک فایل)
├── firestore.rules   # قوانین امنیتی Firestore (شامل چت)
└── README.md
```

## 🗺️ نقشه راه / نکات نسخه‌های بعد

- منطق حساس (ساخت لابی، کیک، ظرفیت) در نسخه‌های بعد بهتر است به **Cloud Functions** منتقل شود تا قوانین کلاینت قابل دورزدن نباشد.
- برای لیست‌های عمومی در مقیاس بزرگ، `limit()` و صفحه‌بندی به کوئری‌ها اضافه شود.
- ربات‌ها فعلاً فقط عضو لابی هستند؛ هوش مصنوعی آن‌ها در ماژول بازی پیاده می‌شود.

## 🔐 نکات امنیتی

- توکن گیت‌هاب هرگز داخل کد قرار نگرفت؛ فقط برای push اولیه استفاده شد.
- **توکن را revoke کن:** GitHub → Settings → Developer settings → Personal access tokens.
- رمزهای حالت دمو فقط با hash ساده در localStorage همان مرورگر ذخیره می‌شوند — دمو است، production نیست.
