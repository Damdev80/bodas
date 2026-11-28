# Música de la boda

Lista organizada por momentos, con links exactos, duración y una hoja de cues para el DJ.

**62 canciones · 3 h 43 min · 5 momentos.**

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La lista interactiva. Ábrela con doble clic. Busca, marca confirmadas, imprime/PDF, copia para WhatsApp y descarga CSV. |
| `canciones.csv` | Lista completa para Google Sheets, el DJ o herramientas de importación. |
| `canciones-excel.csv` | Igual, pero con `;` para que Excel en español lo abra en columnas. |
| `lista-canciones.md` | La lista en texto, para leer o copiar rápido. |
| `GUION-DJ.md` | Hoja de cues: qué suena en cada momento, duración y notas técnicas. |
| `spotify/` | 5 CSV listos para importar a TuneMyMusic (una playlist por momento) + `todas.csv`. |
| `MP3/` | Las 62 canciones ya descargadas y editadas: 5 carpetas por momento, fade de entrada y salida, volumen parejo, portada, listas `.m3u8` y un reproductor de un clic. |
| `README.md` | Este archivo. |

## Cómo usar `index.html`

1. Haz doble clic en `index.html` (se abre en el navegador).
2. Revisa cada momento. Marca con ✓ las canciones que ya confirmaste; se guardan en ese navegador.
3. Usa los botones:
   - **Imprimir / PDF:** hoja limpia para el DJ (las casillas muestran lo confirmado).
   - **Copiar lista:** texto con links para pegar en WhatsApp.
   - **Descargar CSV:** la lista completa, con links, en formato compatible con Excel.
4. Los iconos de cada canción abren YouTube o buscan la canción en Spotify.

> Las marcas se guardan solo en el navegador donde las hiciste. El CSV y el PDF sí se comparten.

## Lo primero que debes decidir

1. **Entrada de la novia.** Tienes dos opciones que suman 6:05:
   - `Marcha nupcial + Hallelujah` (3:00), clásica.
   - `Oceans` en violín (3:05), instrumental/espiritual.

   Elige una, o usa la marcha para las damas/velo y `Oceans` para la novia. Ensaya el segundo exacto de entrada.

2. **Ceremonia.** 15 instrumentales suman 45:30. Si tu ceremonia dura 30–35 min, deja 10–12 y guarda el resto de relleno. Baja el volumen en los votos.

3. **Duplicados.** `Mi vida sin ti` y `Enamorados` estaban en llegada y en fiesta; `Entre tú y yo` estaba dos veces con links distintos. Se dejaron una sola vez para no repetir. Si las querías en la fiesta, muévelas.

4. **Versiones.** `Te amaré por mil años` es una versión/cover; `You Are the Reason` tiene dos versiones (3:29 y 1:30). Confirma cuál quieres.

5. **Salida de la ceremonia.** No hay una canción específica para la salida. Si quieres una, elige una alegre de la sección 05 o agrega otra.

6. **Brindis.** Está dentro de la música de ceremonia. Si quieres algo más movido, mueve una canción de la fiesta.

## Dónde meter la lista

### Opción A — YouTube / YouTube Music (lo más rápido)

- Ya tienes los links. Crea 5 playlists con estos nombres:
  `01 Llegada`, `02 Entrada`, `03 Ceremonia`, `04 Primer baile`, `05 Fotos y fiesta`.
- YouTube no tiene importación masiva oficial: se agregan una por una. La lista de texto te sirve para copiar/pegar.
- **Para el evento no lo recomiendo:** anuncios, autoplay y dependencia de internet. Si lo usas, descarga offline con Premium y desactiva el autoplay.
- Los links con `&list=RD...&start_radio=1` abren una radio automática, no la canción exacta. En esta lista guardé el link limpio `watch?v=ID`.

### Opción B — Spotify (recomendado para escuchar y compartir)

