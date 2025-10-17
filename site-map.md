# 🗺️ Informačná architektúra - MANKI.sk

## Hierarchická štruktúra webu (3 úrovne)

```
manki.sk/
│
├── 🏠 Úvod [/]
│   └── Hero sekcia + Benefity + Služby + Referencie + CTA
│
├── 🔨 Služby [/sluzby]
│   ├── Výškové práce [/sluzby/vyskove-prace]
│   │   ├── Priemyselný alpinizmus
│   │   ├── Práce na lešení a plošinách
│   │   ├── Montáže vo výškach
│   │   └── Bezpečnostné kotvenia
│   │
│   └── Čistenie fasád [/sluzby/cistenie-fasad]
│       ├── Tlakové čistenie
│       ├── Chemické čistenie
│       ├── Odstránenie graffiti
│       └── Ochranné nátery
│
├── 🌿 Zelené fasády [/zelene-fasady]
│   ├── Prehľad a rozcestník [/zelene-fasady]
│   ├── Čo sú zelené fasády [/zelene-fasady/co-su]
│   ├── Prečo zelené fasády [/zelene-fasady/preco]
│   ├── Systémy a produkty [/zelene-fasady/systemy]
│   │   ├── #popinave-fasady
│   │   ├── #modularne-living-walls
│   │   ├── #hydroponicke-systemy
│   │   └── #hybridne-riesenia
│   ├── Technické požiadavky [/zelene-fasady/technicke-poziadavky]
│   ├── Realizácie [/zelene-fasady/realizacie]
│   ├── Servis a údržba [/zelene-fasady/servis-udrzba]
│   ├── Často kladené otázky [/zelene-fasady/faq]
│   └── Pre developerov - ESG [/zelene-fasady/pre-developerov-esg]
│
├── 🏆 Referencie [/referencie]
│   ├── Výškové práce
│   ├── Zelené fasády
│   └── Čistenie fasád
│
├── 📸 Fotogaléria [/fotogaleria]
│   ├── Výškové práce
│   ├── Zelené fasády
│   ├── Pred a Po
│   └── Tím v akcii
│
├── 📝 Blog/Poradňa [/blog]
│   ├── Návody a tipy
│   ├── Novinky zo sveta zelených fasád
│   └── Technické články
│
├── 👥 O nás [/o-nas]
│   ├── História firmy
│   ├── Náš tím
│   ├── Certifikácie a oprávnenia
│   └── BOZP a bezpečnosť
│
├── 💰 Cenová ponuka [/cenova-ponuka]
│   ├── Rýchly dopyt
│   ├── Detailný brief
│   ├── Kalkulačka zelených fasád
│   └── Audit fasády
│
└── 📞 Kontakt [/kontakt]
    ├── Kontaktné údaje
    ├── Mapa a navigácia
    ├── Otváracie hodiny / Dostupnosť
    └── Urgentné kontakty
```

## 📱 Mobilná navigácia (zjednodušená)

**Hlavné menu:**
- Úvod
- Služby ▼
- Zelené fasády ▼
- Cenová ponuka
- Kontakt

**Sticky prvky:**
- 📞 Zavolať (floating button)
- 💬 Rýchla ponuka (sticky header)

## 🎯 Konverzné cesty

### Primárna cesta (nový zákazník):
```
Homepage → Zelené fasády → Systémy → Cenová ponuka → Odoslanie formulára
```

### Sekundárna cesta (existujúci segment):
```
Homepage → Výškové práce → Referencie → Kontakt → Telefonát
```

### Informačná cesta (výskum):
```
Blog → Zelené fasády/FAQ → Technické požiadavky → Kalkulačka → Lead
```

## 🔍 SEO URL štruktúra

### Priorita 1 (hlavné landing pages):
- `/` - Výškové práce a zelené fasády | MANKI Žilina
- `/zelene-fasady` - Zelené fasády Slovensko | Vertikálne záhrady
- `/sluzby/vyskove-prace` - Výškové práce Žilina | Priemyselný alpinizmus
- `/cenova-ponuka` - Cenová ponuka zelené fasády | Kalkulačka

### Priorita 2 (podporné stránky):
- `/zelene-fasady/systemy` - Typy zelených fasád | Porovnanie systémov
- `/zelene-fasady/pre-developerov-esg` - ESG certifikácie | LEED a BREEAM body
- `/sluzby/cistenie-fasad` - Čistenie fasád Žilina | Profesionálne čistenie

### Priorita 3 (informačné stránky):
- `/zelene-fasady/faq` - Často kladené otázky o zelených fasádach
- `/zelene-fasady/servis-udrzba` - Údržba zelených fasád | Servisné balíky
- `/blog` - Blog o zelených fasádach a výškových prácach

## 🎨 Mega Menu štruktúra

### Služby (dropdown):
```
┌─────────────────────────────────────┐
│ Výškové práce          Čistenie fasád│
├─────────────────────────────────────┤
│ • Priemyselný alpinizmus  • Tlakové  │
│ • Lešenie a plošiny       • Chemické │
│ • Montáže vo výškach      • Graffiti │
│ • Bezpečnostné systémy    • Nátery   │
│                                      │
│ [Všetky služby →]  [Získať ponuku →]│
└─────────────────────────────────────┘
```

### Zelené fasády (mega dropdown):
```
┌────────────────────────────────────────────────┐
│ Informácie         Systémy          Pre firmy  │
├────────────────────────────────────────────────┤
│ • Čo sú ZF        • Popínavé        • ESG body │
│ • Benefity        • Modulárne       • LEED     │
│ • Tech. požiadavky• Hydroponické    • BREEAM   │
│ • FAQ             • Hybridné        • ROI      │
│                                                 │
│ 🌱 Kalkulačka  📊 Realizácie  📞 Konzultácia  │
└────────────────────────────────────────────────┘
```

## 📊 Interné linkovanie

### Homepage musí linkovať na:
- Všetky hlavné služby
- Landing Zelené fasády
- Cenová ponuka (2x - header + CTA sekcia)
- Kontakt

### Každá produktová stránka musí obsahovať:
- Breadcrumbs navigáciu
- Související služby (cross-sell)
- CTA na cenovú ponuku
- Link na FAQ/Poradňu

### Footer obsahuje:
- Kompletný sitemap (všetky L1 a L2 stránky)
- Kontaktné údaje
- Certifikácie
- Social media linky
- Copyright a právne info

## 🚀 Prioritizácia implementácie

### Fáza 1 (MVP):
1. Homepage
2. Zelené fasády (hlavná + 4 podstránky)
3. Cenová ponuka + kalkulačka
4. Kontakt
5. Základné SEO

### Fáza 2 (Rozšírenie):
1. Všetky ZF podstránky
2. Služby (výškové práce, čistenie)
3. O nás s tímom
4. Fotogaléria

### Fáza 3 (Kompletizácia):
1. Blog/Poradňa
2. Rozšírené referencie
3. Pokročilá analytika
4. A/B testovanie