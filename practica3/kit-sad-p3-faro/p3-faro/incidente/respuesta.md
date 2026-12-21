# A6 · La respuesta al incidente

1. **Contener:** Identificado `kworkerd` (PID 2477) con `ps auxf` y conexión a `198.18.80.66:4444` con `ss -tunap`. Se detuvo el proceso y se eliminó el `crontab` de `profesor` (`crontab -r -u profesor`).
2. **Erradicar:** Eliminado el directorio oculto `/home/profesor/.local/.x` con el binario. En `/var/www/faro/subidas/` no había webshell activa (solo `dni-0001.jpg`).
3. **Recuperar:** Cambio de contraseña de `profesor` con `passwd profesor`.
4. **Comprobar:**
   - `pgrep -x kworkerd`: sin salida (`OK: sin kworkerd`).
   - `ss -tunap | grep 4444`: sin conexiones (`OK: sin 4444`).
   - `crontab -l -u profesor`: `no crontab for profesor`.
   - `curl http://localhost/`: `WEB:200`.
   - Prueba SSH desde `intruso` con `volante1`: `Permission denied, please try again.`.
   - Re-comprobación tras 5 minutos: sigue sin `kworkerd` ni puerto `4444`.
5. **Aprender:** Desactivar autenticación por contraseña SSH (usar claves), limitar SSH/Fail2ban, bloquear ejecución PHP en `/subidas/` y mantener servicios actualizados. Avisar a dirección/responsable del sistema y valorar notificación a la AEPD (si hay datos personales afectados) y denuncia si procede.
