# Solución de problemas

| Síntoma | Causa probable | Solución rápida |
|---|---|---|
| `OutOfMemory` al explorar | Asignaste 8 GB en sistema de 8 GB | Baja a 4 GB y cierra Chrome/Discord |
| Tirones cada 10 s | Render 14 + Terralith | Baja a 8 y Simulation a 6 |
| GPU al 100% | `maxFps` 150 | Pon `maxFps` 60 + VSync |
| Mundo tarda en cargar | `ModernFix` sin `dynamic_resources` | Activa `dynamic_resources=true` en `modernfix-mixins.properties` |
| Ramas del Skill Tree no abren / skills en gris | Versión anterior a 1.7.1 | Actualiza: faltaban los 4 packs de clases |
| Crash `entry "[ordering]" defined twice` | Versión anterior a 1.7.0 | Actualiza: load order corregido en 1.7.0 |
| Atributos sin resolver (`critical_strike`, `ranged_weapon:*`) | Versión anterior a 1.7.0 | Actualiza: registro de atributos corregido |
| Manchas magenta pequeñas | Texturas de LANOSTRYs | Normal en 2 texturas; verifica el [[Resource-Packs\|orden de packs]] |
| `Non-unique structure_set salt` | Estructuras solapadas (pre-existente) | Cosmético, sin impacto |

Si nada funciona: backup de `mundo/`, borra `mods/`, reinstala según [[Instalacion]] y reporta en Discord con tu `latest.log`.
