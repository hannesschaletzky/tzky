# tzky

Die Startseite von [tzky.dev](https://tzky.dev): eine statische Seite, die auf die Projekte unter tzky
verweist. Kein Build, kein JavaScript, kein Tracking.

- `site/` – `index.html` und `404.html`, so wie sie ausgeliefert werden
- `deploy/Caddyfile` – Webserver im Container (Header, 404); TLS macht der Caddy in tzky-infra
- `.github/workflows/deploy.yml` – Image nach ghcr.io, dann `ssh deploy@server deploy tzky`

Lokal ansehen:

```sh
docker build -t tzky . && docker run --rm -p 8080:80 tzky
```

Ein neues Projekt kommt als Zeile in die Liste in `site/index.html`. Projekte mit `noindex`
(z. B. beach-bilanz, bis Einwilligungen für Fotos und Namen geklärt sind) hier nicht verlinken.
