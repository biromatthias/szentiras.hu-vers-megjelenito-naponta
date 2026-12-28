# Szentírás – napi igevers

Node.js/Express szolgáltatás, amely naponta egy kiválasztott igeverset ad vissza a Szentírás.eu REST API-ból.

## Funkciók

- `GET /verse` JSON választ ad.
- Naponta új elemre lép a `data.json` listájában.
- Az aktuális indexet és dátumot a `log.json` tárolja.

## Követelmények

Node.js, npm, valamint Szentírás.eu API-kulcs.

## Telepítés

```bash
npm install express cors axios moment-timezone
```

## Konfiguráció és futtatás

```bash
export SZENTIRAS_API_KEY="..."
node app.js
```

A port a `PORT` változóval állítható. Az API-kulcsot a program `X-API-Key` fejlécként küldi.

## Fájlok

- `data.json` – igevers-hivatkozások
- `log.json` – utolsó index és dátum
- `app.js` – HTTP-szolgáltatás

## Ellenőrzés

```bash
node --check app.js
```

A bibliai szöveget a Szentírás.eu szolgáltatja.