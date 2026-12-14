---
name: superdev-loop
description: Método de desarrollo con varias IAs: una critica, varias compiten con soluciones y el agente aplica solo lo sensato y verifica en la superficie real del usuario. Para webs, apps y videojuegos.
---

# SuperDev Loop

Método madre de programación y desarrollo: webs, apps y videojuegos.

## Método (siempre, en este orden)
1. **Claude critica** (skill claude-sparring): se le pasa la idea o el código y su crítica manda antes de construir.
2. **Arena compite**: varias soluciones en paralelo; se elige la mejor con criterio, no la primera.
3. **El agente aplica** solo lo sensato, verifica en la superficie real del usuario (skill verify-on-screen) y publica solo tras verificar.

## Reglas
- **Si Claude se queda sin tokens/cuota: no forzar, no reintentar en bucle y no quemar tokens del agente compensando. Se aparca el proyecto en el estado en que esté, se anota dónde quedó y se sigue solo cuando el usuario lo reactive o Claude recupere cuota.**
- Código propio siempre que se pueda; nada de rehacer en plataformas no-code salvo decisión expresa del usuario.
- Versiones numeradas, copia de seguridad antes de cambios grandes y explicación simple de qué cambió.
- En videojuegos: motor Godot (gratis, open source); prototipo mínimo jugable antes que diseño grande.
- En web/app: bucle de calidad (skill quality-loop) y la paleta y el estilo propios del proyecto.
