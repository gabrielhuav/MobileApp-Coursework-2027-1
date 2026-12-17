# Reporte de Pruebas (QA) — Politécnico Open World (POW)

## Contexto y trazabilidad
- **PR:** [#213 — fix(gallery): add accent-insensitive search and clear button in Collectibles](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/213)
- **Rama:** `fix/collectibles-accent-search`
- **Commit base (`upstream/main`):** `91db59e4`
- **Commit final:** `1c92b0976900abe70bb7f50c80f548c43b9333bf`
- **Entorno probado:** Hardware físico Samsung Galaxy S25+ (`SM-S936B`), Android Studio en Windows, JDK 21, Gradle 9.5.0.

## Pruebas automatizadas
Comando ejecutado localmente:
```text
gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest