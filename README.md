# Xarxes · Vòlei Sant Celoni

App del calendari de publicacions a xarxes, sense full de càlcul: les dades es guarden en un petit servidor gratuït de Cloudflare i tothom veu i edita el mateix des del mòbil o l'ordinador.

## 1. Servidor (Cloudflare, pla gratuït)
1. **Storage & Databases → KV → Create namespace** → nom `xarxes-volei`.
2. **Workers & Pages → Create → Worker** → nom `xarxes-volei` → Deploy.
3. **Edit code** → esborra-ho tot, enganxa `worker.js` → **Deploy**.
4. **Settings → Bindings → Add → KV namespace** → Variable name `DB` → namespace `xarxes-volei`.
5. **Settings → Variables and Secrets → Add** → Type **Secret** → Name `PIN` → el PIN de l'equip.
6. Copia l'URL del worker (`https://xarxes-volei.<compte>.workers.dev`).

La primera vegada que s'obri, el servidor es carrega amb les 153 publicacions de la temporada.

## 2. App
1. A `index.html`, enganxa l'URL a `const API_URL = "";`.
2. Puja `index.html`, `manifest.webmanifest` i `icon.svg` a GitHub (worker.js no cal) → **Settings → Pages → main / (root)**.
3. Al mòbil: obre l'enllaç → **Afegir a la pantalla d'inici**.

Per editar, l'app demana el PIN un cop per dispositiu.

Sense `API_URL` l'app també funciona, però en "mode local": els canvis només queden en aquell dispositiu.

## Còpia de seguretat
Botó **⬇ Descarregar còpia** (a baix de tot): baixa un CSV que s'obre amb Excel o Google Sheets.
