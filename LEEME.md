# Revista digital con efecto de hojear: guía paso a paso

Este paquete trae todo lo necesario para publicar la revista con efecto de pasar páginas y un QR que lleve directo a ella. No hace falta instalar nada: todo se hace desde el navegador y desde la web de GitHub.

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El visor de la revista (lo que verá el lector al escanear el QR). |
| `herramientas.html` | Convierte el PDF en imágenes ligeras y genera el código QR. |
| `LEEME.md` | Esta guía. |

---

## Paso 1. Convertir el PDF en páginas

1. Abre `herramientas.html` con doble clic (se abre en Chrome o Edge).
2. Pestaña **1 · Convertir PDF a páginas**: arrastra el PDF de la revista.
3. Escribe el título que aparecerá arriba del visor.
4. Deja las opciones recomendadas (WebP, 1600 px, calidad alta) y pulsa **Convertir y descargar paginas.zip**.
5. Descomprime `paginas.zip` (clic derecho → *Extraer todo*). Obtendrás una carpeta `paginas` con las imágenes y un archivo `paginas.json`.

> Si la revista tiene texto muy pequeño, usa 2000 px. Si pesa mucho para datos móviles (la herramienta te avisa), usa 1200 px o calidad normal.

## Paso 2. Crear el repositorio en GitHub

1. Entra a <https://github.com> e inicia sesión.
2. Arriba a la derecha: **+ → New repository**.
3. Nombre: por ejemplo `revista` (será parte de la dirección web).
4. Elige **Public**. GitHub Pages es gratuito en repositorios públicos; cualquiera con el enlace podrá ver la revista y sus archivos.
5. Pulsa **Create repository**.

## Paso 3. Subir los archivos

1. En el repositorio nuevo, pulsa **uploading an existing file** (o **Add file → Upload files**).
2. Arrastra a la vez:
   - `index.html`
   - la carpeta `paginas` completa (arrástrala como carpeta, no abras su contenido)
   - el PDF original renombrado como `revista.pdf`. Es opcional: activa el botón *Descargar PDF* y sirve de respaldo.
   - `herramientas.html`, si quieres tenerla a mano en línea. Es opcional.
3. Abajo, pulsa **Commit changes**.

> **Límites de la subida web de GitHub:** cada archivo puede pesar como máximo 25 MB y se suben hasta 100 archivos por tanda. Si la revista tiene más de 100 páginas, sube la carpeta `paginas` en dos tandas. Si el PDF pesa más de 25 MB, no lo subas: el visor funciona igual con las imágenes y solo desaparece el botón de descarga.

## Paso 4. Publicar con GitHub Pages

1. En el repositorio: **Settings → Pages** (menú izquierdo).
2. En *Build and deployment* → *Source*: **Deploy from a branch**.
3. *Branch*: **main** y carpeta **/ (root)** → **Save**.
4. Espera 1 o 2 minutos y recarga la página: arriba aparecerá la dirección pública, por ejemplo:
   `https://tuusuario.github.io/revista/`
5. Ábrela en la computadora y en tu celular para comprobar que todo funcione.

## Paso 5. Personalizar (opcional)

En GitHub, abre `index.html` y pulsa el lápiz ✏️ para editar:

- **Textos y opciones**, en el bloque `CONFIG` dentro del `<script>`:
  - `subtitulo`: por ejemplo `'Número 3 · Diciembre 2026'`
  - `descarga`: `false` si no quieres el botón de descarga
  - `sonido`: `false` para que empiece silenciado
  - `tapasDuras`: `false` si quieres que la portada se doble como hoja normal
  - `velocidad`: duración de la animación en milisegundos
- **Colores**, en el bloque `:root` al inicio del `<style>`: `--fondo`, `--fondo-2` y `--acento`.

Guarda con **Commit changes**. En 1 o 2 minutos se verá el cambio.

## Paso 6. Generar el nuevo código QR

1. Abre `herramientas.html` → pestaña **2 · Generar código QR**.
2. Pega la dirección de GitHub Pages del paso 4.
3. Descarga **SVG** para imprenta (se escala sin perder calidad) o **PNG** para presentaciones y redes.
4. **Antes de imprimir**, escanéalo con dos o tres celulares distintos (Android y iPhone).

Recomendaciones de impresión: al menos 2.5 × 2.5 cm, color oscuro sobre fondo blanco y con el margen blanco alrededor.

> **Por qué conviene este QR:** apunta a una dirección que tú controlas. Cuando salga el siguiente número solo reemplazas las páginas y el QR impreso sigue funcionando.

---

## Publicar un número nuevo con el mismo QR

1. Convierte el PDF nuevo con `herramientas.html` (paso 1).
2. En GitHub, sube la nueva carpeta `paginas` (y el nuevo `revista.pdf`) por encima de la anterior, con **Add file → Upload files** → **Commit changes**.
3. Listo. El archivo `paginas.json` lleva una marca de versión, así que los lectores ven el número nuevo sin que se les quede el anterior en caché.

> Si el número nuevo tiene menos páginas, las imágenes sobrantes del anterior se quedan en la carpeta pero no se muestran. Si quieres, puedes borrarlas desde GitHub.

**¿Quieres conservar los números anteriores?** Crea una carpeta por número (`numero-01/`, `numero-02/`…), cada una con su propio `index.html`, su carpeta `paginas` y su PDF. Cada número tendrá su dirección, por ejemplo `…/revista/numero-02/`.

## Enlazar a una página específica

Añade `#pagina=N` al final de la dirección. Por ejemplo, `https://tuusuario.github.io/revista/#pagina=12` abre directo en la página 12. Sirve para hacer un QR por artículo. Al hojear, la dirección del navegador se actualiza sola, así que el lector puede copiarla y compartir la página que está viendo.

## Qué puede hacer el lector

- Hojear arrastrando la esquina con el mouse o deslizando el dedo, con los botones ‹ › o con las flechas del teclado.
- Ver dos páginas en computadora o tableta horizontal, y una sola en el celular vertical.
- Saltar de página con la barra deslizante (en pantallas anchas).
- Usar la **lupa** para leer la página ampliada, con acercar y alejar.
- Activar o silenciar el **sonido de papel**.
- **Descargar el PDF** (si lo subiste) y ver la revista en **pantalla completa** (no disponible en iPhone, donde Safari no lo permite).

## Problemas comunes

| Síntoma | Solución |
|---|---|
| Sale "No se pudo abrir la revista" | Revisa que la carpeta se llame exactamente `paginas` y contenga `paginas.json`, y que esté junto a `index.html` (no dentro de otra carpeta). |
| GitHub Pages muestra error 404 | Espera unos minutos tras activar Pages; revisa que `index.html` esté en la raíz del repositorio y se llame así, en minúsculas. |
| Tarda mucho en abrir en el celular | Vuelve a convertir con 1200 px o calidad normal. Evita usar solo el PDF sin la carpeta `paginas`, porque así el celular tiene que convertirlo cada vez. |
| Se sigue viendo el número anterior | Recarga la página. Si persiste, confirma que también subiste el `paginas.json` nuevo. |
| El QR no lo lee algún celular | Usa un color más oscuro, imprímelo más grande o elige tolerancia *Alta*. |
| La página se ve en blanco en la red de la oficina | El visor carga sus librerías desde `cdn.jsdelivr.net`; si la red corporativa lo bloquea, pruébalo con datos móviles o pide que se permita ese dominio. |

---

**Componentes usados (gratuitos, código abierto):** StPageFlip (efecto de hojear, MIT) · PDF.js de Mozilla (lectura de PDF, Apache 2.0) · JSZip (MIT) · qrcode-generator (MIT).
