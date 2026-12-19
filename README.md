# Avtoservis boshqaruv tizimi

[![CI — AutoServis sifat darvozasi](https://github.com/Rano236/avtoservis-boshqaruv/actions/workflows/ci.yml/badge.svg)](https://github.com/Rano236/avtoservis-boshqaruv/actions/workflows/ci.yml)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-f97316)](https://rano236.github.io/avtoservis-boshqaruv/)
[![Versiya](https://img.shields.io/badge/versiya-v1.0.0-0f172a)](https://github.com/Rano236/avtoservis-boshqaruv/releases)

**Avtoservis boshqaruv tizimi** — kichik va o‘rta avtoservis ustaxonalari uchun mijozlar, avtomobillar, ta’mirlash buyurtmalari, ehtiyot qismlar ombori va to‘lovlarni yagona brauzer oynasida boshqarishga mo‘ljallangan web ilova. Ilova bitta `index.html` faylidan iborat bo‘lib, tashqi kutubxonalarsiz va internetsiz ham ishlaydi.

## Demo

🔗 **Jonli demo:** [rano236.github.io/avtoservis-boshqaruv](https://rano236.github.io/avtoservis-boshqaruv/)

Ilovani ochgach, tayyor namunaviy ma’lumotlar bilan barcha bo‘limlarni sinab ko‘rish mumkin. Ma’lumotlar brauzerning `localStorage` xotirasida saqlanadi; **Sozlamalar** bo‘limidan demo holatni qayta yuklash, JSON zaxira nusxasini olish yoki tiklash mumkin.

## Muallif

| Maydon | Ma’lumot |
|---|---|
| Talaba | **Matniyazova Ra’no Xolmuradovna** |
| Ta’lim muassasasi | Abu Rayhon Beruniy nomidagi Urganch davlat universiteti |
| Fakultet va yo‘nalish | Kompyuter injiniring fakulteti, KIDT |
| Guruh | Masofaviy 236-guruh |
| Qabul qiluvchi | Xusainov Shixnazar |
| Platforma | Web ilova (HTML5, CSS3, JavaScript) |

## Asosiy imkoniyatlar

- **Boshqaruv paneli** — joriy oy tushumi, faol buyurtmalar, ombor qiymati va qarzdorlik KPI ko‘rsatkichlari; 6 oylik tushum diagrammasi; buyurtmalar holati; tezkor amallar.
- **Mijozlar** — reyestr, jonli qidiruv, qo‘shish/tahrirlash/o‘chirish, mijoz kartasi, avtomobillari va buyurtmalar tarixi, qarzdorlik.
- **Avtomobillar** — davlat raqami va VIN bilan hisobga olish, egasiga bog‘lash, xizmat tarixi.
- **Ta’mirlash ishlari** — 5 bosqichli Kanban taxtasi (Qabul qilindi → Diagnostika → Ta’mirlash → Tayyor → Topshirildi), drag & drop, buyurtma formasi, ehtiyot qismlar va summani avtomatik hisoblash.
- **Ehtiyot qismlar ombori** — qoldiq, minimal zaxira, tannarx va sotish narxi, ombor kirimi, kam qolganlar filtri; buyurtmalarda avtomatik chegirish.
- **To‘lovlar** — qisman yoki to‘liq to‘lov, qoldiq nazorati, naqd/karta/bank/online usullar, chek ko‘rinishi va chop etish.
- **Hisobotlar** — davr bo‘yicha tushum, buyurtmalar, ustalar samaradorligi, top ehtiyot qismlar, qarzdorlik reyestri, CSV eksport.
- **Sozlamalar** — servis rekvizitlari, JSON zaxira nusxa, tiklash, demo ma’lumotlarni qayta yuklash.
- **Qo‘shimcha** — global qidiruv, bildirishnomalar, mobil moslashuv, klaviatura yorliqlari (`/` — qidiruv, `Esc` — yopish).

## Texnologiyalar

- HTML5, CSS3 (Flexbox, Grid, custom properties, animatsiyalar)
- Vanilla JavaScript (ES6+), SVG ikonkalar
- Brauzer `localStorage` API
- GitHub, GitHub Pages, GitHub Actions, GitHub Issues/Milestones/Pull Requests

## Ishga tushirish

1. Repozitoriyni klonlang yoki `index.html` faylini yuklab oling.
2. `index.html` faylini istalgan zamonaviy brauzerda (Chrome, Edge, Firefox, Safari) oching.
3. Yoki demo havolasidan foydalaning: <https://rano236.github.io/avtoservis-boshqaruv/>.

Hech qanday server, ma’lumotlar bazasi yoki qo‘shimcha kutubxona talab qilinmaydi.

## Repozitoriy tuzilmasi

```text
avtoservis-boshqaruv/
├── index.html                  # Yagona HTML ilova (HTML + CSS + JS)
├── README.md                   # Loyiha tavsifi
└── .github/
    └── workflows/
        └── ci.yml              # GitHub Actions CI pipeline
```

## CI pipeline

`.github/workflows/ci.yml` workflow har bir `push` va `pull_request` da ishga tushadi va quyidagilarni tekshiradi:

1. `index.html` mavjudligi va hajmi;
2. inline JavaScript sintaksisi (`node --check`);
3. HTML tuzilmasi va 8 ta majburiy bo‘lim;
4. tashqi CDN bog‘liqliklari yo‘qligi;
5. `README.md` mavjudligi.

## Litsenziya

O‘quv loyihasi sifatida tayyorlangan. Muallif: Matniyazova Ra’no Xolmuradovna, 2026.
