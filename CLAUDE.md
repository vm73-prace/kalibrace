# CLAUDE.md – Evidence kalibrací měřicích přístrojů

> Řídí se globálními pravidly (C:\Projekty\pravidla\PRAVIDLA.md, skill vyvoj-appky-zaklad). Na začátku sezení: git pull, přečti tento soubor (a ZADANI.md) a potvrď řádkem „✅ Řídím se: pravidla vX + skill vyvoj-appky-zaklad“. Historie etap je v HISTORIE.md – čti jen když je potřeba.

## Zadání

Jednoduchá evidence měřicích přístrojů HVAC servisu. Hlídá platnost kalibrací, ukazuje ji semaforem, posílá e-mailová upozornění s nastavitelným předstihem a ukládá kalibrační protokoly (PDF), aby šly okamžitě doložit zákazníkovi nebo instituci.

**Hotovo (MVP)** = na iPhonu i PC na první pohled vidím, které přístroje a skupiny mají platnou kalibraci a kolik zbývá; protokol otevřu nebo pošlu do 10 s; před koncem platnosti mi přijde e-mail; všechny testy projdou.

**Funkční specifikace** (uživatel, skupiny a `min_platnych`, výpočet stavu, obrazovky, e-mail, testy, ikona, mimo rozsah v1): **`ZADANI.md`**; dřívější text odsud je v `HISTORIE.md`.

## Rozhodnutí z úvodních otázek (2026-11-14)

- Reálné přístroje (výrobní čísla, technici, detektory, manometry) zadá správce až v appce. Prototyp běží na ukázkových datech (`?demo=1`).
- ~~Supabase: nový projekt~~ → **změna 2026-11-14:** sdílený existující projekt **„servisní záznamy“** (ref `pqehuuamgecmdmrdhmza`, sdílí ho další appky – viz interní podklady). Nový projekt nezakládat (free limit 2 projekty).
  - **Vlastní schéma `kalibrace`** (tabulky `skupiny`, `pristroje`, `kalibrace`, `nastaveni`), ne prefix `kal_`. Granty jen pro `authenticated`, anon žádné tabulky. V appce `supabase.schema('kalibrace')`; schéma musí být v Dashboardu v *Data API → Exposed schemas*.
  - Buckety `kalibrace-protokoly` a `kalibrace-fotky` (soukromé, cesta `<uid>/<soubor>`).
  - RLS: `owner = auth.uid()` **a** `kalibrace.smi()` (aktivní profil s `'kalibrace'` v `profily.aplikace`, stejný vzor jako ostatní appky ve sdíleném projektu). Správci `'kalibrace'` přidává migrace, ostatní hodnoty zůstávají.
  - **Na tabulky, funkce a politiky ostatních appek nesahat.** Podklad: skutečný výstup `sql/000_pruzkum.sql` (2026-11-14). `profily.token_hash` patří jiné appce, kalibrace ho nepoužívá.
  - Upozorňovací skript **nepoužívá service_role**: volá `kalibrace.upozorneni_data(token)` (security definer, jen pro `anon`) s publishable klíčem a tokenem; v DB je jen SHA-256 tokenu v `kalibrace.nastaveni.token_hash`. Příjemce e-mailu se bere z `nastaveni.email_upozorneni`.
- Výchozí hodnoty: interval kalibrace **12 měsíců**, doba v laboratoři **14 dní**, předstih **30 dní**.
- Repo `vm73-prace/kalibrace` (GitHub Pages), upozornění odesílá pracovní schránka přes SMTP (`KALIBRACE_SMTP_*` v GitHub Secrets), příjemce jen v tabulce `nastaveni` (ne v repu); změna 2026-11-14, původně Gmail.

## Stack, nasazení a Supabase

- **Frontend:** vanilla HTML/CSS/JS bez build kroku (supabase-js 2.118.0 z jsDelivr, jen mimo demo). PWA: `manifest.json`, `sw.js` (cachuje jen shell). Verze: `VERZE` v `app.js` a `CACHE` v `sw.js` zvyšovat spolu.
- **Git a nasazení:** repo https://github.com/vm73-prace/kalibrace (veřejné), větev `main`; push do `main` = nasazení na https://vm73-prace.github.io/kalibrace/.
- **Režimy:** `?demo=1` = `apiDemo` (data v paměti), jinak `apiSupabase`; obě mají stejné metody.
- **Auth:** e-mail + heslo, registrace vypnuté. `storageKey: 'kalibrace-auth'`, auth storage a odhlášení podle skillu (4a), vzor `authPamet` / `authStorage` / `odhlasit` v `app.js`. Redirect URLs prázdné; `https://vm73-prace.github.io/kalibrace/**` přidat až s obnovou hesla e-mailem.
- **Tabulky** (`sql/001_init.sql`, `002_vsechny_platne.sql`): oproti zadání složené cizí klíče `(skupina_id, owner)` a `(pristroj_id, owner)`; `nastaveni` má `token_hash`; `kalibrace.cislo_protokolu` je NOT NULL (prázdné = `''`).
- **Migrace:** `kalibrace_001_init`, `kalibrace_002` (spuštěné přes konektor). Mazání ze `storage.buckets` / `storage.objects` blokuje trigger `protect_delete` (povolí `set local storage.allow_delete_query = 'true'`).
- **Upozornění:** `kontrola.py` + `kontrola.yml` (cron 5:00 UTC, ručně `dry_run` / `test_email`), `keepalive.yml`. Log v Actions bez výrobních čísel, jmen a e-mailů (repo je veřejné).
- **Secrets:** `KALIBRACE_SUPABASE_URL`, `KALIBRACE_SUPABASE_PUBLISHABLE_KEY`, `KALIBRACE_NOTIFY_TOKEN`, `KALIBRACE_SMTP_HOST`, `KALIBRACE_SMTP_PORT`, `KALIBRACE_SMTP_USER`, `KALIBRACE_SMTP_PASSWORD`. SMTP zatím Gmail; firemní účet = přepsat 4 `KALIBRACE_SMTP_*` (README).

