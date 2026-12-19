# Staub & Schatten

Ein kleines Point-and-Click-Western-Abenteuer als statische Website. Die Szenen werden direkt mit Canvas-Pixelgrafik gezeichnet; es werden keine externen Game-Engines benötigt.

## Lokal starten
Öffne `index.html` im Browser oder starte einen lokalen Webserver im Projektordner, z. B.:
```bash
python -m http.server 8000
```

## Cloudflare Pages Deployment
1. Öffne Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Wähle dieses GitHub-Repository und den Branch `main`.
3. Framework preset: **None**.
4. Build command leer lassen; Build output directory: `/` (Repository-Wurzel).
5. Deploy ausführen. Bei jedem Push auf `main` wird automatisch neu deployed.

Die Anwendung ist vollständig statisch und benötigt weder Worker noch Datenbank oder Build-Schritt.
