# CR7 (SIU) - port a PSXFunkin

Port del mod de Psych Engine "CR7 / SIU" (1 cancion: `cr7`) a PSXFunkin.
Aparece en el menu **MODS** como "CR7 SIU" (easy / normal / hard).

## Instalar en tu repo
Copia el contenido de este zip encima de tu repo (respetando las carpetas). Si tu repo
NO es identico al snapshot que use, en vez de sobrescribir los archivos modificados
(Makefile, Makefile.tim/.toh/.mus, overlay.ld, funkin.xml, src/boot/stage.c/.h,
src/boot/stagedef_disc1.h, src/menu/menu.c) ejecuta, desde la raiz de tu repo:

    python3 tools/cr7port/apply_patch.py

Hace las mismas ediciones (es idempotente) y avisa si no encuentra algun ancla.
Tambien hay `cr7_psx_port.patch` (git apply).

## Compilar
Igual que siempre (ver COMPILE.md): `make clean && make`. Necesitas PsyQ en `mips/psyq`.

## Archivos nuevos
- src/cr7/cr7.c, cr7.h ............ semana/stage (eventos, letras, flashes, health drain)
- src/character/cristiano.c ....... personaje oponente (+ cristiano_frames.h generado)
- iso/cristiano/*.png ............. sprites 8bpp (256 colores)
- iso/cr7/back0.png, hud1.png ..... estadio e iconos/barra de vida
- iso/chart/cr7*.json ............. charts originales (easy/normal/hard)
- iso/music/cr7/ .................. Inst.ogg, Voices.ogg, cr7.txt (-> XA con funkinmuspak)
- tools/cr7port/convert_cr7.py .... conversor reproducible desde el mod original

## Que se porto y que cambio
- Cancion, chart y 3 dificultades: igual (200 BPM, 480 notas).
- Cristiano: 13 frames unicos, idle + 4 direcciones, reescalados a 256 colores.
- Estadio: fondo con parallax.
- Flashes blancos: 10, en los tiempos originales.
- Letras ("este partido voy a ganar...") con la fuente bold del juego; durante esa
  parte Cristiano se oculta y se esconde la barra de vida (se restaura al volver).
- Health drain: el oponente quita vida por nota (mismas cifras).
- NO portado: personaje "liricas" (sprite 8192x8192, no cabe en VRAM; sustituido por
  texto), zooms con tween, camera bumps extra, middlescroll/fades finales, scripts
  movecam/noteMoveOnPress, video cr7.mp4 (no se usa en el mod), BF->GF swap.
- Se agrego `stage.hide_hud` al engine (stage.h/stage.c) para esconder la barra.

## Sin probar en hardware
No tenia PsyQ ni emulador: las herramientas de assets corrieron bien y el codigo paso
chequeo de sintaxis, pero no lo compile/enlace ni lo corri. Si algo falla al compilar,
pasame el error.
