<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright 2026 the Selent Native contributors -->

# Experimento NCE con Super Mario Maker 2

Estado: **preparado, sin probar en un teléfono**. Primer juego del
experimento: Super Mario Maker 2 (title ID `010015100B514000`).
Teléfono de referencia: Huawei Nova 10, Snapdragon 778G, 8 GB RAM,
Android 13 / EMUI 13.0. El porteo AOT de este juego tardaba 45–60
minutos en ese teléfono; este experimento mide si NCE lo baja a
minutos.

## Lo que ya está verificado en el código (no hace falta activarlo)

NCE (native code execution) **ya viene activado por defecto**:

- `src/nx/runtime/settings.txt`: el ajuste `NCE`, clave `nce`,
  `only arm64-linux`, `int 0 1`, `default 1`. `arm64-linux` cubre
  Android arm64 (`src/nx/runtime/ini.c`: `only_here()`), así que en
  el Nova 10 (Android 13, API 33, arm64) el ajuste existe y vale 1.
- Con `nce=1` el recompile no genera código: escribe `<juego>.nce`
  con las palabras a parchear (SVC, TLS, contador, exclusivas) y el
  runtime mapea el juego en las direcciones del host y lo parchea al
  cargarlo (`src/nx/runtime/driver/recompile.c`: `nce_prepare()`,
  `docs/platforms/nx/nce.md`).
- Super Mario Maker 2 es apto: juego 64-bit, espacio de direcciones
  de 39 bits. Los tres rechazos de `nce_refused()`
  (`src/nx/runtime/nce/nce_patch.c`) no le aplican: no es 32-bit, la
  API es 33 (NCE pide 29, Android 10), y no es del espacio de 36
  bits (SDK anteriores a 2.0).
- El ajuste es **por juego**: está en la tabla `g_performance_ini`
  y el driver lee los ajustes propios del juego de su archivo
  `.picks` (`src/nx/runtime/options.c`: las picks del juego en :320-322,
  leídas por `picks_find()` :362-365; `launcher_picks()` :1087 es otra
  cosa: los `--launcher-picks=1` de la línea de comandos, no el archivo
  `.picks`). En el
  menú: la caja del juego → Ajustes propios → Rendimiento → NCE.
  La fila se muestra en inglés (los ajustes de runtime no están en
  el catálogo de traducción: `scripts/build-languages.py` solo
  extrae los ámbitos launcher/recompile/llvm; añadir la cadena al
  `.po` no rompería `build-languages.py --check`: solo sería un aviso de
  deriva (`po_drift`, `scripts/build-languages.py`:374-384; `--check`
  imprime los avisos y devuelve 0, :633-635).

## Por qué el porteo anterior tardó 45–60 minutos

O el porteo se hizo con una compilación anterior a NCE, o NCE
estaba en 0, o el tiempo estaba en las fases que NCE no quita: el
análisis del código (`nce_prepare()` decodifica todo el código en
un solo hilo), la copia de la RomFS y la preparación de shaders.
NCE quita la generación de código, no el análisis. Por eso el
experimento mide antes de prometer 5–10 minutos.

## Pasos en el teléfono

1. Compilar Selent Native desde este head, instalarla (llave nueva,
   no debug) y poner el Turnip como siempre.
2. En Selent Native, caja de Super Mario Maker 2 → Ajustes propios
   → Rendimiento → **NCE = On** (es el valor por defecto; verificar
   que está en On, no asumirlo).
3. **Forzar la recompilación**: R / Recompilar sobre el juego. Sin
   esto no hay prueba: un juego ya porteado en AOT tiene un stamp
   válido y Play no recompila nada.
4. Medir el tiempo desde que se toca Recompilar hasta que aparece
   `Built`. Anotar la línea del log: `NCE: N words to patch (...)`
   y que existe `recompiled/010015100B514000/010015100B514000.nce`.
   Si el log dice `NCE: nce=1, but ...: this recompile makes the
   code ahead of time (nce=0)`, NCE fue rechazado y cayó a AOT solo.
5. Jugar unos minutos y anotar: si arranca, FPS, tirones, y si se
   cierra. En el log, cada 600 presents, la línea `nce:` de
   `guest_stats` (`docs/platforms/nx/nce.md`: "Against the
   recompiled code") dice los outcalls, las lecturas del contador y
   los kicks.
6. Hacerlo enchufado y en modo Full (`background_recompile=full`),
   no en batería: en Gentle el recompile baja a 3 hilos.

## Si falla: vuelta a AOT

- Si el juego no arranca o se cierra: caja del juego → Ajustes
  propios → Rendimiento → **NCE = Off** → Recompilar. Eso vuelve
  al porteo AOT de 45–60 minutos, que ya funcionaba.
- Si el recompile NCE aborta con un error de `nce_prepare()` (por
  ejemplo, una palabra sin pool), es por diseño: el recompile
  termina y pide poner `nce=0`. Poner NCE en Off y recompilar de
  nuevo. No hay vuelta automática a AOT en ese caso.
- Si NCE no es estable en el Nova 10, el siguiente paso es el de
  `FASE5-PORTE-RAPIDO.md`: JIT-first o caché de unidades en disco,
  no más hilos.

## Límites conocidos (del propio `docs/platforms/nx/nce.md`)

- Solo juegos 64-bit; en Android exige API 29+ y espacio de 39
  bits. Módulos de ~200–300 MiB se rechazan.
- Depende de `TLS_SLOT_APP` libre: otra librería que use esa
  palabra rompe los stubs y apaga NCE.
- La red seccomp ("net") no está probada en Android.
- Los save states dependen de la base de direcciones: un save de
  una ejecución con otra base no vale.
- **Ninguna prueba corre en un dispositivo Android**: los objetos
  arm64 compilan y el resto es el teléfono el que lo muestra.
