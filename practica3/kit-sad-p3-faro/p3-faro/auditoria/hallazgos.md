# Auditoría de seguridad · Autoescuela Faro

**Auditor/a:** ✍️ Alfonso Roman Alconchel 
**Autorización:** firmada por la gerencia de la Autoescuela Faro el 11/1/2027.
**Alcance:** la red de servidores, solo dos máquinas: la web (10.80.1.10) y el servidor de datos (10.80.1.20).
Caja gris: se sabe qué máquinas hay, pero no cómo están configuradas. Sin tirar servicios, sin borrar ni cambiar nada.
La plataforma de teórica (balanceadores y nodos) **no** entra: se revisa aparte.

## Pruebas

Detrás de los dos puntos, **solo el dato**: sin la orden, sin la ruta y sin explicaciones.

- A2 · Fichero con datos de alumnos que se ve en la web: ✍️  alumnos-2026.csv

- A2 · Contraseña del usuario profesor en la web: ✍️ volante1

- A2 · Versión del servicio que contesta sin contraseña en datos: ✍️ 8.0.2

## Hallazgos

De más grave a menos (se ordenan moviendo filas enteras). La nota, con punto; la gravedad, con la palabra de su tramo.


| ID | Máquina | Qué pasa | CVSS | Gravedad |
|---|---|---|:-:|---|
| H4 | 10.80.1.20 | Redis escucha en el puerto 6390 sin contraseña: cualquiera en la red puede leer, modificar o borrar datos libremente | 9.8 | Crítica |
| H3 | 10.80.1.10 | La cuenta SSH profesor usa una contraseña de diccionario (volante1), exponiendo el acceso remoto al servidor web y sus documentos | 8.8 | Alta |
| H2 | 10.80.1.10 | Una ruta en robots.txt permite descargar sin autorización alumnos-2026.csv con datos personales de alumnos | 7.5 | Alta |
| H1 | 10.80.1.10 | 👀 Nginx dice su versión en la cabecera Server (nginx/1.26.3): el atacante sabe qué fallos buscar | 5.3 | Media |


## Recomendaciones

Una por hallazgo, en una línea: qué hay que cambiar.

- H1: 👀 `server_tokens off;` en Nginx.
- H2: ✍️ Sacar el .csv de la carpeta pública web, denegar su descarga en Nginx y quitar la ruta de robots.txt.
- H3: ✍️ Poner una clave fuerte a profesor (o pasar a clave SSH), activar Fail2ban y filtrar el acceso SSH con el cortafuegos.
- H4: ✍️ Poner requirepass con contraseña fuerte en Redis, hacer bind solo a la IP interna y cerrar el puerto 6390 desde fuera.



## El IDS que propongo

- Dónde: ✍️ NIDS en la red de los dos servidores (10.80.1.10 y 10.80.1.20) para ver el tráfico de fuera, y HIDS en los equipos para controlar logs y archivos.
- Cómo detecta: ✍️ Por firmas para pillar ataques conocidos sin falsas alarmas, y anomalías para ver cosas raras como descargas masivas.
- Qué hace: ✍️ Solo IDS para que avise sin cortar, porque un IPS mal ajustado puede dejar sin servicio a los alumnos por error.

## Resumen para la gerencia

✍️ Lo más grave es que cualquiera puede leer o borrar datos sin contraseña y hay un listado de alumnos accesible desde fuera. Si lo aprovechan, pueden robar esos datos o colarse en el sistema. El lunes hay que empezar por cerrar ese listado y poner contraseña a los datos, y luego reforzar las claves.