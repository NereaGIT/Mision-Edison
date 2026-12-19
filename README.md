# Misión Edison

Material para que un niño de 11 años aprenda a programar el robot **Edison V2** con **EdScratch**, el kit **EdCreate** y piezas **LEGO**.

| Parte | Archivo | Qué es |
|---|---|---|
| App para tablet | [`app/index.html`](app/index.html) | Retos, estrellas, mapa de misiones, EdCreate, simulador, "Mi robot" y ayuda. |
| Cuaderno imprimible | [`cuaderno/index.html`](cuaderno/index.html) | Cuaderno A4 de 23 páginas (retos de fácil a experto, EdCreate, LEGO, chuleta). |
| PDF del cuaderno (A4) | [`cuaderno/Mision-Edison-cuaderno-final.pdf`](cuaderno/Mision-Edison-cuaderno-final.pdf) | 23 páginas A4, listo para imprimir. |
| PDF del cuaderno (A5) | [`cuaderno/Mision-Edison-cuaderno-A5.pdf`](cuaderno/Mision-Edison-cuaderno-A5.pdf) | 48 páginas A5 (cada nivel empieza en hoja nueva). Para un librito: imprimir «como folleto» en A4 y doblar. |

Todo es HTML, CSS y JavaScript en un solo archivo por parte: **no hace falta instalar nada ni compilar**. Basta con abrir el archivo en un navegador.

## Ver la app en internet (GitHub Pages)

1. En GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
2. Al cabo de un minuto la web queda en **<https://nereagit.github.io/Mision-Edison/>** (repositorio público).
   - La raíz redirige a la app: `…/Mision-Edison/app/`
   - El cuaderno: `…/Mision-Edison/cuaderno/`
3. En la tablet: abrir esa dirección → menú del navegador → **«Añadir a pantalla de inicio»**.

Las estrellas se guardan en el navegador de la tablet (`localStorage`, clave `mision-edison-v2`). Si cambia la dirección de la web, el progreso empieza de cero.

## Cómo hacer cambios

### App (`app/index.html`)
- Los **retos** están en el array `R` (campos: `n` número, `l` nivel 1–4, `t` título, `i` dibujo, `m` misión, `h` pista, `s` superreto, `p` bloques de ejemplo, `lx` extra LEGO).
- Las **máquinas EdCreate** están en `MACH`, los **inventos** en `INV`.
- La pestaña **Ayuda** está al final del script (busca `Páginas oficiales de Edison`).
- Tras editar, abre el archivo en el navegador y comprueba que no hay errores en la consola (F12).

### Cuaderno (`cuaderno/index.html`)
- Cada página es una `<section class="page">` de tamaño A4. **Cada página debe medir como mucho 1123 px de alto**; si no, al imprimir se parte.
- Los dibujos son SVG generados con funciones auxiliares (`brick`, `beam`, `sideBot`, `frontBot`, `noria`…).
- **Versión A5:** es el mismo archivo abierto con `?a5` al final (`cuaderno/?a5`). Un script (`paginateA5`, en el `<head>`) reparte el contenido de cada hoja A4 en hojas A5, empieza cada nivel en hoja nueva y añade hojas «Mis notas» hasta un múltiplo de 4. No hay que mantener dos cuadernos: cualquier cambio sirve para los dos tamaños.
- Para el PDF: abrir en Chrome o Edge → Imprimir → **Guardar como PDF**, A4, sin márgenes, **sin encabezados ni pies**, con **gráficos de fondo** activados.

### El código QR de la portada
Apunta a <https://nereagit.github.io/Mision-Edison/>. Si la web cambia de dirección:
1. Generar un QR en SVG con la nueva dirección (cualquier generador de QR libre).
2. En `cuaderno/index.html`, sustituir el `<symbol id="qrapp" …>` por el nuevo y cambiar el texto de la clase `url` de la portada.
3. Volver a sacar el PDF.

## Datos del robot (para no olvidarlos)
- **Cargar programas (V2):** cable EdComm en la clavija de auriculares de la tablet y en el sensor de línea, volumen al máximo, pulsar el botón redondo una vez y luego «Program Edison».
- **Códigos de barras:** pulsar el botón redondo 3 veces con el código a la derecha del robot.
- Webs oficiales: <https://meetedison.com/edison-v2/> · <https://meetedison.com/edcreate/> · <https://www.edscratchapp.com/>

Edison, EdScratch y EdCreate son marcas de Microbric. Este proyecto es material casero, sin relación con la marca.
