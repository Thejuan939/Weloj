# Preferencias del proyecto Weloj

## Dispositivos objetivo
- El dispositivo más viejo a soportar es **Android 4.4.4 (KitKat)**, pero **NO con Chrome** (el usuario lo desinstaló). El navegador real en ese equipo es **Firefox 68.11.0** (ESR 2019-2020), que es la última versión de Firefox que llegó a KitKat.
- Restricciones reales de Firefox 68 que importan para el CSS: **no soporta `min()`** (llegó en FF 75) → usar media queries; conviene evitar `gap` en flex por seguridad. Flexbox, `async/await`, arrow functions y `classList.toggle(name, force)` SÍ funcionan en FF 68, así que no son estrictamente necesarios de evitar, pero el código actual ya los evita y funciona bien.
- APIs ausentes en Firefox 68 (manejadas sin romper): `getBattery` (Firefox la eliminó) y Wake Lock (llegó en FF 126).
- No recortar el código de compatibilidad mientras ese dispositivo siga en uso; los respaldos extra no molestan. Revisar/actualizar solo cuando el usuario lo pida.

## Ramas y PRs
- No crear ramas nuevas sin necesidad. Mientras un PR siga abierto, seguir agregando commits a esa misma rama.
- Crear una rama nueva solo cuando el PR anterior ya fue mergeado o cerrado (regla de seguridad del entorno: no commitear directo a `main`).

## Diseño
- Color principal: rojo (`#ff2d2d`), tonos apagados `#8a1414`, batería baja en amarillo `#ffd166`.
- Hora lo más grande posible (línea propia). Segundos, AM/PM, batería y fecha en una sola línea de información.
