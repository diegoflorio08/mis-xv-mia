# Invitación XV · Mía — documentación

Proyecto personal de Dafcom (no relacionado con SuitESTENSA).

- **Link para compartir (principal):** https://invitacionfiesta-xv-mia.netlify.app — Netlify, sin el nombre de usuario
- **Link alternativo:** https://diegoflorio08.github.io/mis-xv-mia/ (GitHub Pages, rama `main`)
- **Repo:** https://github.com/diegoflorio08/mis-xv-mia (público)
- **Carpeta local:** `~/Documentos/fiesta15/` (es el repo git)
- **Hosting:** Netlify Drop como principal; GitHub Pages queda como respaldo
- **Publicado:** 2026-12-01 · última actualización de contenido: 2026-12-02 (ver `git log` y el historial al final)

## Evento

| Dato | Valor |
|---|---|
| Festejada | Mía Florio |
| Fecha | viernes 8 de enero de 2027 |
| Hora | 21:30 hs |
| Lugar | Salón Golf Club Eventos, Salón Blanco — Camino de Cintura 9051, 9 de Abril (estacionamiento incluido) |
| Dress code | Elegante (rosa y dorado reservados para la quinceañera) |
| Alias regalo | `mia.florio19` · a nombre de Mia Florio · cuenta Mercadopago |

## Archivos

```
index.html            todo el sitio (HTML + CSS + JS, sin librerías)
og.jpg                1200x630, miniatura que muestra WhatsApp al compartir
assets/cerezo.webp     plantilla de flores (fondo de cada hoja) 38 KB
assets/si-supieras.mp3 Si supieras · 4:47 · 96 kbps · 3,3 MB
assets/mia2.webp      retrato de Mía, 1000x1333, 308 KB
assets/invitacion_mia_15.png   tarjeta original (referencia, 980 KB)
assets/sobre_virtual_mia.png   sobre original (referencia, 709 KB)
.nojekyll             evita el procesado Jekyll de GitHub Pages
```

Sin usar (restos de la versión con recortes de ramas, se pueden borrar): `assets/rama-izq|der|abajo.png` y `.webp` — 602 KB que no descarga nadie.

## Estructura (8 pantallas, scroll por secciones)

1. **Portada** — MIS XV AÑOS / Mía / frase / fecha.
1b. **Foto** — retrato de Mía sin marco, con los bordes difuminados hacia el fondo de flores (`mask-image` radial); se achica sola para entrar en la pantalla (máx. 70 % del alto).
   > Se probó llevarla a la hoja del contador (compartir pantalla con "Falta cada vez menos"): con la foto a 46 % del alto el contenido medía 898 px sobre una pantalla de 757, el botón *Agregar al calendario* quedaba cortado y, si la foto absorbe el espacio libre (`flex:1`), queda muy chica (97–130 px de ancho). **Descartado**: la foto sigue en su propia hoja.
2. **Contador** — días, horas, min, seg hasta `2027-01-08T21:30:00-03:00`, mini calendario de enero 2027 con el día 8 marcado (se arma por JS desde la fecha del evento) + botón que descarga un `.ics`.
3. **Cuándo y dónde** — fecha y hora (en grande), salón + Salón Blanco + dirección, estacionamiento incluido, puntualidad, botón a Google Maps y mapa embebido **abierto por defecto** (190 px de alto para que entre en la hoja).
4. **Dress code** — leyenda de colores reservados + dos círculos (rosa `#E0BBC4`, dorado `#BE9849`).
5. **Confirmación de asistencia** — formulario que envía por WhatsApp.
6. **Regalo** — texto del sobre (*Si además deseas hacerme un presente, te dejo mi alias para mayor comodidad.*, en un solo bloque a 27,2 px, bastante menor que la leyenda en script de 48 px) + desplegable con alias / a nombre de / cuenta y botón *Copiar alias*. Alias en Cormorant 1,4 rem / peso 500 y datos a 1,18 rem.
7. **Cierre** — fondo marrón con el nombre.

