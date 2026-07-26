# MataMata Bar — web sajt

Statički sajt spreman za GitHub Pages.

## Sadržaj
- `index.html` — početna strana
- `meni.html` — meni
- `support.js` — runtime (potreban objema stranama)
- `assets/` — slike i logo

## Hostovanje na GitHub Pages
1. Napravi novi repozitorijum na GitHub-u.
2. Ubaci **sadržaj ove `site/` fascikle** u koren repozitorijuma (index.html mora biti u korenu).
3. U repozitorijumu: **Settings → Pages**.
4. Pod *Build and deployment* → *Source* izaberi **Deploy from a branch**, granu `main`, folder `/root`, pa **Save**.
5. Za par minuta sajt je dostupan na `https://<korisnicko-ime>.github.io/<repo>/`.

Sajt radi i lokalno — otvori `index.html` u pregledaču (preko lokalnog servera radi ispravnog učitavanja `support.js`).
