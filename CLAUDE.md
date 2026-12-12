# Arquero: contexto del proyecto

Juego de tiro con arco en horizontal: se arrastra hacia atrás para tensar el arco, se suelta para disparar y hay que acertar todas las dianas con las flechas del nivel. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero, en horizontal** (a diferencia de los otros juegos, que son verticales). En vertical sale el aviso "Gira el móvil" con la opción "Jugar así". Áreas táctiles de 44 px; el `<canvas>` lleva `touch-action:none` para que arrastrar no desplace la página.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos.
- **Sin anuncios, analítica ni peticiones a terceros.** Sin fuente alojada: usa la del sistema.
- Textos de la interfaz en **español**.
- **Niveles deterministas** (`mulberry32` con semilla por nivel): el nivel N es igual en cualquier dispositivo. Las frases del gato usan `Math.random`, nunca el RNG de los niveles.
- Ayudas: guía de trayectoria, mascota y sonido, las tres activadas por defecto.

## Reglas del juego

- **Apuntar**: el dedo puede empezar en cualquier punto del lienzo. Vector de arrastre = inicio − actual; su dirección es el ángulo (entre −80° y +60°; negativo = hacia arriba) y su largo, dividido por `maxDrag()` (110–220 px CSS según pantalla), la fuerza 0–1. Con menos del 12 % no dispara.
- **Física**: mundo lógico de 1200×600, suelo en y=525. Gravedad `G=900`, velocidad máxima `VMAX=1250`, viento = `wind × WINDK(22)` de aceleración horizontal. Seis subpasos por fotograma; colisión por segmento contra círculo (no atraviesa dianas).
- **La guía de puntos solo tiene en cuenta la gravedad**, no el viento: calcularlo es parte del juego. Su largo (en segundos de vuelo) baja con el nivel: 1,1 s (1–4), 0,65 s (5–10), 0,38 s (11+).
- **Dianas**: anillos de 10/8/6/4/2 puntos (oro, rojo, azul, negro, blanco). Un acierto la tumba; los puntos son solo decorativos.
- **Flechas**: dianas + 3 hasta el nivel 9, + 2 del 10 al 19, + 1 a partir del 20.
- **Puntos y combo**: diana 10/8/6/4/2 según el anillo, manzana 10, botella 8, globo 5. Cada acierto seguido sube el combo (`S.run.combo`) y multiplica los puntos ×1, ×2, ×3, ×4 (`MAXMULT`); un fallo lo pone a 0. Al superar el nivel se suman 5 por flecha sobrante (`BONUS`). Con combo ≥ 2 se ve "Combo ×N" encima del arquero; el gato pasa de `happy` a `party` según sube y dice "¡Adiós combo!" si se rompe.
- **Récord**: `S.best[n-1]` guarda la mejor puntuación de cada nivel. La tarjeta final muestra puntos, bonus y "¡Nuevo récord!" o "Récord: N"; la pantalla de niveles lo muestra bajo las estrellas.
- **Estrellas**: 3 sin fallos, 2 con uno, 1 con más. Sin flechas y con dianas en pie: "¡Sin flechas!" y se repite.
- **Progresión** (`levelDef` → `genLevel`): 1–3 una diana fija; 4+ dos; 5+ viento (5 y 6 siempre; desde el 7, 20 % de niveles sin viento); 6+ dianas que suben y bajan; 7+ manzanas; 8+ botellas; 9+ tres objetivos; 10+ de lado a lado; 12+ globos; 16+ cuatro en los múltiplos de 3; 18+ en círculo. El radio baja de ~45 a 20 y el viento sube hasta 10.
- **Objetivos especiales** (campo `t` de cada objetivo: `diana`, `manzana`, `botella`, `globo`). Desde el nivel 7, cada objetivo tiene un 35 % de ser especial; el primero de los niveles 7, 8 y 12 es siempre el que se presenta (`SPECIAL`).
  - **Manzana** (r 16, +10) sobre un **espantapájaros**, que es un obstáculo (`scareObs`: cabeza, camisa, brazos y palo). Si la flecha da en él se queda clavada (`R.stuck`) y cuenta como fallo. Al acertar, la manzana cae con la flecha.
  - **Botella** (r 15, +8) sobre un poste. Al acertar se rompe en trozos verdes (`burst`) con ruido de cristal.
  - **Globo** (r 24, +5): movimiento `u`, sube de y=450 a 175 en 5–11 s, se desvanece arriba y vuelve a salir por abajo. Solo se puede reventar con opacidad ≥ 0,4 (`balloonAlpha`).
  - La cabecera dice "dianas" si solo hay dianas y "objetivos" si hay especiales.
