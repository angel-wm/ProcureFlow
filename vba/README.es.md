# ProcureFlow — Código VBA

[English](README.md) · **Español** · [Inicio](../README.es.md)

Los archivos de texto exportados del [libro ejecutable](../workbook/ProcureFlow.xlsm) permiten inspeccionar VBA y revisar diferencias en Git.

| Ubicación | Contenido |
| --- | --- |
| [modules/](modules/) | Módulos estándar de producción |
| [examples/phase08/](examples/phase08/) | Ejemplos didácticos de la fase 8, ajenos al flujo de producción |
| [classes/](classes/) | Reservada para módulos de clase si el diseño llega a requerirlos |

| Módulo de producción | Responsabilidad |
| --- | --- |
| `modAutomationState.bas` | Conserva el estado de la ejecución. |
| `modRefresh.bas` | Coordina la actualización de Power Query. |
| `modQualityControl.bas` | Evalúa los controles de calidad por etapas. |
| `modPivotRefresh.bas` | Actualiza las cachés y tablas dinámicas. |
| `modAutomation.bas` | Coordina el flujo completo de actualización. |

La fase 9 implementó estos módulos y el punto de entrada `RefreshProcureFlow`. VBA coordina las etapas. Las reglas de negocio se calculan mediante fórmulas de Excel.
