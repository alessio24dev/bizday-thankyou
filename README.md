# bizday.it — pagina di ringraziamento

Pagina statica di chiusura/ringraziamento servita su **bizday.it**.

Hosting: **DigitalOcean App Platform** (Static Site, free tier) — il DNS resta su DigitalOcean.

## Contenuto
- `index.html` — pagina unica (HTML + CSS inline)
- `logo.png` — logo bizday

## Deploy
Static site su App Platform, sorgente questo repo (branch `main`).
Aggiornamento: push su `main` e ri-deploy dell'app (`doctl apps create-deployment <app-id>`).
