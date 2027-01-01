# La Última Brasa · Recursos interactivos

Recursos digitales para la aventura de rol *La Última Brasa*, ambientada en Asteria. Los jugadores pueden abrir cada dispositivo directamente desde un navegador de ordenador, móvil o tablet.

> :warning: **Aviso**: Este README podría contener spoilers de la campaña. Sigue leyendo bajo tu propia responsabilidad.

## Contenido

| Archivo | Función |
| --- | --- |
| `index.html` | Página de acceso a los tres recursos. Es opcional usarla: cada puzzle dispone de su propio enlace. |
| `Arken_Camara_de_las_Resonancias.html` | Cámara de Arken: siete diapasones y tres fragmentos sonoros. |
| `Veyra_Camara_de_las_Resonancias.html` | Cámara de Veyra: cinco diapasones y dos fragmentos sonoros. |
| `Estacion_de_Transporte.html` | Estación universal: cinco diapasones, nueve posiciones y un portal. |
| `config.json` | Configuración central de las dos cámaras y de los destinos de la estación. |

Los recursos no necesitan librerías externas, cuentas de jugador, un servidor propio ni base de datos. Cada navegador ejecuta su propia partida: la configuración inicial es compartida, pero los movimientos, las notas pulsadas y el progreso no se sincronizan entre dispositivos. El sonido requiere una primera interacción con la página.

## Publicación en GitHub Pages

1. Crea un repositorio público, por ejemplo, `la-ultima-brasa`.
2. Clónalo en tu equipo (puedes usar GitHub Desktop). Si vas a crear el repositorio desde GitHub Desktop, usa **File → New repository** y, al publicarlo, desmarca la opción de mantenerlo privado.
3. Copia **el contenido** del paquete en la raíz del repositorio. Deben verse los HTML, `config.json`, `README.md`, `index.html` y `.nojekyll`, no un ZIP ni una carpeta contenedora adicional.
4. Haz commit en `main` y push a GitHub.
5. En GitHub, abre el repositorio y ve a **Settings → Pages**.
6. En **Build and deployment**, elige **Deploy from a branch**; selecciona `main` y `/(root)`, y pulsa **Save**.
7. Espera a que termine el despliegue. En la misma sección de Pages aparecerá el enlace publicado.

La dirección tendrá una forma similar a esta (sustituye `TU-USUARIO` y, si procede, el nombre del repositorio):

```text
https://TU-USUARIO.github.io/la-ultima-brasa/
https://TU-USUARIO.github.io/la-ultima-brasa/Veyra_Camara_de_las_Resonancias.html
https://TU-USUARIO.github.io/la-ultima-brasa/Arken_Camara_de_las_Resonancias.html
https://TU-USUARIO.github.io/la-ultima-brasa/Estacion_de_Transporte.html
```

Envía a los jugadores **el enlace de Pages al HTML correspondiente**, no la página de código del repositorio. Los enlaces no cambian cuando actualizas la configuración.

## Configuración de la partida

Edita `config.json` en GitHub o en el repositorio local. Guarda, haz commit y, si trabajas en local, push. GitHub Pages publicará la nueva versión. Una vez desplegada, pide a los jugadores que recarguen la página. Cada HTML vuelve a solicitar el JSON al cargar; no se actualiza una partida abierta en tiempo real.

### Cámaras de las Resonancias

Los bloques `arken` y `veyra` utilizan los mismos parámetros.

