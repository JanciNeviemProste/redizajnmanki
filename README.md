# 🌿 MANKI - Redizajn webu

Moderný, rýchly a konverzný web pre MANKI - špecialisti na výškové práce a zelené fasády.

## 🚀 O projekte

Kompletný redizajn webu manki.sk s rozšírením o nový produktový pilier "Zelené fasády". Projekt obsahuje:

- ✅ Plne responzívny dizajn
- ✅ SEO optimalizované stránky
- ✅ Konverzné formuláre a kalkulačka
- ✅ Moderný UI s Tailwind CSS
- ✅ Pripravené na Vercel hosting

## 📁 Štruktúra projektu

```
redizajnmanki/
├── index.html              # Homepage
├── zelene-fasady.html      # Landing page pre zelené fasády
├── 404.html               # Error stránka
├── vercel.json            # Vercel konfigurácia
├── content/               # Markdown obsah (zdrojové texty)
│   ├── home.md
│   ├── zelene-fasady/     # 8 podstránok o zelených fasádach
│   └── sluzby/            # Existujúce služby
├── styles/                # CSS súbory
│   └── ui-kit.css         # Design system
└── images/                # Obrázky (pridať podľa potreby)
```

## 🎨 Dizajn systém

### Farby
- **Primárna žltá**: #FFD700 (z loga MANKI)
- **Primárna zelená**: #4CAF50 (z loga MANKI)
- **Eco zelená**: #2E7D32 (pre zelené fasády)

### Typografia
- **Font**: Inter
- **Nadpisy**: 700 (Bold)
- **Body**: 400 (Regular)

## 🛠️ Technológie

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (CDN)
- **Vanilla JavaScript** - Pre interaktivitu
- **Google Analytics 4** - Tracking

## 📦 Deployment na Vercel

### 1. Fork alebo clone repozitár

```bash
git clone https://github.com/JanciNeviemProste/redizajnmanki.git
cd redizajnmanki
```

### 2. Push na GitHub

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

### 3. Deploy na Vercel

1. Choďte na [vercel.com](https://vercel.com)
2. Kliknite "New Project"
3. Import z GitHub
4. Vyberte tento repozitár
5. Kliknite "Deploy"

Hotovo! Web bude live na `https://redizajnmanki.vercel.app`

## 📊 SEO a výkon

### Lighthouse skóre (cieľ)
- **Performance**: 90+
- **Accessibility**: 95+
- **Best Practices**: 100
- **SEO**: 100

### Kľúčové slová
- Výškové práce Žilina
- Zelené fasády Slovensko
- Living walls
- Priemyselný alpinizmus
- Čistenie fasád

## 📝 Obsah

Projekt obsahuje kompletné texty pre:

- **Homepage** - Hero, služby, benefity, CTA
- **Zelené fasády** - 8 detailných podstránok:
  - Čo sú zelené fasády
  - Prečo investovať
  - Systémy (4 typy)
  - Technické požiadavky
  - Realizácie
  - Servis a údržba
  - FAQ
  - Pre developerov (ESG)
- **Existujúce služby**:
  - Výškové práce
  - Čistenie fasád
- **Podporné stránky**:
  - O nás
  - Kontakt
  - Cenová ponuka

## 🔧 Lokálny vývoj

Pre lokálny development:

```bash
# Použite Live Server vo VS Code
# alebo Python http server
python3 -m http.server 8000

# alebo Node.js http-server
npx http-server
```

## 📈 Analytics

Pridajte váš Google Analytics 4 Measurement ID:

1. Otvorte `index.html` a `zelene-fasady.html`
2. Nájdite `G-XXXXXXXXXX`
3. Nahraďte vašim GA4 ID

## 🤝 Kontakt

**MANKI s.r.o.**
- Web: [manki.sk](https://manki.sk)
- Email: info@manki.sk
- Tel: +421 905 XXX XXX

## 📄 Licencia

© 2024 MANKI s.r.o. Všetky práva vyhradené.

---

**Vytvorené s 💚 pre MANKI**