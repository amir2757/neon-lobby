# 🎮 NEON LOBBY — لابی بازی آنلاین

پلتفرم لابی بازی تحت وب با تم **نئون گیمینگ**، رابط **دوزبانه (فارسی/انگلیسی)**، ورود **مهمان**، لابی با **کد اختصاصی**، آمار **بازی/برد** هر بازیکن و **تابلوی برترین‌ها** — کاملاً استاتیک و آماده اجرا روی GitHub Pages.

A bilingual (FA/EN) neon-styled web game lobby platform: guest login, unique lobby codes, per-player games/wins stats, live player list and leaderboard. Static single-file app — runs on GitHub Pages.

---

## 🌐 نسخه زنده (Live)

بعد از فعال‌سازی Pages:

> **https://amir2757.github.io/neon-lobby/**

## ✨ امکانات فعلی (v0.1)

| امکان | توضیح |
|---|---|
| ورود مهمان | فقط اسم بنویس و وارد شو؛ آمار همان مرورگر/همان کاربر Firebase حفظ می‌شود |
| حساب دائمی | از پروفایل، مهمان را با ایمیل + رمز ارتقا بده؛ آمار منتقل می‌شود |
| کد لابی | کد ۶ حرفی یکتا (بدون حروف گنگ مثل O/0، I/1) با درخشش نئونی |
| پیوستن با کد | یا لینک دعوت `?lobby=CODE` |
| لیست زنده بازیکنان | real-time با Firestore `onSnapshot`؛ heartbeat هر ۲۰ ثانیه |
| میزبان | شروع بازی، بستن لابی؛ انتقال خودکار میزبانی اگر میزبان قطع شود |
| آمار بازیکن | تعداد بازی و برد (و نرخ برد) |
| تابلوی برترین‌ها | ۲۰ نفر برتر بر اساس برد |
| دوزبانه | فارسی (RTL) / English (LTR) با یک کلیک |

## 🧪 حالت دمو (بدون Firebase)

اگر `FIREBASE_CONFIG` در `index.html` پر نشده باشد، برنامه در **حالت دمو** اجرا می‌شود: همه‌چیز کار می‌کند ولی داده‌ها فقط در `localStorage` همان مرورگر ذخیره می‌شوند (برای تست طراحی و چند-تب با BroadcastChannel). برای لابی واقعی بین دستگاه‌ها، Firebase را وصل کن (بخش بعد).

## 🔥 اتصال Firebase (۵ دقیقه)

1. به [console.firebase.google.com](https://console.firebase.google.com) برو → **Add project**.
2. **Project settings → Your apps → Web app (`</>`)** → کپی `firebaseConfig`.
3. در `index.html`، مقدارهای `FIREBASE_CONFIG` بالای تگ اسکریپت را جایگزین placeholder ها کن.
4. **Authentication → Sign-in method** → فعال کن: **Anonymous** و **Email/Password**.
5. **Firestore Database → Create database** → **Production mode** → Region نزدیک (مثلاً `europe-west` یا `asia-south1`).
6. تب **Rules** → محتوای [firestore.rules](firestore.rules) را جای‌گذاری کن → **Publish**.
   (یا با CLI: `firebase deploy --only firestore:rules`)
7. Commit و push کن — تمام.

> Anonymous Auth و Firestore در پلن رایگان (Spark) پوشش داده می‌شوند؛ نیاز به کارت بانکی نیست.

## 🕹️ اتصال ماژول بازی (قدم بعدی)

بازی که بعداً ساخته می‌شود فقط لازم است با این API صحبت کند (همه در `window.GameAPI`):

```js
// اطلاعات لابی فعلی (کد، میزبان، لیست بازیکنان فعال)
const lobby = GameAPI.getLobby();
// { code: 'K7X2M9', hostUid: '...', players: [{uid, name, joinedAt, lastSeen}, ...] }

// بازیکن فعلی
const me = GameAPI.getMe();   // { uid, name, isGuest }

// ثبت نتیجه بازی: همه‌ی playerIds یک بازی +۱ می‌گیرند، برنده +۱ برد
await GameAPI.recordResult(winnerUid);              // پیش‌فرض: همه‌ی بازیکنان لابی
await GameAPI.recordResult(winnerUid, [uid1, uid2]); // یا لیست مشخص
```

میزبان دکمه «شروع بازی» را می‌زند → وضعیت لابی در Firestore به `playing` تغییر می‌کند و همه به صفحه‌ی بازی می‌روند (فعلاً placeholder). کافی است رندر بازی در بخش `s-game` جای‌گذاری شود و در پایان با `recordResult` نتیجه ثبت گردد.

## 🚀 اجرای محلی

```bash
cd neon-lobby
python3 -m http.server 8080
# http://localhost:8080
```

(باز کردن مستقیم `index.html` هم معمولاً کار می‌کند، ولی وب‌سرور محلی توصیه می‌شود.)

## 📁 ساختار

```
neon-lobby/
├── index.html        # کل برنامه (HTML + CSS + JS در یک فایل)
├── firestore.rules   # قوانین امنیتی Firestore
└── README.md
```

## 🔐 نکات امنیتی

- توکن گیت‌هاب هرگز داخل کد قرار نگرفت؛ فقط برای یک push اولیه استفاده شد.
- **پس از انتشار، توکن را revoke کن:** GitHub → Settings → Developer settings → Personal access tokens → Delete.
- قوانین فعلی Firestore حداقلی است؛ برای جلوگیری از سوءاستفاده (مثلاً ساخت لابی بی‌نهایت)، در نسخه‌های بعد منطق حساس را به Cloud Functions منتقل کن.
