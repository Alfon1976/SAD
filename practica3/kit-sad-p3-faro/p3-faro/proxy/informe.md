# A8 · Una mañana en la secretaría (el informe de GoAccess: proxy/informe.html)

Los números cambian cada vez que se lanza `trafico`: escribe los tuyos.

- Peticiones en total: ✍️ 74 peticiones totales registradas (55 con código 200, 18 con código 403 y 1 con código 407).

- Quién ha navegado más: ✍️ (y en qué panel lo has visto)

**ana** con 25 peticiones frente a las 24 de **luis** (visto en el panel **Remote User**; además hay 25 peticiones sin autenticar `-` correspondientes a las pruebas previas y al aula transparente).

- Cuántas peticiones ha prohibido el proxy (403) y a qué sitios: ✍️

Se han bloqueado 18 peticiones con código 403 (panel **HTTP Status Codes** -> **4xx**): 10 a `http://www.redsocial.test/`, 6 a `http://apuestas.test/`, 1 a `http://cursos.test/` (desde el aula) y 1 a `http://cursos.test/rotondas.mp4` (por bloqueo de archivos de vídeo).

- La web más pedida: ✍️

`http://dgt.test/` con 25 peticiones directas (y 42 en total sumando sus subpáginas `senal-1.html`, `senal-2.html` y `senal-3.html`).

- Lo que le dirías a la gerencia (tres frases; piensa también en que el registro dice quién navega): ✍️

El uso principal de la conexión se destina a herramientas de trabajo de la autoescuela como `dgt.test` y `todotest.test`, mientras que el proxy ha bloqueado eficazmente 18 intentos de acceso a redes sociales, casas de apuestas, descargas de vídeo y páginas no autorizadas desde el aula. El filtrado transparente en el aula de teórica funciona de forma automática sin necesidad de configurar el equipo ni permitir que los alumnos lo desactiven. Por último, al registrar con nombres y apellidos qué páginas visita cada empleado (dato personal según el RGPD), es obligatorio informar previamente a la plantilla de este control y no conservar los registros más tiempo del estrictamente necesario.
