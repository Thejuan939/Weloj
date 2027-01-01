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

Abrí la URL desde Chrome en Android. Para la mejor experiencia, instalala: menú ⋮ → **Instalar app** (o *Agregar a pantalla de inicio*). Al abrirla desde el ícono arranca directo a pantalla completa.

## Compatibilidad

| Función | Chrome Android | Firefox Android | iOS / Safari |
|---|---|---|---|
| Reloj, fecha, segundos | ✅ | ✅ | ✅ |
| Modo oscuro / brillo / pantalla completa | ✅ | ✅ | ✅ |
| Mantener pantalla encendida (Wake Lock) | ✅ | ✅ (Firefox 126+) | ✅ |
| Estado de batería | ✅ | ❌ (Firefox la quitó) | ❌ |
| Instalar como PWA (arranque fullscreen) | ✅ | ⚠️ limitado | ✅ (vía *Agregar a inicio*) |

Cuando una función no está disponible, el reloj la oculta o la ignora sin romperse: **la hora siempre se muestra**. El código usa sintaxis ES5 y respaldos de CSS para funcionar también en navegadores y dispositivos viejos.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (HTML + CSS + JS) |
| `manifest.json` | Configuración PWA (pantalla completa, íconos) |
| `sw.js` | Service worker: funcionamiento offline |
| `icon-192.png` / `icon-512.png` | Íconos de la app |
