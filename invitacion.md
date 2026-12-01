# Invitación XV · Mía — documentación

Proyecto personal de Dafcom (no relacionado con SuitESTENSA).

- **Link para compartir:** https://diegoflorio08.github.io/mis-xv-mia/
- **Repo:** https://github.com/diegoflorio08/mis-xv-mia (público)
- **Carpeta local:** `~/Documentos/fiesta15/` (es el repo git)
- **Hosting:** GitHub Pages, rama `main`, raíz del repo
- **Publicado:** 2026-12-01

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
2. **Contador** — días, horas, min, seg hasta `2027-01-08T21:30:00-03:00`, mini calendario de enero 2027 con el día 8 marcado (se arma por JS desde la fecha del evento) + botón que descarga un `.ics`.
3. **Cuándo y dónde** — fecha y hora (en grande), salón + Salón Blanco + dirección, estacionamiento incluido, puntualidad, botón a Google Maps y mapa embebido **abierto por defecto** (190 px de alto para que entre en la hoja).
4. **Dress code** — leyenda de colores reservados + dos círculos (rosa `#E0BBC4`, dorado `#BE9849`).
5. **Confirmación de asistencia** — formulario que envía por WhatsApp.
6. **Regalo** — texto del sobre (*Si además deseas hacerme un presente, te dejo mi alias para mayor comodidad.*, en un solo bloque a 27,2 px, bastante menor que la leyenda en script de 48 px) + desplegable con alias / a nombre de / cuenta y botón *Copiar alias*. Alias a 1.42 rem y datos a 1.18 rem para que se lean bien.
7. **Cierre** — fondo marrón con el nombre.

## Diseño

- Paleta tomada de `invitacion_mia_15.png` con ImageMagick:
  `#FBF8F8` (fondo) · `#F6EFEF` · `#E0BBC4` / `#C48C9B` (rosa) · `#BE9849` (oro) · `#6A4A3E` (títulos y botones) · `#4A3B32` (texto).
- Tipografías: Cormorant Garamond (texto) + Great Vibes (nombres), de Google Fonts, con fallback si no hay internet.
- Títulos de hoja: versalitas de 14 px con tracking `.36em` en `#6B3946` (más oscuro que el rosa base, para que no se pierdan sobre el fondo de flores).
- Columna tipo celular: `max-width:480px` centrada; secciones de `100svh` con `scroll-snap`.
- Fondos: `assets/cerezo.webp` (plantilla completa, sin texto) al 30 % de opacidad; 14 % en el cierre.
- Animaciones: 4–5 mariposas rosadas/doradas con aleteo + destellos dorados fijos y 9 brillos de fondo por hoja, todos en capas `pointer-events:none`. Se desactivan con `prefers-reduced-motion`.
- Meta `noindex,nofollow` (contiene dirección y alias).

## Formulario de asistencia

Campos: nombre completo, teléfono/WhatsApp, ¿podés asistir? (Sí/No), cantidad de personas (se oculta si elige "No"), restricción alimentaria y mensaje.

Funciona con link de WhatsApp (`wa.me`): arma el mensaje y lo abre precargado; el invitado toca *Enviar*.

```
var WHATSAPP = "5491162661119";   /* número de prueba: el de Dafcom */
```
Buscar esa línea en `index.html` (bloque `<script>` del final) para cambiar el número final.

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

- [ ] Reemplazar el número de prueba `5491162661119` por el número final que recibe las confirmaciones.
- [ ] Decidir si se quiere además copia por mail (Formspree) o envío automático (API de WhatsApp Business, paga).