- Crea 5 playlists, una por momento, y compártelas con el DJ/planner.
- Para importar: entra a [TuneMyMusic](https://www.tunemymusic.com/), elige **Upload file** como origen y **Spotify** como destino. Sube uno de los CSV de `spotify/` y deja que arme la playlist. Repite con los 5.
- Si prefieres una sola playlist, usa `spotify/todas.csv`.
- Revisa el reporte de canciones no encontradas: los covers de violín/sax pueden no estar en Spotify o ser de otro artista. Revisa sobre todo entrada, ceremonia y primer baile.
- Para el evento, descarga las playlists offline y usa una cuenta Premium. Si el lugar no tiene buena señal, no dependas del streaming.

### Opción C — DJ / equipo de sonido (lo que realmente suena)

- Pregúntale al DJ:
  - ¿Trabajas con Spotify/YouTube o con archivos?
  - ¿Qué software usas (VirtualDJ, rekordbox, Serato, djay)?
  - ¿Hay internet estable en el lugar?
- Un DJ profesional no suele reproducir YouTube por calidad, anuncios y licencias. Pásale:
  - `GUION-DJ.md` y `canciones.csv` (o el PDF impreso),
  - las versiones exactas de entrada, ceremonia y primer baile,
  - idealmente los MP3 de esos 3 momentos en un USB,
  - una lista de canciones que **no** quieres.
- La sección de fiesta es una guía, no una orden rígida: deja que el DJ lea la pista.

### Opción D — Documento impreso / PDF

- Abre `index.html` → **Imprimir / PDF**. Sale una hoja limpia con casillas para el DJ.
- Lleva una copia impresa y otra en el celular. No confíes en una sola.

## MP3 editados (listos para laptop y USB)

En `MP3/` están las 62 canciones descargadas, editadas y ordenadas por momento. Esta es la copia que debe sonar en el evento.

### Reproductor de un clic

Abre `MP3/00-REPRODUCTOR.html` con doble clic. No hay que instalar nada: usa el navegador y los MP3 de la misma carpeta.

Verás 6 botones: **Llegada**, **Entrada A**, **Entrada B**, **Ceremonia**, **Primer baile** y **Fiesta**. Pulsas uno y suena toda la sección seguida, sin tocar canción por canción. Al terminar, se detiene y eliges el siguiente momento.

- `Espacio` = play/pausa · `←` `→` = canción anterior/siguiente · `↑` `↓` = volumen.
- También puedes pausar, retroceder o saltar con los botones.
- Funciona sin internet. Si copias la carpeta `MP3` al USB, el reproductor sigue funcionando.
- En la entrada, usa **A** o **B**, no las dos (salvo la versión combinada).

Si prefieres un reproductor normal, abre el `_LISTA.m3u8` de cada carpeta en VLC: hace lo mismo.

| Carpeta | Canciones | Fade entrada | Fade salida |
|---|---:|---:|---:|
| `01-Llegada` | 10 | 3 s | 6 s |
| `02-Entrada-novia` | 2 (A/B) | 2 s | 4 s |
| `03-Ceremonia` | 15 | 2.5 s | 5 s |
| `04-Primer-baile` | 1 | 1 s | 4 s |
| `05-Fotos-cena-fiesta` | 34 | 1 s | 4 s |

- **Entrada suave:** cada archivo arranca desde silencio y sube durante el tiempo indicado, sin golpe.
- **Salida suave:** cada archivo baja a silencio al final, sin corte seco.
- **Volumen parejo:** todo normalizado a −16 LUFS, pico máximo −1.5 dB. Ninguna canción brinca más que otra.
- **320 kbps, 44.1 kHz, estéreo**, con título, artista, álbum, número de pista y portada.
- Cada carpeta trae `_LISTA.m3u8` y `_LISTA.txt`. En la raíz están `00-TODAS.m3u8`, `_REPORTE.csv` y `LEEME.txt`.

Para el DJ:

1. Copia la carpeta `MP3` completa a la laptop y a un USB de respaldo.
2. Importa cada carpeta o su `_LISTA.m3u8`. Si usa crossfade automático, ponlo en **0 s** (o 1 s como máximo): el fade ya viene en el archivo.
3. No renombres los archivos: las listas `.m3u8` los buscan por nombre.
4. En la entrada de la novia, los archivos están marcados **A** y **B**. Suena uno, no los dos, salvo que hayan planeado la versión combinada.

> La calidad final depende del audio original de cada video de YouTube. Si tienes una copia propia en mejor calidad, reemplaza el archivo conservando el mismo nombre.

## Orden sugerido

| Momento | Música | Duración |
|---|---|---|
| Llegada de invitados | 10 canciones | 40:51 |
| Entrada de la novia | 1–2 canciones | 3:00–6:05 |
| Ceremonia, votos y brindis | 10–15 instrumentales | 30–45 min |
| Primer baile | `Que te quiero` | 4:03 |
| Fotos y comida | primeras 12 de la sección 05 | ~43 min |
| Fiesta | resto de la sección 05 | ~1 h 25 min |

## Checklist técnico

- [x] MP3 editados y organizados en `MP3/` (5 carpetas, con fade de entrada y salida).
- [x] Reproductor de un clic en `MP3/00-REPRODUCTOR.html` para sonar por momentos.
- [ ] Copiar `MP3/` a la laptop del DJ y al USB de respaldo.
- [ ] Probar los audios en el equipo del venue (cable, volumen, fade).
- [ ] Definir quién da play/stop en cada momento.
- [ ] Volumen: ceremonia bajo, brindis medio, fiesta alto.
- [ ] Crossfade del software en 0–1 s (los fades ya vienen en los MP3).
- [ ] Plan B: USB y teléfono con los MP3.
- [ ] Confirmar las versiones exactas con el DJ.
- [ ] Avisar al DJ de las canciones que **no** quieres.
- [ ] Llevar la lista impresa y el PDF en el celular.

## Notas sobre la lista

- La lista original tenía 65 links. Quedaron 62 canciones únicas: quité 3 repeticiones.
- Los links de YouTube son referencias. Para el evento, lo que suena debe ser un archivo de audio o una playlist descargada.
- Las duraciones son las de los videos de YouTube; pueden variar unos segundos según la versión.

## Cómo editar la lista

- **Fácil:** edita `canciones.csv` y pídeme que regenere `index.html`, el PDF y los CSV de Spotify.
- **Directo:** abre `index.html` con un editor y busca `const DATA =` cerca del final. Cada canción es un objeto con `title`, `artist`, `duration` (en segundos), `tags` y `note`.
