# 🕐 Weloj

Reloj a pantalla completa para ver la hora mientras el dispositivo carga. Es una PWA de un solo HTML, sin dependencias, que funciona offline.

**👉 Abrir:** https://thejuan939.github.io/Weloj/

## Funciones

- ⏰ Hora en formato **12 horas** (con AM/PM) y números grandes
- ⏱️ **Segundos** sincronizados al borde exacto del segundo
- 📅 **Fecha** completa en español
- 🔋 **Estado de batería** (verde al cargar ⚡, rojo si baja de 20%)
- 🌑 **Modo oscuro** (fondo negro, ideal para OLED)
- 🔅 **Brillo reducido** (modo noche) con control deslizante, se recuerda entre sesiones
- 🔆 **Mantener la pantalla encendida** (Wake Lock)
- ⛶ **Pantalla completa** y arranque sin barras al instalarla como PWA

## Uso

### En un teléfono moderno
Abrí la URL desde Chrome en Android. Para la mejor experiencia, instalala: menú ⋮ → **Instalar app** (o *Agregar a pantalla de inicio*). Al abrirla desde el ícono arranca directo a pantalla completa.

### En un dispositivo viejo (Android 4.4 KitKat y similares)
Usá el archivo **`reloj-offline.html`**: descargalo al teléfono y abrilo con el navegador. Es un único archivo, sin dependencias, que funciona **sin internet** (no usa service worker ni manifest, que no existen en esos navegadores). El reloj, la fecha, los segundos, el color y el modo oscuro funcionan; el wake lock y la batería se omiten solos si el navegador no los soporta.

## Compatibilidad

| Función | Chrome Android | Firefox Android | iOS / Safari | Android 4.4 (KitKat) |
|---|---|---|---|---|
| Reloj, fecha, segundos | ✅ | ✅ | ✅ | ✅ |
| Color rojo / modo oscuro / brillo | ✅ | ✅ | ✅ | ✅ |
| Pantalla completa | ✅ | ✅ | ✅ | ⚠️ parcial |
| Mantener pantalla encendida (Wake Lock) | ✅ | ✅ (Firefox 126+) | ✅ | ❌ |
| Estado de batería | ✅ | ❌ (Firefox la quitó) | ❌ | ❌ |
| Instalar como PWA (arranque fullscreen) | ✅ | ⚠️ limitado | ✅ (vía *Agregar a inicio*) | ❌ |

Cuando una función no está disponible, el reloj la oculta o la ignora sin romperse: **la hora siempre se muestra**. El código usa sintaxis ES5, flexbox con prefijos `-webkit-` y media queries (en vez de `min()`) para funcionar también en navegadores y dispositivos viejos.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa para navegadores modernos (PWA instalable) |
| `reloj-offline.html` | Versión de un solo archivo para dispositivos viejos (abrir con `file://`, sin internet) |
| `manifest.json` | Configuración PWA (pantalla completa, íconos) |
| `sw.js` | Service worker: funcionamiento offline |
| `icon-192.png` / `icon-512.png` | Íconos de la app |
