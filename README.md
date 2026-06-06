# MZM Construction — demó oldal (statikus build)

Ez a mappa a kész weboldal **statikus HTML buildje** — készen áll a GitHubra
való feltöltésre és a GitHub Pages-en keresztüli demó linkre.

> ⚠️ **FONTOS:** a repó neve **pontosan `mzm-construction`** legyen.
> Az oldal asset-útvonalai (CSS, JS, képek) erre a névre vannak beállítva.
> Ha más nevet szeretnél, szólj, és újrabuildelem.

---

## Feltöltés GitHubra + demó link (kb. 3 perc)

### A) Parancssorral (git)

```bash
cd "C:\Users\leven\Desktop\mzm-construction"
git init
git add .
git commit -m "MZM Construction demo"
git branch -M main
git remote add origin https://github.com/FELHASZNALONEVED/mzm-construction.git
git push -u origin main
```

(Előbb hozz létre egy **üres**, `mzm-construction` nevű repót a github.com-on.)

### B) Böngészőből (git nélkül)

1. github.com → **New repository** → név: `mzm-construction` → Create.
2. „uploading an existing file" → húzd be **a mappa teljes tartalmát**
   (a `.nojekyll` fájllal együtt!) → Commit.

### GitHub Pages bekapcsolása

1. A repónál: **Settings → Pages**
2. *Source:* **Deploy from a branch** → *Branch:* `main` → `/ (root)` → **Save**
3. 1–2 perc múlva él a demó link:

```
https://FELHASZNALONEVED.github.io/mzm-construction/
```

---

## Jó tudni

- A `.nojekyll` fájl **kötelező** (már a mappában van) — e nélkül a GitHub Pages
  nem szolgálná ki a `_next/` mappát, és törött lenne az oldal.
- Ez egy statikus pillanatkép. A **forráskód** (szerkeszthető Next.js projekt) itt
  van: `C:\Users\leven\Desktop\code sess\mzm-construction`. Módosítás után
  `npm run build` újragenerálja az `out/` mappát.
- Saját domain / Vercel / Netlify hosting esetén az útvonalakat gyökérre kell
  állítani — ehhez csak szólj, és legyártom úgy is.