- **Validación**: `canHit(x,y,viento,obstáculos)` también exige que el camino no atraviese ningún espantapájaros (`blocked`). Si algún objetivo queda tapado, `levelDef` genera el nivel otra vez con otra semilla (`att`, hasta 15 veces). Medido: niveles 1–300 en ~1 s en total, ninguno corto ni tapado. Los niveles 1–6 no cambiaron al añadir los especiales.
- **Validación (detalle)**: cada diana se comprueba en 24 puntos de su recorrido con `canHit()`, que despeja la velocidad para cada tiempo de vuelo (trayectoria con aceleración constante) y exige velocidad ≤ 95 % del máximo y ángulo permitido. También se exige que dos dianas no se solapen en los primeros 12 s. Medido: niveles 1–300 en 50 ms y ninguno se queda con menos dianas de las previstas.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA (`orientation: landscape`, `display: fullscreen`). |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos (diana con flecha). Los PNG se generan desde el SVG con `iconos.mjs` de la skill. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `arquero-`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`, `textContent` y `el.style` / `style.setProperty`. El juego se dibuja en `<canvas>`, que la CSP no restringe.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` (`arquero-v1`) se valida en `check()` y se reconstruye.
- Todo lo que cambie `S` empieza con `if(busy)return;`. `busy` está activo mientras vuela una flecha y durante la pausa antes de la tarjeta de victoria o derrota (`end()`).
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **constantes**: mundo, física, colores de los anillos.
- **niveles**: `mulberry32`, `posAt(diana,t)` (movimiento `v`/`h`/`c` con seno), `canHit`, `levelDef(n)`.
- **estado y guardado**: `S` = `{lvl, max, stars[], run:{lvl, hit[], used, miss}, opts:{guide,pet,sound}}`. `R` es la escena del nivel (dianas con su estado, flecha en vuelo, flechas clavadas, rastro, textos flotantes) y no se guarda. `startLevel(n, restore)` reanuda la ronda guardada si es de ese nivel y sigue abierta; si no, empieza de cero. Al ganar o perder la ronda terminada se queda en `S.run` y al cargar se descarta.
- **cabecera**: `hud()` y `fit()`. La cabecera flota sobre el lienzo con `pointer-events:none`; solo los botones y el gato reciben toques.
- **geometría del arquero**: `bow(ángulo,tensión)` da mano, culatín, puntas del arco y punta de la flecha (punto de salida).
- **lienzo**: `resize()` con `ResizeObserver`. Escala `min(ancho/1200, alto/600)`, centrado en horizontal y con el suelo abajo; cielo y hierba se extienden fuera del mundo.
- **física**: `step(dt)`; **disparo y resultado**: `shoot`, `onHit`, `onMiss`, `end`.
- **victoria y derrota**: `win`, `fail`, `intro` (frase del gato al empezar cada nivel, con las novedades).
- **apuntar**, **dibujo** (`draw`, `drawArrow`, `drawArcher`, `drawWind`), **botones**, **ajustes**, **mascota**, **sonido**, **arranque**.

## Escenarios, jefes y obstáculos

- **Escenarios** (`THEMES`, `themeOf(n)`): cambian cada 10 niveles: 1–10 pradera, 11–20 atardecer (sol grande bajo), 21–30 noche (luna, estrellas, arquero claro), 31–40 nieve (copos, viento a rachas con `gust(t)`, entre ~20 % y ~180 % del valor; la banderola y el texto "· rachas" lo muestran), 41–50 playa (mar con olas y palmera de decorado); después vuelven a empezar. Cada uno define cielo, colinas, suelo, sol, color de nubes y del arquero. El gato saluda al entrar en uno nuevo (`THEMESAY`).
- **Jefes** (`genBoss`): niveles 10, 20, 30… por turnos: torre de seis botellas sobre una mesa (`stand:0`, sin poste), racimo de cinco globos que suben juntos (`ox`/`oy` en `posAt`) y diana gigante (r 70) que aguanta 3 impactos (`hp`; los impactos van en `S.run.dmg`, con destello y puntos de vida encima). Flechas: impactos necesarios + 3. La tarjeta dice "¡Jefe del nivel N superado!" y la pantalla de niveles los marca como "jefe".
- **Obstáculos** (`makeObstacle`): muro (desde el 13), árbol (desde el 15) y molino (desde el 24); el nivel que los presenta lo lleva seguro y después aparecen en el 45 % de los niveles normales, en x 420–600. Las flechas se clavan en muros, árboles y espantapájaros (`R.stuck`); en las aspas del molino se parten. Las aspas (forma `m`) giran y no cuentan al validar (basta esperar a que pasen); el resto sí, con `canHit(..., obs)`. Los objetivos se colocan a más de 75 de un obstáculo (y fuera del alcance de las aspas).
- **Pájaro mensajero** (`stepBird`, `onGift`): desde el nivel 3, una vez por nivel entre los 4 y los 14 s cruza el cielo un pájaro azul con un saquito. Acertar al saquito (la flecha sigue volando) da 2 flechas (`S.run.extra`) y no cuenta como fallo ni rompe el combo. Al pájaro no se le puede dar. El saquito lleva un halo celeste que late. La primera vez que aparece, el gato dice "¡Dale al saquito del pájaro! Lleva flechas" (`S.seenBird` lo recuerda); después avisa solo el 40 % de las veces (`PH.bird`).
- **Cámara lenta** (`predict`): al disparar con un solo objetivo en pie, se simula la flecha; si va a tumbarlo, los últimos 0,15 s de vuelo van a ×0,25 (≈0,6 s reales; `SLOW_IN`, `SLOW_K`) con zoom 1,7 sobre la flecha desde 0,25 s antes (`ZOOM_IN`), y después 0,3 s a ×0,4 con zoom sobre el impacto. El usuario pidió que fuera corta y justo al final (`R.cam`, `R.hold`, `R.slow`). Con movimiento reducido no hay cámara lenta ni zoom.
- **Vibración** (`vib`, ajuste `opts.vib`, activada por defecto): 25 ms al acertar, patrón más largo en el centro o en el golpe final, 60 ms al chocar con un obstáculo, 12 ms al tensar al 100 % y triple al coger el regalo. Solo Android; en iPhone no existe.
- **Nubes que reaccionan**: si la flecha atraviesa una nube animal, se sacude, crece un poco y dice su sonido (`OUCH`: "¡Oink!", "¡Beee!"…), con un "puf".
- **Personalizar** (`LOOKS`, `S.look`, Ajustes → Personalizar): arco, plumas y cinta. Cada opción se desbloquea al reunir un total de estrellas (no se gastan). Al superar un nivel, si se desbloquea algo, sale un aviso. `check()` devuelve a la primera opción todo lo que no esté desbloqueado con las estrellas guardadas. La ventana deja ver al arquero a la izquierda.

