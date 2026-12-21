# A6 · Línea temporal del incidente · horas en UTC (las de los registros de la web)

| Hora (UTC) | Qué pasa | De dónde sale |
|---|---|---|
| No consta en log | Primer intento de entrar por SSH desde 198.18.80.66 | `/var/log/auth.log` (no aparece la IP; solo 10.80.1.50 y 0.0.0.0) |
| No consta en log | Empieza la fuerza bruta contra el usuario profesor | `/var/log/auth.log` (sin registros de 198.18.80.66) |
| No consta en log | Primera entrada como profesor desde 198.18.80.66 | `/var/log/auth.log` (sin registros de 198.18.80.66) |
| No consta / sin copia | Se crea la webshell | `/var/www/faro/subidas/` solo contiene `dni-0001.jpg` (2026-12-14 15:51:01 UTC) |
| No consta en log | Primera orden por la webshell | `/var/log/nginx/access.log` (sin líneas con `cmd=`) |
| 2026-12-17 12:50:13 | Recogida de lo volátil y de las copias | `incidente/fecha_ataque.txt` |

Lo que no lleva hora (y por qué): el `crontab` del usuario no registra cuándo se modificó, y `ss -tunap` indica que una conexión está activa en el momento de consultar, no desde cuándo empezó.
