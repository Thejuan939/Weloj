# Preferencias del proyecto Weloj

## Dispositivos objetivo
- El dispositivo más viejo a soportar es **Android 4.4.4 (KitKat)**, con WebView/Chrome 33 de 2014.
- Mantener compatibilidad: sintaxis JS ES5 (sin async/await ni arrow functions), flexbox con prefijos `-webkit-`, evitar `min()`/`gap` en CSS (usar media queries y márgenes), colores con respaldo literal antes de variables CSS.
- No recortar el código de compatibilidad mientras ese dispositivo siga en uso. Revisar/actualizar solo cuando el usuario lo pida.

## Ramas y PRs
- No crear ramas nuevas sin necesidad. Mientras un PR siga abierto, seguir agregando commits a esa misma rama.
- Crear una rama nueva solo cuando el PR anterior ya fue mergeado o cerrado (regla de seguridad del entorno: no commitear directo a `main`).

## Diseño
- Color principal: rojo (`#ff2d2d`), tonos apagados `#8a1414`, batería baja en amarillo `#ffd166`.
- Hora lo más grande posible (línea propia). Segundos, AM/PM, batería y fecha en una sola línea de información.
