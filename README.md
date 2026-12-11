# Arquero

Tensa el arco, calcula la parábola y acierta en todas las dianas. Niveles con viento y dianas que se mueven. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/arquero-pwa/

## Cómo se juega

Pon el dedo en cualquier sitio, arrastra hacia atrás para tensar el arco (la dirección marca el ángulo y la distancia la fuerza) y suelta para disparar. Acierta todas las dianas con las flechas que te dan: sin fallos consigues 3 estrellas. A partir del nivel 5 hay viento (la guía de puntos no lo tiene en cuenta) y desde el 6 las dianas se mueven. Se juega en horizontal.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- El progreso se guarda en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Sonidos sintetizados con Web Audio; gráficos dibujados en un `<canvas>`, sin imágenes.

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
