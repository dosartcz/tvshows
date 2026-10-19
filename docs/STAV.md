# Stav projektu TVShows.cz

Založeno 19. 10. 2026. Funkce a lokální spuštění popisuje `README.md`.

## Stav
- Next.js 14.2.35 (App Router), NextAuth v4, Turso / libSQL, nasazení přes Vercel z `main`.
- **Produkce nefunguje.** tvshows.vercel.app vrací 503 `MIDDLEWARE_RUNTIME_DEPRECATED`. Poslední úspěšné nasazení
  17. 5. 2026, všechna tři nasazení 27. 5. 2026 (`2809e19`, `79059b2`, `4dd1c90`) na Vercelu selhala. Příčinu zatím
  nikdo nezjišťoval (logy: `vercel inspect <deployment> --logs`, Vercel CLI potřebuje nový `vercel login`).

## Při další práci na projektu
- **Bezpečnostní záplata Next.js (říjen 2026)** – 14.x už opravy nedostává. Adam rozhodl 19. 10. 2026: řešit při
  dalších úpravách, ne samostatně. Podrobnosti: `_nastaveni/vystupy/2026-10-19-nextjs-inventura.md`.
  - Cíl: `next@15.5.28` (Maintenance LTS) a `eslint-config-next` na stejnou verzi. Zvážit rovnou `next@16.4.1`
    (Active LTS) – víc práce (`middleware.ts` → `proxy.ts`, Next 16 nemá `next lint`).
  - Dnes reálně neohrožený: nepoužívá Server Actions ani `use cache`, `sharp` není ve stromu závislostí.
  - Co přechod na 15 obnáší: codemod `npx @next/codemod upgrade`; App Router v Next 15 vyžaduje React 19;
    asynchronní `params` (26 souborů v `app/`, 11 route handlerů), 6× `cookies()`/`headers()`, 4× `generateMetadata`;
    Next 15 už výchozí necachuje `fetch` ani GET route handlery – projít místa s `revalidate`.
    `next-auth` 4.24.14 a `next-themes` Next 15 i React 19 podporují. Odhad 3–5 h včetně zjištění, proč padá Vercel.
- Lokální test: `.env.local` má prázdné `TURSO_DATABASE_URL`, takže aplikace jede nad lokálním `tvshows.db`.
  Testy nesmí volat placené API (`ANTHROPIC_API_KEY` při testu vynechat).

## Poznámky k úklidu (až bude čas)
- V gitu jsou `tvshows.db`, `tvshows.db-shm`, `tvshows.db-wal` (asi 15 MB) a deset souborů `.fuse_hidden…`.
- Dva konfiguráky: `next.config.js` (Next načte tento, s `images.remotePatterns`) a prázdný `next.config.mjs`.
- `README.md` uvádí proměnnou `TURSO_URL`, kód čte `TURSO_DATABASE_URL`.
- Projekt nemá `CLAUDE.md` s pravidly nasazení.
