# Avtoservis boshqaruv tizimi

[![CI — AutoServis sifat darvozasi](https://github.com/Rano236/avtoservis-boshqaruv/actions/workflows/ci.yml/badge.svg)](https://github.com/Rano236/avtoservis-boshqaruv/actions/workflows/ci.yml)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-f97316)](https://rano236.github.io/avtoservis-boshqaruv/)
[![Versiya](https://img.shields.io/badge/versiya-v1.0.0-0f172a)](https://github.com/Rano236/avtoservis-boshqaruv/releases/tag/v1.0.0)

**Avtoservis boshqaruv tizimi (AutoServis)** — kichik va o‘rta avtoservis ustaxonalari uchun mijozlar, avtomobillar, ta’mirlash buyurtmalari, ehtiyot qismlar ombori va to‘lovlarni yagona brauzer oynasida boshqarishga mo‘ljallangan web ilova. Ilova bitta `index.html` faylidan iborat bo‘lib, tashqi kutubxonalarsiz va internetsiz ham ishlaydi.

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
├── index.html                              # Yagona HTML ilova (HTML + CSS + JS)
├── README.md                               # Loyiha tavsifi
├── .github/workflows/ci.yml                # GitHub Actions CI pipeline
└── hujjatlar/
    ├── texnik-topshiriq.docx               # Texnik topshiriq (14 bet)
    ├── 01-loyiha-xartiyasi-va-github.docx
    ├── 02-user-stories-va-planning-poker.docx
    ├── 03-sprint-backlog-va-pull-request.docx
    ├── 04-gantt-va-risk-registri.docx
    ├── 05-code-review-va-ci-pipeline.docx
    ├── 06-sprint-retrospektivasi-va-burndown.docx
    └── 07-cocomo-mlops-va-yakuniy-himoya.docx
```

## Hujjatlar

| Hujjat | Tavsif |
|---|---|
| [Texnik topshiriq](hujjatlar/texnik-topshiriq.docx) | Funksional va nofunksional talablar, biznes qoidalar, ma’lumotlar modeli, qabul mezonlari |
| [1-lab: Loyiha xartiyasi va GitHub](hujjatlar/01-loyiha-xartiyasi-va-github.docx) | Xartiya, ko‘lam, manfaatdor tomonlar, repozitoriy va GitHub Pages |
| [2-lab: User stories va Planning Poker](hujjatlar/02-user-stories-va-planning-poker.docx) | Backlog, INVEST, acceptance criteria, 61 SP baholash |
| [3-lab: Sprint, backlog va Pull Request](hujjatlar/03-sprint-backlog-va-pull-request.docx) | Jira–GitHub moslashuvi, 4 sprint, tarmoqlar, PR jarayoni |
| [4-lab: Gantt va risk registri](hujjatlar/04-gantt-va-risk-registri.docx) | 15 haftalik Gantt, 12 ta risk, risk matritsasi |
| [5-lab: Code review va CI pipeline](hujjatlar/05-code-review-va-ci-pipeline.docx) | PR #17 review sikli, GitHub Actions workflow, 7 tekshiruv |
| [6-lab: Sprint retrospektivasi va burndown](hujjatlar/06-sprint-retrospektivasi-va-burndown.docx) | Sprint 3 tahlili, burndown, Keep/Problem/Try, action itemlar |
| [7-lab: COCOMO, MLOps va yakuniy himoya](hujjatlar/07-cocomo-mlops-va-yakuniy-himoya.docx) | 3,2 KLOC COCOMO bahosi, MLOps rejasi, loyiha natijalari |

## CI pipeline

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) workflow har bir `push`, `pull_request` va `workflow_dispatch` da ishga tushadi va quyidagilarni tekshiradi:

1. `index.html` mavjudligi va hajmi;
2. inline JavaScript sintaksisi (`node --check`);
3. HTML tuzilmasi va 18 ta majburiy belgi (8 ta bo‘lim, asosiy funksiyalar);
4. tashqi CDN bog‘liqliklari yo‘qligi;
5. `README.md` mavjudligi.

## Loyiha ko‘rsatkichlari

- **Backlog:** 61 story point, 4 sprint, 14 ta Issue, 7 ta Pull Request
- **Kod:** `index.html` — 240,5 KB, 3 432 satr (bo‘sh qatorsiz 3 230 satr ≈ 3,2 KLOC)
- **Sinov:** 72 / 72 funksional stsenariy muvaffaqiyatli o‘tdi
- **CI:** `main` tarmog‘ida barcha runlar yashil

## Litsenziya

O‘quv loyihasi sifatida tayyorlangan. Muallif: Matniyazova Ra’no Xolmuradovna, 2026.