## Diseño

- Paleta tomada de `invitacion_mia_15.png` con ImageMagick:
  `#FBF8F8` (fondo) · `#F6EFEF` · `#E0BBC4` / `#C48C9B` (rosa) · `#BE9849` (oro) · `#5D3F33` (borgona: bordes y botones sólidos) · `#4A2331` (texto oscuro, títulos y botones) · `#4A3B32` (texto).
- Tipografías: Cormorant Garamond (texto) + Great Vibes (nombres), de Google Fonts, con fallback si no hay internet.
- Títulos de hoja: versalitas de 14 px, peso 500, tracking `.30em`, color `#4A2331`. (Antes: peso 400, tracking `.36em`, `#6B3946`; se veían tenues sobre las flores.)
- Columna tipo celular: `max-width:480px` centrada; secciones de `100svh` con `scroll-snap`.
- Fondos: `assets/cerezo.webp` (plantilla completa, sin texto) al 30 % de opacidad; 14 % en el cierre.
- Animaciones: 4–5 mariposas rosadas/doradas con aleteo + destellos dorados fijos y 9 brillos de fondo por hoja, todos en capas `pointer-events:none`. Se desactivan con `prefers-reduced-motion`.
- Meta `noindex,nofollow` (contiene dirección y alias).

## Legibilidad (ajustes del 2026-12-01)

Problema: los textos se "fundían" con el fondo de flores. El contraste medido del título original ya era bueno (8,1:1), así que la pérdida de legibilidad venía del **peso fino + tracking muy abierto + 14 px** sobre un fondo con mucho detalle.

| Elemento | Antes | Ahora |
|---|---|---|
| `.titulo` (títulos de hoja) | `#6B3946` · peso 400 · `.36em` | `#4A2331` (**V1**) · peso 500 · `.30em` |
| `.btn` y `summary` (botones) | `var(--borgona)` `#5D3F33` | `#4A2331` · peso 500 · tracking `.22em` |
| `.alias-texto` (leyenda del sobre) | `#5D3F33` | `#4A2331` |
| `.datos-lista #alias` | Cormorant 1,42 rem / 500 | Cormorant 1,4 rem / 500 + `lining-nums` + tracking `.04em` |
| Dress code: *Elegante* | `clamp(2.2rem,11vw,3.4rem)` | `clamp(2.6rem,12.5vw,4rem)` |
| Dress code: frase | 1,05 rem · `#5F4742` | 1,25 rem · `#4A2331` |
| Dress code: leyenda | 0,95 rem · `#6a4a3e` | 1,15 rem · `#4A2331` |
| Dress code: título | 0,88 rem | 1,0 rem (solo en esa hoja) |

Decisiones tomadas:

- **Color "V1" `#4A2331`** elegido entre varias opciones por contraste (11,3:1) y por mantener el tono rosa de la invitación. Se probó dorado: el oro de la paleta (`#BE9849`) da 2,3:1 (ilegible) y el mejor dorado oscuro (`#7A5A22`) llega a 5,4:1, pero se descartó por perder el aire romántico.
- **Alias**: se probó sans del sistema (máx. claridad: en Cormorant el `1` se lee como `l`), pero se prefirió la coherencia tipográfica con *Mia Florio* / *Mercadopago*. Queda **Cormorant 1,4 rem / 500 + `lining-nums`**: mejora el peso, aunque el `1` sigue siendo ambiguo. Si se necesita claridad total, volver a `system-ui` en `.datos-lista #alias`.
- **Dress code**: se escaló ±20 % todo el texto de la hoja en la misma proporción; verificado que sigue entrando en una pantalla a 390 px de ancho (alto del contenido = alto de la hoja, sin recortes). Los círculos de color quedaron en 58 px.
- Verificación de cortes: con 390 px de ancho los 6 títulos y los 5 botones entran en una sola línea.
- Los intentos con la foto compartiendo hoja con el contador se descartaron (ver 1b).