## Nubes con forma de animal

`makeClouds(n)` da 6 nubes por nivel con su propio `mulberry32(n*131+5)` (no toca el RNG de los niveles): las dos primeras siempre son animales y el resto, animal en un 45 % de los casos y nube normal en el resto. Animales: cerdo, gato, conejo, oveja, pez, pájaro, elefante y búho cascarrabias (de frente, con el ceño fruncido), dibujados en `drawCloud` con elipses y triángulos blancos y detalles en `#a9cdee`. Miran hacia donde sopla el viento y van más rápido cuanto más fuerte es. Al empezar un nivel sin novedades, el gato comenta una de ellas el 40 % de las veces (`CLOUDSAY`).

## Mascota

Saluda y avisa de las novedades al empezar el nivel (viento, dianas que se mueven…); se alegra con cada acierto (con el color del anillo) y celebra el centro; tras un fallo dice "¡Por un pelo!" si pasó a menos de 30 unidades del borde, "Te has quedado corto" o "Te has pasado" según dónde cayó; avisa de la última flecha; celebra la victoria y se apena al quedarse sin flechas.

## Sonido

Crujido al tensar (cada 20 % de fuerza), chasquido de cuerda + silbido al soltar (más agudo con más fuerza), golpe seco al acertar (con campanita en el centro), golpe sordo en la hierba, arpegio de victoria, tres notas descendentes al perder. Medido en headless: pico 0,39.

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Tamaños: 844×390 (móvil en horizontal), 1000×700 y 390×844 (aviso de girar).
- Un nivel de cada escenario (10, 13, 24, 30, 35, 45 cubren jefes, obstáculos y los cinco paisajes). En headless, `navigator.vibrate` da un aviso "Blocked call… user hasn't tapped": es esperable sin toques reales.
- Para jugar en headless: un solucionador en Node que extrae `levelDef` del script y busca ángulo y fuerza para cada diana, y eventos `PointerEvent` sintéticos sobre `#cv` (el script envuelve `setPointerCapture` en `try` porque con punteros sintéticos lanza un error).

## Despliegue

Repositorio `arquero-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/arquero-pwa/`.

## Decisiones tomadas

- Arrastrar y soltar desde cualquier punto (no solo desde el muñeco): en el móvil el dedo taparía al arquero.
- Horizontal, porque las dianas necesitan distancia.
- Flechas limitadas con estrellas según los fallos.
- Sin botón de deshacer: en un juego de habilidad no tiene sentido. Reiniciar nivel pide doble toque si ya se disparó.
- Se queda en pantalla el rastro del último tiro para corregir el siguiente.
- Pantalla completa: botón `#bFull` (Fullscreen API + `screen.orientation.lock('landscape')`) solo en el navegador y si lo admite; en iPhone no existe para páginas y no aparece. El manifiesto usa `"display": "fullscreen"`, así que la app instalada no muestra barras.

## Ideas pendientes

- Reto del día: un nivel generado con la fecha como semilla, igual para todos, con récord del día y racha de días.
- Dianas que solo cuentan en el centro.
- Ajustar la dificultad del viento tras probarlo en el móvil.
- No usar personajes con derechos de autor (Angry Birds, etc.) en las nubes ni en otros dibujos: siempre diseños propios.
