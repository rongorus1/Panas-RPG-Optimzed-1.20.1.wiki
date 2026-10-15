# Medir rendimiento (protocolo)

Sin medición no hay optimización: sigue este protocolo antes y después de cada cambio.

## Qué medir

- **MSPT** (ms por tick): F3 → pie chart, o `/spark tps` y `/spark profiler`. Objetivo: **< 40 MSPT** estables.
- **FPS**: con tus ajustes habituales (los de la [[Home|Guía de Rendimiento]]).
- Mismos condiciones siempre: **mismo mundo, mismo seed, mismo punto, mismo render distance, 5 min** de juego (2 min quieto + 3 min explorando).

## Comandos Spark

- `/spark profiler start` → juega 5 min → `/spark profiler stop` (genera link con el reporte).
- `/spark tps` — TPS/MSPT/CPU actual e histórico.
- `/spark gc` — memoria y recolector.

## JVM recomendada (PrismLauncher → Ajustes → Java)

**La memoria solo en los campos de Prism** (Mín/Máx). En **Argumentos JVM** pega SOLO esto — sin `-Xms`/`-Xmx`, que Prism ya los pone y duplicarlos impide arrancar:

```
-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200
```

Máximo: 6 GB asignado (PC 8 GB) u 8 GB (PC 16 GB). Nunca asignes toda tu RAM.

## Cambios aplicados (release optimización)

- AI-Improvements: `remove_look_random = true` (idle) + look controller cacheado.
- Spawns: Foliaath 70→45, Gazelle 40→28 (outliers; resto intacto).
- ModernFix: +`clear_mixin_classinfo`.
- EntityCulling: 96/5 → 128/10 (menos CPU cullando).
- Nuevos: Noisiumed 3.0.6 (worldgen) + Spark 1.10.53 (medición) + AsyncParticles 20.1.4.1 (partículas async/GPU).
- FPS visible: RuOK HUD activado (`Hud` + `HudFPS`); además ImmediatelyFast ya muestra FPS/MSPT en F3.
- Kerria: `fastLightTextureUpload` activado.
- Limpieza: fuera `.duplicate` y configs huérfanas (c2me, canary, lithium, DistantHorizons).
- Combat Roll 1.3.3: mecánica de esquiva + corrige `combat_roll:recharge` (skill_tree/joyería).
- GeckoLib: `"-"` placeholders corregidos en Born in Chaos (babyskeleton ×2, boneimp, scarletpersecutor) + espaciado Elokesa — 0 fallos de animación en log.
- Nota: `critical_strike:chance` (3 bonus) sigue sin proveedor; C2ME descartado (sin build Forge 1.20.1).
