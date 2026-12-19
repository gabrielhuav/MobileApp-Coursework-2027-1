#### B) `proyectos/ChristopherDroz/edu-tycoon/docs/pruebas.md`

```markdown
# Reporte de Pruebas (QA) — EDU Tycoon

## Contexto y trazabilidad
- **PR:** [#24 — fix(saves): add confirmation dialog before deleting save slots](https://github.com/gabrielhuav/EDU_Tycoon/pull/24)
- **Rama:** `fix/confirm-save-slot-deletion`
- **Commit base (`upstream/main`):** `a7a0a52e7223430bf05384aa848ce15720ce9a2a`
- **Commit final:** `3cc0f07c581843d5e047b42b7abf1a4c43d6bcba`
- **Entorno probado:** Hardware físico Samsung Galaxy S25+ (`SM-S936B`), Android Studio en Windows, JDK 21.

## Pruebas automatizadas
Comando ejecutado localmente:
```text
gradle :core:test :android:assembleDebug