## Pravidla projektu

- **Pravidlo: interní údaje (SMTP host, UUID správce, názvy ostatních appek ve sdíleném Supabase, náklady) jen v `kalibrace-interni`**, nikdy ve veřejném repu, commitech ani logech Actions.
- **Interní údaje jen v privátním repu `vm73-prace/kalibrace-interni`** (lokálně `C:\Projekty\kalibrace-interni`: INTERNI.md, NAKLADY.md, `sql/lokalni/`, `kalibrace-historie.bundle` = plná historie do 18. 11. 2026, 19 commitů + větev `rozpracovano`).
- **Poznámky k testům:** Playwright běží v nainstalovaném Google Chrome (`channel: 'chrome'`), iPhone 13 je emulace viewportu v Chromiu, ne WebKit. Verze `@playwright/test` 1.65.1.
- V e2e testech s `?debug=1` debug panel překrývá spodní tlačítka, proto se tam kliká jen bez debug režimu. Mock Supabase musí anonymovi vracet 401 / 42501 jako produkce.

## Struktura projektu

- Appka: `index.html`, `app.css`, `app.js`, `calc.js` (výpočty mezi `// <calc>` … `// </calc>`), `demo.js`, PWA `manifest.json`, `sw.js`, `icon-*.png`; `icons/` (SVG, `node icons/render.mjs B`)
- `sql/` (průzkum, migrace 001–002, rollbacky, README), `scripts/kontrola.py` + `requirements.txt`, `.github/workflows/`
- `tests/`: `cases.json` (Node i Python), `calc.test.mjs`, `sql.test.mjs` (PGlite), `e2e.spec.mjs`, `supabase.spec.mjs` + `supabase-mock.mjs`, `test_kontrola.py`
- Testy: `npm test` (Node 48 + Python 22 + Playwright 280); Python potřebuje `pip install -r requirements.txt`

## Aktuální stav (2026-12-19)

- **Nasazená verze 10** (2026-11-22): Odhlásit jen toto zařízení, po chybě nebo 5 s smazání lokálně; událost `storage` odhlásí ostatní záložky. Meze v `HISTORIE.md`.
- **Neověřeno:** skutečný účet a Supabase (dělá správce: přihlásit PC i iPhone → na PC Odhlásit → iPhone po znovuotevření zůstává přihlášený, PC po F5 ne), skutečný Avast AntiTrack, WebKit na iPhonu.
- Data patří pracovnímu účtu správce (převod uzavřen 2026-11-19). 4 historické kalibrace s PDF, všechny propadlé.
- **Kontrola veřejného repa (2026-12-19):** neutralizováno (fiktivní SN v testu, bez názvů ostatních appek, `example.com`); **skript upozornění v2**: log a důvody uvádějí skupinu jen pořadím, ne názvem. Staré běhy „Kontrola kalibrací“ smazány 19. 12. (zůstal ověřovací dry_run 50536452252).
- **Čeká:** vyřízení žádosti na podporu GitHubu o odstranění 20 starých commitů z doby před zkrácením historie (seznam a podrobnosti v `kalibrace-interni`). Po vyřízení ověřit, že `gh api repos/vm73-prace/kalibrace/commits/12434aca3cdab9463192fbe80e53decfb7857315` vrací 404.

## Další kroky

- **Další krok (s nejbližší úpravou appky, ne samostatně; rozhodnutí správce 2026-11-22):** tlačítko **Odhlásit** na obrazovce výpadku se „Zkusit znovu“ (`catch` ve `start()`). Při tom pozor (zjištěno čtením kódu):
  - když se nenačte knihovna, je `sb` null → session smazat přímo přes `authStorage.removeItem(AUTH_KLIC)`, ne `signOut`,
  - při vypršeném tokenu nebo bez knihovny je tam `uzivatel` null a `odhlasen()` hned skončí → obrazovku po odhlášení překreslit zvlášť; přihlašovací formulář bez `sb` nefunguje,
  - testy: výpadek REST, vypršený token a výpadek, nenačtená knihovna; po obnovení serveru a F5 musí zůstat odhlášený.
- **Správce:** iPhone znovu přidat na plochu z https://vm73-prace.github.io/kalibrace/, ověřit protokol Otevřít/Sdílet, odeslat propadlé přístroje na kalibraci, pořadí skupin; později výměna SMTP za firemní účet. Pak v2 podle „Mimo rozsah v1“ v `ZADANI.md`.
- **Nápad:** Formulář Přidat kalibraci předvyplňuje laboratoř z poslední kalibrace jiného přístroje – zvážit předvyplnění z vlastní historie přístroje.
