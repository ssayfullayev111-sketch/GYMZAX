# GYMZAX.uz — mobil login (telefon raqam + SMS kod)

Telefon uchun login sahifa: **email yo'q, parol yo'q** — faqat telefon raqam va 6 xonali SMS kod.
Yangi foydalanuvchi ro'yxatdan o'tadi (ism, familiya, raqam), eskisi raqam bilan kiradi.
Dizayn va ranglar desktop versiyadan olingan (lime `#c6ff3e`, fon `#0f1012`). 4 til: UZ · ЎЗ · EN · RU.

Backend **Node.js** da, hech qanday kutubxonasiz — `npm install` shart emas.

---

## 1. Ishga tushirish (2 daqiqa)

1. [Node.js](https://nodejs.org) o'rnating (18 yoki undan yangi versiya).
2. Papkada terminal oching va yozing:
   ```bash
   npm start
   ```
3. Brauzerda oching: **http://localhost:3000**

**Telefonda sinash:** terminalda `Telefonda: http://192.168.x.x:3000` degan qator chiqadi —
telefon kompyuter bilan bitta Wi-Fi'da bo'lsa, shu manzilni telefon brauzerida oching.
(Windows "ruxsat berasizmi?" deb so'rasa — *Allow access* bosing.)

> ⚠️ `index.html` ni ikki marta bosib yoki VS Code'dagi **Live Server** («Go Live», 5500-port) bilan **ochmang**.
> Sahifa backend bilan ishlaydi — faqat `npm start` → **http://localhost:3000**.
> HTML/CSS/JS ni o'zgartirsangiz, brauzerda F5 bosish kifoya — serverni qayta ishga tushirish shart emas.

---

## 2. TEST rejim (hozir — bepul)

Standart holatda `SMS_PROVIDER=console`. Bunda:

- SMS **yuborilmaydi** (pul ketmaydi), lekin kod xuddi haqiqiydek yaratiladi va tekshiriladi;
- kod **server terminalida** chiqadi:
  ```
  📩 SMS (TEST rejim) → +998 90 123 45 67
  GYMZAX.uz: tasdiqlash kodingiz 482913. Kodni hech kimga bermang.
  ```
- va **sahifaning tepasida** `TEST · SMS o'rniga: 482913` oynachasi chiqadi — bossangiz kod o'zi yoziladi.

Jamoa istalgan raqam bilan sinab ko'raveradi. Real SMS ulanganda bu oynacha avtomatik yo'qoladi.

> ⚠️ TEST rejimni real foydalanuvchilarga ochiq serverga qo'ymang — kod ekranda ko'rinadi.

---

## 3. Haqiqiy SMS'ga o'tish (Eskiz.uz)

Kodni o'zgartirish shart emas — faqat `.env` fayl:

1. [eskiz.uz](https://eskiz.uz/sms) da ro'yxatdan o'ting, balansni to'ldiring, SMS matni (shablon) talablarini kabinetda tekshiring.
2. `.env.example` faylini `.env` nomi bilan nusxalang va to'ldiring:
   ```env
   SMS_PROVIDER=eskiz
   ESKIZ_EMAIL=sizning@email.uz
   ESKIZ_PASSWORD=parolingiz
   SMS_TEXT="GYMZAX.uz: tasdiqlash kodingiz {code}. Kodni hech kimga bermang."
   ```
   `SMS_TEXT` Eskiz'da tasdiqlangan matn bilan aynan bir xil bo'lsin (`{code}` o'rniga kod qo'yiladi).
3. Serverni qayta ishga tushiring. Terminalda `SMS: ESKIZ — haqiqiy SMS yuboriladi` chiqadi.

`SMS_DAILY_LIMIT` (standart 500) — bir kunda yuboriladigan SMS'lar chegarasi: bot hujumi yoki xato bo'lsa ham hisobingiz bo'shab qolmaydi.

Boshqa provayder (Playmobile, Twilio va h.k.) kerak bo'lsa — `server/sms.js` ga bitta funksiya qo'shiladi, qolgan kod o'zgarmaydi.

**Android'da kodni avtomatik qo'yish:** SMS matnining oxiriga yangi qatorda `@gymzax.uz #{code}` qo'shsangiz (sayt HTTPS'da va shu domenda bo'lsa), Chrome kodni o'zi kiritadi. iPhone `autocomplete="one-time-code"` orqali kodni klaviatura ustida taklif qiladi.

---

## 4. Qanday ishlaydi

```
Kirish:            raqam → [KOD OLISH] → 6 xonali kod → ✓ kirdi
Ro'yxatdan o'tish: ism + familiya + raqam → [KOD OLISH] → 6 xonali kod → ✓ akkaunt ochildi
```

- Ro'yxatdan o'tmagan raqam "Kirish" qilsa — SMS yuborilmaydi, "Ro'yxatdan o'ting" tugmasi chiqadi (pul tejaladi).
- Ro'yxatdan o'tgan raqam qayta ro'yxatdan o'tmoqchi bo'lsa — "Kirish" taklif qilinadi.
- "Meni eslab qol" belgilansa — 30 kun, aks holda brauzer yopilguncha (server tomonda 12 soat).

---

## 5. Fayllar

```
gymzax-login/
├── public/              ← frontend (sizning HTML/CSS/JS)
│   ├── index.html
│   ├── style.css        ← ranglar :root ichida (CSS o'zgaruvchilar)
│   ├── app.js           ← logika + 4 tildagi matnlar (I18N)
│   └── favicon.svg
├── server/              ← backend
│   ├── index.js         ← server va API yo'llari
│   ├── otp.js           ← 6 xonali kod, muddat, urinishlar, limitlar
│   ├── sms.js           ← SMS provayderlari (console / eskiz)
│   ├── db.js            ← baza (hozircha data/db.json)
│   ├── validate.js      ← raqam va ism tekshiruvi
│   └── config.js        ← .env sozlamalari
├── data/db.json         ← foydalanuvchilar (birinchi ishga tushganda paydo bo'ladi)
├── .env.example
└── package.json
```

**O'z saytingizga ulash** — `public/app.js` boshida:

```js
const API_BASE = '';         // backend boshqa domenda bo'lsa: 'https://api.gymzax.uz'
const AFTER_LOGIN_URL = '';  // kirgandan keyin o'tadigan sahifa: '/dashboard.html'
```

---

## 6. API (jamoa uchun)

| So'rov | Body | Javob |
|---|---|---|
| `POST /api/auth/send-code` | `{ mode: "signin" \| "signup", phone, firstName?, lastName? }` | `{ ok, phone, expiresIn, resendIn }` |
| `POST /api/auth/verify-code` | `{ phone, code, remember }` | `{ ok, isNew, user }` + `gz_session` cookie |
| `GET /api/auth/me` | — | `{ ok, user }` (kirmagan bo'lsa `user: null`) |
| `POST /api/auth/logout` | `{}` | `{ ok }` |

Xatolar: `{ ok: false, error: "KOD" }` — `PHONE_INVALID`, `NAME_INVALID`, `NOT_REGISTERED`, `ALREADY_REGISTERED`,
`RESEND_COOLDOWN` (+`retryAfter`), `RATE_LIMITED`, `CODE_INVALID` (+`attemptsLeft`), `CODE_EXPIRED`, `TOO_MANY_ATTEMPTS`, `SMS_FAILED`, `SMS_LIMIT`.

Boshqa sahifalarda foydalanuvchi kirganini bilish uchun: `fetch('/api/auth/me', { credentials: 'include' })`.

---

## 7. Xavfsizlik (allaqachon bor)

- Kod kriptografik tasodifiy, bazada **faqat hash** saqlanadi, bir marta ishlaydi, 5 daqiqada eskiradi.
- Bitta kodga 5 ta urinish; qayta yuborish 60 soniyadan keyin; raqam va IP bo'yicha soatlik limitlar.
- Faqat `+998` raqamlar qabul qilinadi (xorijiy raqamlarga qimmat SMS yuborib bo'lmaydi).
- Sessiya `HttpOnly` cookie'da (JavaScript o'qiy olmaydi), bazada token hash ko'rinishida.
- Boshqa saytlardan so'rov (CSRF) bloklanadi, xavfsizlik headerlari (CSP va h.k.) qo'yilgan.

---

## 8. Muammo chiqsa

| Ekranda | Sababi | Yechim |
|---|---|---|
| "Backend javob bermayapti" | Sahifa Live Server (5500) yoki boshqa oddiy server orqali ochilgan | Terminalda `npm start`, keyin http://localhost:3000 |
| "Server bilan aloqa yoʻq" | Server to'xtab qolgan | Terminalda qayta `npm start` |
| "Xatolik yuz berdi (KOD)" | Kutilmagan javob | Qavs ichidagi kodni va server terminalidagi qizil qatorni tekshiring |
| "Bu raqam hali roʻyxatdan oʻtmagan" | Yangi raqam bilan "Kirish" bosilgan | "Roʻyxatdan oʻtish" tabini tanlang |
| Terminalda "3000-port band" | 3000-portni boshqa dastur egallagan | `.env` faylga `PORT=3001` yozing |
| Telefonda sahifa ochilmaydi | Telefon boshqa Wi-Fi'da yoki firewall to'sgan | Bitta Wi-Fi; Windows'da *Allow access* |

---

## 9. Upgrade paytida (sayt tugagandan keyin) — tekshiruv ro'yxati

- [ ] `SMS_PROVIDER=eskiz` va `NODE_ENV=production`
- [ ] HTTPS (domen + SSL); proxy ortida bo'lsa `TRUST_PROXY=true`
- [ ] `data/db.json` → PostgreSQL/MySQL (faqat `server/db.js` almashtiriladi, funksiya nomlari o'sha)
- [ ] Bir nechta server ishlatilsa — kodlar va limitlarni Redis'ga ko'chirish (`server/otp.js`)
- [ ] SMS matniga `@gymzax.uz #{code}` qatori (Android avto-kiritish)
- [ ] Frontend va API alohida domenda bo'lsa — `CORS_ORIGIN`, `COOKIE_SAMESITE=None`, `API_BASE`