Capturas de referencia en `~/Descargas/`: `comparacion_titulos.png`, `comparacion_titulos_dorado.png`, `alias_fuentes.png`, `alias_pesos.png`, `alias_serif_B.png`, `botones_titulos.png`, `dress_code.png`.

## Formulario de asistencia

Campos: nombre completo, teléfono/WhatsApp, ¿podés asistir? (Sí/No), cantidad de personas (se oculta si elige "No"), restricción alimentaria y mensaje.

Funciona con link de WhatsApp (`wa.me`): arma el mensaje y lo abre precargado; el invitado toca *Enviar*.

```
var WHATSAPP = "5491156323221";   /* número que recibe las confirmaciones */
```
Buscar esa línea en `index.html` (bloque `<script>` del final) para cambiarlo.

## Música

- `assets/si-supieras.mp3` — *Si supieras*, 4:47, 96 kbps, 3,3 MB. Normalizado a −16 LUFS, fundido de entrada de 1,5 s y de salida de 5 s.
- Botón ♫ fijo arriba a la derecha (`.musica`, 44 px). En escritorio queda dentro de la columna del celular, no pegado al borde de la pantalla.
- Los navegadores no dejan que suene sola: el código la intenta al cargar y, si la bloquean, arranca con el **primer toque** en cualquier parte de la página. El botón pausa/reanuda, y cuando el tema termina no vuelve a arrancar solo.
- Volumen inicial 0,6. El ícono late suavemente mientras suena (se desactiva con `prefers-reduced-motion`).

## Cómo actualizar

```bash
cd ~/Documentos/fiesta15
# editar index.html
git add -A && git commit -m "cambio" && git push
```
GitHub Pages republica en ~1 minuto en el mismo link. Nunca hay que reenviar archivos.

## Punto cero (backup)

Estado publicado el 2026-12-01, commit `b0d777a`. Para volver a él:

```bash
cd ~/Documentos/fiesta15
git checkout punto-cero            # solo mirar
git reset --hard punto-cero        # volver y descartar cambios posteriores
```

- Tag git `punto-cero` (local y en GitHub).
- Snapshot completo, incluye `.git`: `~/Documentos/backups/fiesta15_punto_cero_2026-12-01.tar.gz`.
  Restaurar si se rompe el repo: `tar xzf …tar.gz -C ~/Documentos/`
- El tag no se mueve: los cambios nuevos van sobre `main` y `punto-cero` sigue apuntando al estado original.


## Configuración inicial de la cuenta (hecho 2026-12-01)

- GitHub CLI instalado sin sudo en `~/.local/bin/gh` (v2.83.2), autenticado como `diegoflorio08`, con `gh auth setup-git` para que `git push` use esas credenciales.
- Pages activado por API: `gh api --method POST repos/diegoflorio08/mis-xv-mia/pages -f "source[branch]=main" -f "source[path]=/"`.

## Pendientes

- [x] Número de WhatsApp definitivo cargado: `5491156323221` (2026-12-01). Hoy se probaron dos números antes de este: `5491162661119` (prueba) y `5491166030361`; el vigente es sólo el último.
- [ ] Decidir si se quiere además copia por mail (Formspree) o envío automático (API de WhatsApp Business, paga).
- [ ] Opcional: subir los círculos de color del Dress code de 58 a 64 px para acompañar el texto más grande.
- [ ] Opcional: borrar los restos `assets/rama-*.png|webp` (602 KB sin uso).

## Bitácora (todo lo de este proyecto se anota acá, no en el diario de SuitESTENSA)

### 2026-12-01 · ajustes de legibilidad y número de confirmaciones

**Contexto:** la invitación ya estaba publicada. Los textos se veían tenues sobre el fondo de flores y el alias era difícil de leer.

