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

Aufbau: Auf allen Seiten steht „tzky“ hochkant am linken Rand und ist der Link zur Startseite, der Inhalt
steht rechts daneben. Der gemeinsame Stil liegt in `site/stil.css`.

Ein neues Projekt kommt als Paar aus `<dt>` (Name mit Link) und `<dd>` (ein Satz) in die Liste `.liste` in
`site/index.html`. beach-bilanz (beach.tzky.dev) ist verlinkt, bleibt aber `noindex`, bis die Einwilligungen für
Fotos und Namen geklärt sind. Dafür darf die robots.txt dort die Seite nicht sperren, sonst sieht Google das
`noindex` nicht.

Vorschaubild beim Teilen (`site/og.png`, 1200 × 630) und `site/apple-touch-icon.png` (180 × 180) entstehen aus den
Vorlagen in `vorschau/`. Nach einer Änderung neu erzeugen:

```sh
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$C" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --screenshot="$PWD/site/og.png" "file://$PWD/vorschau/og.html"
"$C" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=180,180 --screenshot="$PWD/site/apple-touch-icon.png" "file://$PWD/vorschau/icon.html"
```
