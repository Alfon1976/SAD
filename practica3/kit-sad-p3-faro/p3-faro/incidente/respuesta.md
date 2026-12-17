# A6 · La respuesta al incidente

Cada paso, con la orden exacta que has usado y lo que has visto.

1. **Contener** Se ha identificado el proceso sospechoso kworkerd, ejecutado por el usuario profesor con PID 2477.

Orden utilizada:ps auxf

También se ha comprobado una conexión TCP establecida con 198.18.80.66:4444 mediante:
ss -tunap

Se han recogido evidencias antes de realizar la contención.
2. **Erradicar** Pendiente de realizar. Se debe localizar y documentar el malware simulado y los posibles mecanismos de persistencia antes de eliminarlo.
3. **Recuperar** Pendiente de realizar. Se revisarán las cuentas, contraseñas, servicios y medidas de seguridad del servidor.
4. **Comprobar** Pendiente de realizar. Se comprobará que el proceso kworkerd ya no existe, que no quedan conexiones sospechosas y que la página web sigue funcionando.
5. **Aprender** Se recomienda reforzar las contraseñas SSH, limitar los accesos, revisar los registros de Wazuh y mantener actualizados los servicios. Se debe informar al responsable de seguridad o administrador del sistema.
