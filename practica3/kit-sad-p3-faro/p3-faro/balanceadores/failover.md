# A10 · El failover, cronometrado

| Prueba | Qué pasa (quién tiene la IP y por qué) | Sin servicio |
|---|---|---|
| Parar HAProxy en lb1 | El script `chk_haproxy` falla dos veces seguidas y le resta 60 de prioridad a lb1 (se queda en 90, por debajo de los 100 de lb2). Entonces lb2 pasa a MASTER y se queda con la IP 198.18.80.100. | Unos 2,5 s |
| Apagar lb1 (`docker compose stop lb1`) | lb2 deja de recibir los avisos de lb1; tras 3 segundos sin oírlo, se pone como MASTER y coge la IP 198.18.80.100. | 3,6 s |
| Encender lb1 otra vez | Al arrancar de nuevo y comprobar que HAProxy está activo, lb1 vuelve a tener prioridad 150 (gana a los 100 de lb2), recupera el rol de MASTER y la IP vuelve a él. | Casi nada (~0,2 s) |

La cuenta (con tu `advert_int` y la prioridad de lb2): 3 × 1 + (256 − 100) / 256 × 1 = 3,61 segundos (cuadra con lo que ha tardado en el cronómetro).
Dónde se ve quién es MASTER y cuándo ha cambiado: Con `ip -br -4 addr show internet` en cada balanceador se ve cuál tiene las dos IPs (la suya y la 198.18.80.100), y en `/var/log/keepalived_vrrp.log` salen las horas exactas en las que cada uno entra en `MASTER` o `BACKUP`.