| Campo | Valores | Descripción |
| --- | --- | --- |
| `mode` | `"visual"`, `"audio"` | Luz y sonido, o solo sonido. |
| `speed` | `900`, `680`, `450` | Intervalo entre notas del desafío, en milisegundos. Lento, normal o rápido. |
| `generation` | `"melody"`, `"progressive"`, `"independent"` | Canto original, secuencia aleatoria acumulativa o secuencias aleatorias independientes. |
| `lengths` | Array de 3 enteros (Arken) o 2 (Veyra), de 1 a 12 | Notas por ronda de los modos aleatorios. En el acumulativo deben ir de menor a mayor (pueden repetirse). El modo canto usa sus longitudes originales. |
| `fixed` | `null` o array de secuencias | Si no es nulo, precede a `generation`. Debe contener una secuencia por ronda, con notas numeradas del 1 al 7 en Arken o del 1 al 5 en Veyra; de 1 a 12 notas por ronda. |
| `allowReplay` | `true`, `false` | Permite volver a escuchar antes de empezar a responder. |
| `finaleEnabled` | `true`, `false` | Activa la reproducción automática del canto final. |
| `resetId` | Texto, por ejemplo `"sesion-1"` | Identifica el registro local de finalización. Cambia este valor si deseas que una cámara que ya se había resuelto vuelva a comenzar en todos los dispositivos al recargar. Usa un identificador nuevo de hasta 64 letras ASCII, números, guiones o guiones bajos. |

El fichero se entrega con los cantos originales, luz y sonido, ritmo normal, repetición habilitada y canto final automático, como en las versiones offline. Los modos aleatorios generan sus propias secuencias en cada navegador; el canto original y el modo de secuencia fija presentan las mismas secuencias en todos los dispositivos.

Por ejemplo, para hacer más lenta la cámara de Veyra, cambia únicamente `veyra.speed` a `900`. El resto de los parámetros permanece intacto. Si algún jugador ya había registrado la cámara y quieres que deba repetirla con estos nuevos ajustes, cambia también su `resetId` a otro identificador.

### Estación de Transporte

La sección `transporte.available` controla qué destinos puede abrir un patrón correcto.

- `arken`: disponible (`true`) o no disponible (`false`).
- `veyra`: disponible (`true`) o no disponible (`false`).

La configuración inicial mantiene Arken deshabilitada y Veyra habilitada, tal y como en el HTML offline. El portal no depende de la estación de origen. Cuando la historia lo requiera, modifica el valor de disponibilidad correspondiente y publica el cambio. No se modifican los patrones ni las melodías originales.

Mantén `schemaVersion` en `1`. Respeta las comillas dobles de JSON, los tipos de datos y evita las comas tras el último elemento. Si el fichero no se puede cargar o contiene una configuración inválida para el recurso que se abre, el HTML publicado queda bloqueado con un aviso para recargar. Se evita así jugar con valores por defecto incorrectos.

## Acceso discreto de dirección

Los HTML mantienen las herramientas de pruebas y dirección ya existentes. Los cambios hechos desde ese panel afectan solo al navegador actual, hasta recargar. **Para que un cambio llegue a todos los jugadores, modifícalo en `config.json` y publícalo.** Los controles de dirección están ocultos por defecto; no constituyen una autenticación real ni protegen las soluciones del acceso al código fuente.

Comparte únicamente los enlaces de los recursos que correspondan a la sesión. No uses este repositorio público para guardar notas privadas, soluciones documentadas, fichas personales ni material que no deba ser accesible a terceros. La web y sus archivos publicados son públicos.

## Prueba local antes de publicar

Desde la raíz del repositorio, si tienes Python instalado:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000/` en el navegador. Si cambias `config.json`, recarga la página para probar los valores nuevos. El servidor solo es necesario para la prueba local, no para el despliegue en GitHub Pages. Abrir el HTML directamente con `file://` usa la configuración offline incorporada; no lee el JSON por las restricciones de los navegadores sobre archivos locales.

## Durante la partida

1. Abre o comparte el enlace del recurso correspondiente.
2. Si necesitas modificar algo, edita `config.json`.
3. Confirma los cambios mediante commit (y push, si trabajas desde GitHub Desktop).
4. Comprueba en **Actions** o **Settings → Pages** que el despliegue ha finalizado; puede tardar varios minutos.
5. Recarga el recurso y pide a los jugadores que también lo hagan.

Si no hay conexión, utiliza las copias offline originales. Si un cambio aún no se refleja, comprueba el estado del despliegue y recarga de nuevo cuando haya terminado.

## Referencia oficial

- [GitHub Pages: introducción](https://docs.github.com/es/pages/getting-started-with-github-pages/what-is-github-pages)
- [Configurar la fuente de publicación](https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