1. **Foto compartiendo hoja con el contador** — se intentó mover el retrato a la hoja de "Falta cada vez menos". No servía: 898 px de contenido sobre una pantalla de 757, y al hacerla flexible quedaba de 97–130 px de ancho. **Revertido**: la foto sigue en su hoja (commit `e8e4eb2` es el estado válido).
2. **Títulos** — se compararon 3 variantes (actual, V1 rosa `#4A2331`, V2 tinta `#3E2E27`) y 4 dorados. Elegido **V1**; descartado el oro puro de la paleta (2,3:1) y el mejor dorado (`#7A5A22`, 5,4:1) por perder el tono romántico. Aplicado a los 6 títulos con peso 500 y tracking `.30em`.
3. **Botones** — mismo color V1 y peso 500 en `.btn` y en el desplegable *Ver alias y datos*.
4. **Alias** — se probó sans del sistema (clara, sin ambigüedad `1`/`l`) y también serif en 600. Decisión final: **Cormorant 1,4 rem / 500 + `lining-nums`**, por coherencia con *Mia Florio* y *Mercadopago*; queda anotado que el `1` sigue siendo ambiguo.
5. **Leyenda del sobre** — de `#5D3F33` a `#4A2331`.
6. **Dress code** — todo el texto escalado ±20 % en la misma proporción, incluidas las dos líneas chicas; verificado que entra en una pantalla a 390 px.
7. **WhatsApp** — se cambió tres veces el mismo día: `5491162661119` (prueba) → `5491166030361` → **`5491156323221`** (vigente).

Commits de la sesión:

```
61591b5 Titulos y botones con color V1, alias en serif legible y Dress code escalado
7a430b0 Numero de WhatsApp definitivo 5491166030361
63cae1b Cambia el WhatsApp de confirmaciones a 5491156323221
236dc3d Documenta los ajustes de legibilidad en invitacion.md
```

**Método de verificación usado:** render con `chromium --headless` (capturas a 500 px de ancho) y medición de layout desde la propia página con un `<script>` inyectado en una copia temporal (`*_test.html`), que devuelve altos y anchos en un `<pre>` leído con `--dump-dom`. Para simular 390 px se forzó `html{width:390px}`, porque el headless no baja de 500 px de ancho de ventana.

Capturas de referencia en `~/Descargas/`: `comparacion_titulos.png`, `comparacion_titulos_dorado.png`, `alias_fuentes.png`, `alias_pesos.png`, `alias_serif_B.png`, `botones_titulos.png`, `dress_code.png`.

### 2026-12-02 · segunda URL (Netlify) sin el nombre de usuario

**Motivo:** el link de GitHub Pages arranca con `diegoflorio08`, y se quería una URL neutra para mandar por WhatsApp.

**Sitio nuevo (principal):** `https://invitacionfiesta-xv-mia.netlify.app`
- Publicado con **Netlify Drop** (arrastrar carpeta / zip), sin repo conectado → se actualiza a mano desde **Deploys → Drop new files**.
- El `og:image` del `index.html` apunta a esta URL (absoluta), así que la vista previa de WhatsApp usa el `og.jpg` de Netlify.
- **Trampa encontrada:** el sitio de Drop quedó con *"protected by Netlify team login"* (HTTP **401** con redirect a `app.netlify.com/edge-access`). Se resolvió dejando el acceso en **Public** (Access & security / reclamar el sitio). Verificar siempre con `curl -o /dev/null -w "%{http_code}"` → tiene que dar **200**.
- El nombre random que asigna Drop deja de existir al cambiarlo: no hay redirect.

**Sitio viejo (respaldo):** `https://diegoflorio08.github.io/mis-xv-mia/` — se mantiene arriba como espejo.

**Paquete de deploy:** carpeta con `index.html` en la raíz + `assets/` + `og.jpg` (~6 MB). Se generó en `/tmp/opencode/xv-mia-deploy/` y `/tmp/opencode/xv-mia-netlify.zip` (temporal: si se borra, se reconstruye copiando esos 3 ítems del repo).
