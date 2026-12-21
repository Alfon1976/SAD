# A5 · Cadena de custodia · Autoescuela Faro

**Quién recoge:** Alfonso Roman Alconchel · **Dónde:** la máquina web (198.18.80.10 / 10.80.1.10)
· **Cómo:** `cp -p` para conservar fecha y permisos (y redirección `>` para `crontab -l -u profesor`), y `sha256sum copias/* > hashes.sha256` para calcular las huellas SHA-256.

| Evidencia | De dónde sale | Hora de la copia (UTC) | SHA-256 | Quién la tiene |
|---|---|---|---|---|
| `copias/access.log` | `/var/log/nginx/access.log` | `2026-12-21 16:48:XX` | `27365af06c9fbdd7d673ae8671797ebbaab842d81f126aac011b049dc7605e6e` | Alfonso Roman Alconchel |
| `copias/auth.log` | `/var/log/auth.log` | `2026-12-21 16:48:XX` | `39908c1b8a8f542dc2d73fed9806a63a972ee2f481ec6bcc332eeed901043bb6` | Alfonso Roman Alconchel |
| `copias/crontab-profesor.txt` | `crontab -l -u profesor` | `2026-12-21 16:48:XX` | `ca5c95b8633958750f7ad9ee08bc5eefc6bb29fe9c8874d6d84896f4ffc038f9` | Alfonso Roman Alconchel |
| `copias/foto-dni.php` | `/var/www/faro/subidas/foto-dni.php` | `2026-12-21 16:48:XX` | `7f132cd3059416d61807d2cf4dfdda86ef73d092213eb0f3a3dcb3d1fce9868b` | Alfonso Roman Alconchel |
| `copias/kworkerd` | `/home/profesor/.local/.x/kworkerd` | `2026-12-21 16:48:XX` | `51b87b4d7f928ede6b8815cb4728843928bf35ffb1456608d308a70631bb95d7` | Alfonso Roman Alconchel |

Comprobación: `cd /evidencias && sha256sum -c hashes.sha256` contesta:
`copias/access.log: OK`
`copias/auth.log: OK`
`copias/crontab-profesor.txt: OK`
`copias/foto-dni.php: OK`
`copias/kworkerd: OK`