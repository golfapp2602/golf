# Notas para seguir trabajando en la app

App web personal de golf: tarjeta de golpes, hándicap, análisis y recorrido del Club de Golf Vallromanes.

- **App publicada:** https://golfapp2602.github.io/golf/
- **Repositorio:** https://github.com/golfapp2602/golf
- **Versión privada en Claude** (aparte, no está en este repositorio): https://claude.ai/artifact/HwxrJqVMQiKwhZtMsFjYiS — se lee y se actualiza con la herramienta Artifact; no comparte datos con la app publicada.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app: estilos, datos del campo y lógica, en un solo archivo |
| `sw.js` | Service worker: abre sin cobertura y coge la versión nueva al abrir con red |
| `manifest.webmanifest`, `icon*` | Instalación en la pantalla de inicio |
| `.nojekyll` | Para que GitHub Pages sirva los archivos tal cual |

## Cómo publicar un cambio

1. Editar `index.html`.
2. Subir el número de `VERSION` en `sw.js` (por ejemplo `golf-v18` → `golf-v19`), para que los móviles cojan la versión nueva.
3. Hacer commit y subir **a las dos ramas**: `git push origin main` y `git push origin main:gh-pages`. GitHub Pages publica desde `gh-pages`.

Los ajustes de GitHub Pages no se pueden cambiar desde Claude (el acceso a la API de Pages está bloqueado); la página se activó con la rama `gh-pages`.

## Datos y reglas importantes

- **Las vueltas se guardan solo en el móvil** (`localStorage`, claves `golf-tarjeta` y `golf-tarjeta-active`). Hay exportar e importar copia en *Campos → Copia de seguridad*. En iPhone, la app del icono y Safari tienen datos separados.
- **Hándicap:** un único hándicap en escala de 18 hoyos (fórmula WHS: diferencial = 113/slope × (bruto ajustado − valoración), mejores de los últimos 20, tabla de pocas vueltas). **Las vueltas de 9 hoyos cuentan doble** (113/slope × (2 × bruto ajustado − valoración)): lo pidió el usuario expresamente; no volver a sumarlas de dos en dos ni hacer un hándicap de 9 aparte. En 9 hoyos se recibe la mitad de golpes.
- **Palos:** el usuario pidió quitar las recomendaciones de palo. La app solo da distancias.
- **Vallromanes** (`BUILTIN`, `CGV` y `DRAW` en `index.html`): par y hándicap de hoyo de la tarjeta del club; valoración y slope oficiales (Blancas 72,1/137, Amarillas 71,2/135, Azules 73,0/131, Rojas 71,9/129); distancias y fondos de green del libro del club (mayo 2019).
- **Dibujos de los hoyos** (`DRAW`): hechos a mano a partir de las fotos del libro; las distancias son exactas, la forma aproximada. El usuario ya ha corregido la dirección del 1 (dogleg cerrado a la derecha, green oculto desde el tee), 8 (casi recto, ligera curva a la izquierda, green visible), 10 (curva a la derecha), 14, 15 y 16 (giran a la izquierda al final; el 16, bastante). Los demás están pendientes de que el usuario los revise.
