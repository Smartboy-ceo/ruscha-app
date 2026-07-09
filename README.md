# Ish uchun ruscha — PWA ilova

Ish uchun ruscha iboralarni yodlash uchun flip-kartochka ilovasi. Ovozli talaffuz, kategoriyalar, progress saqlash (offline ham ishlaydi).

## Nima bu "PWA"?
Progressive Web App — brauzerda ochiladigan, lekin telefonga oddiy ilovadek **o'rnatiladigan** va **internetsiz ishlaydigan** sayt. App Store / Play Store shart emas.

---

## 1. Mahalliy sinab ko'rish (kompyuterda)

PWA `file://` orqali (ikkinchi bosib ochish) to'liq ishlamaydi — kichik server kerak. Papka ichida terminal/CMD ochib:

```bash
python -m http.server 8000
```

Keyin brauzerda `http://localhost:8000` ni oching. (Progress va offline shu yerda ishlaydi; o'rnatish uchun esa HTTPS kerak — pastga qarang.)

---

## 2. Internetga joylash (GitHub Pages — bepul, HTTPS)

O'rnatiladigan bo'lishi uchun ilova HTTPS'da turishi shart. Eng oson yo'l — GitHub Pages:

1. GitHub'da yangi repo yarating, masalan `ruscha`.
2. Shu papkadagi hamma fayllarni push qiling:
   ```bash
   git init
   git add .
   git commit -m "Ruscha PWA"
   git branch -M main
   git remote add origin https://github.com/Smartboy-ceo/ruscha.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: `main` branch, papka `/ (root)` → Save.
4. Bir-ikki daqiqada manzil chiqadi:
   `https://smartboy-ceo.github.io/ruscha/`

> Netlify'da ham bo'ladi: papkani netlify.com ga tashlab qo'ysangiz bo'ldi.

---

## 3. Telefonga o'rnatish

**Android (Chrome):**
Manzilni oching → menyu (⋮) → **"Ilovani o'rnatish"** yoki **"Add to Home screen"**. Ekranda ikonka paydo bo'ladi.

**iPhone (Safari):**
Manzilni oching → **Ulashish** (□↑) → **"Home ekraniga qo'shish"**.

Endi ilova ekrandan to'g'ridan-to'g'ri, brauzer paneli ko'rinmasdan ochiladi va internetsiz ham ishlaydi.

---

## Eslatmalar

- **Ovoz (talaffuz):** brauzerning ruscha ovozidan foydalanadi. iPhone'da odatda tayyor. Android'da ruscha ovoz bo'lmasa: *Sozlamalar → Til va kirish → Matnni ovozga → til paketini yuklab olish.*
- **Progress:** telefon xotirasida (localStorage) saqlanadi. "Tozalash" tugmasi hammasini o'chiradi.
- **Yangi so'z qo'shish:** `index.html` ichidagi `CARDS` massiviga qo'shing — `{id, cat, ru, uz, tr}`. `cat` qiymatlari: greet, help, issue, phone, team, daily. Fayllarni o'zgartirsangiz, `service-worker.js` dagi `CACHE = 'ruscha-v1'` ni `ruscha-v2` ga o'zgartiring (yangi versiya yuklanishi uchun).

---

## Keyingi qadam: Play Store'ga chiqarish (ixtiyoriy)

PWA'ni haqiqiy APK qilib Play Store'ga qo'yish mumkin:
- **PWABuilder.com** — manzilni kiritasiz, tayyor Android paketi (TWA) beradi. Eng oson yo'l.
- Yoki **Capacitor** bilan web ilovani native shellga o'rash.

Fayl tuzilishi:
```
ruscha-app/
├── index.html          # ilovaning o'zi
├── manifest.json       # PWA sozlamalari
├── service-worker.js   # offline / cache
├── icons/              # ikonkalar
└── README.md
```
