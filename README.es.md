# ProcureFlow

[English](README.md) · **Español**

[![Libro publicado v1.0.0](https://img.shields.io/badge/Libro%20publicado-v1.0.0-6e40c9)](https://github.com/angel-wm/ProcureFlow/releases/tag/v1.0.0) [![Excel 365 Desktop](https://img.shields.io/badge/Excel-365%20Desktop-217346)](#inicio-rápido) [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)

ProcureFlow es un sistema de gestión de compras e inventario en Excel. Permite vigilar existencias, priorizar la reposición, analizar compras y desempeño de proveedores, controlar la calidad de los datos y presentar indicadores a la gerencia.

Power Query importa y prepara los datos. Las fórmulas de Excel implementan reglas de negocio auditables, las tablas dinámicas consolidan los resultados y VBA coordina la actualización. El proyecto incluye el libro ejecutable, el código fuente en texto, capturas y evidencia de validación.

**Estado: terminado y publicado.** El libro de Excel validado está disponible en [v1.0.0](https://github.com/angel-wm/ProcureFlow/releases/tag/v1.0.0). El mantenimiento posterior abarca la documentación y las verificaciones del repositorio.

## A quién le sirve

- Analistas de compras e inventario que necesitan actualizar datos, vigilar existencias e investigar excepciones.
- Compradores que necesitan cantidades recomendadas, contexto por centro y visibilidad de órdenes abiertas.
- Gerentes de compras u operaciones que necesitan indicadores de riesgo de inventario, entregas, calidad y compras.
- Revisores que quieran inspeccionar un proyecto de Excel de principio a fin, desde la ingestión hasta los informes y las pruebas.

## Vista previa del proyecto

### Tablero gerencial

![Tablero gerencial de ProcureFlow](screenshots/procureflow-management-dashboard.png)

Consolida el riesgo de inventario, la reposición, las órdenes abiertas, los pedidos pendientes, las entregas de proveedores y los incidentes de calidad.

### Informe de reposición

![Informe de reposición de ProcureFlow](screenshots/procureflow-replenishment-report.png)

Prioriza acciones por producto y centro mediante filtros y muestra la cantidad recomendada para cada posición.

### Inicio y navegación

![Pantalla de inicio de ProcureFlow](screenshots/procureflow-home.png)

`00_HOME` muestra la fecha de reporte, la última actualización exitosa, el estado general de calidad y los accesos a las principales hojas.

### Control de calidad

![Control de calidad de ProcureFlow](screenshots/procureflow-quality-control.png)

Presenta controles de estructura, integridad, conciliación y reglas de negocio con estados explícitos `PASS`, `WARNING` y `FAIL`. La [vista de dependencias de Power Query](screenshots/phase-03-query-dependencies.png) muestra cómo se relacionan las consultas.

## Inicio rápido

1. Clona o descarga el repositorio.
2. Coloca los cuatro CSV originales en `data/raw/`: `parts_master.csv`, `supply_chain_history.csv`, `purchase_orders.csv` y `quality_incidents.csv`. Git no distribuye estos archivos.
3. Conserva la relación de carpetas entre `workbook/` y `data/raw/`.
4. Abre [ProcureFlow.xlsm](workbook/ProcureFlow.xlsm) en **Microsoft Excel 365 de escritorio para Windows**. Habilita VBA si la política de tu entorno lo permite.
5. Revisa la configuración en `01_CONFIG`. Vuelve a `00_HOME` y pulsa **Refresh ProcureFlow**.
6. Confirma `WorkflowStatus = SUCCESS`, `PivotRefreshStatus = PASS` y **Overall Quality Status** en `PASS`. Verifica que `LastSuccessfulRefresh` corresponda a la nueva ejecución aceptada.
7. Usa `40_RPT_Replenishment` para acciones de reposición y `41_DASH_Management` para el análisis gerencial.

Si la actualización falla, consulta [Solución de problemas](docs/USER_GUIDE.es.md#solución-de-problemas) antes de basarte en los resultados. La [guía de usuario](docs/USER_GUIDE.es.md) explica la configuración y el flujo de trabajo.

## Qué incluye

- Ingestión reproducible con Power Query y un modelo de productos, centros, proveedores, inventario, compras, calidad y fechas.
- Motor de reposición que calcula stock de seguridad, punto de pedido, posición de inventario, stock objetivo y cantidad recomendada.
- Modelo de desempeño de proveedores, conciliación y controles de calidad centralizados.
- Tablas y gráficos dinámicos de inventario, compras y proveedores, con segmentaciones y escalas de tiempo.
- Actualización coordinada mediante VBA, informe operativo y tablero gerencial.

| Tabla de Excel | Contenido | Filas validadas |
| --- | --- | ---: |
| `tblProducts` | Productos | 300 |
| `tblSites` | Centros | 6 |
| `tblSuppliers` | Proveedores | 40 |
| `tblInventoryHistory` | Historial semanal por producto y centro | 280.800 |
| `tblPurchaseOrders` | Órdenes de compra | 29.666 |
| `tblQualityIncidents` | Incidentes de calidad de proveedores | 368 |
| `tblDate` | Calendario diario | 1.198 |
| `tblReplenishment` | Posiciones de reposición por producto y centro | 1.800 |
| `tblSupplierPerformance` | Desempeño de proveedores | 40 |

## Arquitectura y código fuente

Los CSV pasan por Power Query y se cargan en tablas estructuradas. Las fórmulas calculan los resultados operativos, el control de calidad comprueba su integridad y las tablas dinámicas los agregan. VBA coordina la actualización de estas capas y los informes presentan los resultados.

| Carpeta | Contenido |
| --- | --- |
| [workbook/](workbook/) | Libro ejecutable con macros |
| [data/](data/) | Política y ubicación local de los CSV |
| [power-query/](power-query/) | Código fuente de Power Query M |
| [vba/](vba/) | Módulos de producción y ejemplos de la fase 8 |
| [docs/](docs/) | Documentación y evidencia técnica |
| [screenshots/](screenshots/) | Capturas del proyecto y evidencia visual |

El libro contiene la implementación ejecutable. Los archivos de código y el catálogo de fórmulas permiten inspeccionar en Git los detalles que están incrustados en el archivo binario.

## Documentación en español

| Si quieres… | Lee… |
| --- | --- |
| Instalar, actualizar y operar el libro | [Guía de usuario](docs/USER_GUIDE.es.md) |
| Entender el diseño, las reglas y los datos | [Referencia técnica](docs/TECHNICAL_OVERVIEW.es.md) |
| Revisar el alcance, las fases y la evidencia | [Estado, historial y validación](docs/PROJECT_HISTORY.es.md) |
| Preparar los archivos de entrada | [Datos de origen](data/README.es.md) |
| Inspeccionar las consultas y los módulos | [Power Query](power-query/README.es.md) · [VBA](vba/README.es.md) |

La referencia técnica y el historial son síntesis en español con enlaces a los documentos detallados en inglés.

## Estado y versiones

| Indicador | Resultado |
| --- | --- |
| Estado del proyecto | Completado |
| Fase final | Fase 12, documentación y publicación del portafolio |
| Libro ejecutable validado | `v1.0.0` |
| Versión de mantenimiento documentada | `v1.0.2` |
| Criterios de finalización aceptados | 32 de 32 |
| Pruebas de regresión finales de la fase 12 | 9 de 9 |
| Control de calidad al cierre | 35 `PASS`, 0 `WARNING`, 0 `FAIL` |
| Defectos críticos conocidos al cierre | 0 |

`v1.0.2` consolidó las mejoras de legibilidad R1–R4 y la revisión final del repositorio. El historial describe las trece fases y sus versiones de cierre.

## Licencia

El código fuente y la documentación original de ProcureFlow se publican bajo la [licencia MIT](LICENSE). Los conjuntos de datos externos conservan sus propias licencias y condiciones.
