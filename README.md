Szentírás napi igevers

Node.js/Express szolgáltatás, amely naponta egy bibliai igeverset ad vissza a Szentírás.eu REST API-ból.

Követelmények: Node.js 18+, express, cors, axios, moment-timezone és Szentírás.eu API-kulcs.

Futtatás:
export SZENTIRAS_API_KEY="..."
node app.js

A PORT változóval állítható a port. A hivatkozások a data.json, az állapot a log.json fájlban van. A GET /verse JSON választ ad. A kulcsot X-API-Key fejlécként küldi. Ellenőrzés: node --check app.js.

A bibliai szöveget a Szentírás.eu szolgáltatja.