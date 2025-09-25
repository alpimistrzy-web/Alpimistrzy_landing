# Alpimistrzy — SmartGarden-style Landing (Next.js + Tailwind + Netlify Forms)

## Szybki start (lokalnie)
```bash
npm i
npm run dev
# otwórz http://localhost:3000
```

## Budowa pod Netlify
Netlify rozpozna formularz najlepiej w statycznym eksporcie:
```bash
npm run build:netlify
# statyczne pliki w ./out
```

**netlify.toml** już ustawiony:
- `command = "npm run build:netlify"`
- `publish = "out"`

## Deploy na Netlify (Git)
1. Zrób repozytorium na GitHub i wypchnij projekt.
2. Na Netlify: **Add new site → Import from Git**.
3. Build command: `npm run build:netlify`, Publish dir: `out`.
4. Deploy.

## Netlify Forms
Formularz jest gotowy (name="Kontakt", data-netlify="true"). Pierwsze zgłoszenie pojawi się w **Forms → Kontakt**.
- Dodałem honeypot `bot-field` i `action="/thanks"` (strona podziękowania już jest).

## Struktura
- `pages/index.tsx` — landing
- `pages/thanks.tsx` — strona „Dziękujemy” po wysłaniu formularza
- `styles/globals.css` — Tailwind
- `public/images/*` — placeholdery

Powodzenia! ✌️
