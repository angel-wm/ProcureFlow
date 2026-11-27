# ProcureFlow — Referencia técnica

**Español** · [Inicio](../README.es.md)

Esta síntesis describe el diseño implementado y conserva los nombres que aparecen en Excel y en el código. Las referencias detalladas de cada sección están en inglés.

## Arquitectura

| Capa | Responsabilidad | Ubicación |
| --- | --- | --- |
| Ingestión | Abrir los CSV a través de una ruta relativa configurable y preparar campos con tipos explícitos. | [Power Query](../power-query/README.es.md) |
| Modelo | Cargar dimensiones y hechos en tablas estructuradas. | Hojas `10_DATA_Products` a `16_DATA_Date` |
| Cálculos | Aplicar reglas de reposición y calcular indicadores de proveedores. | `20_CALC_Replenishment` y `21_CALC_SupplierPerformance` |
| Control | Conciliar las poblaciones y detectar excepciones técnicas, de configuración, integridad y reglas de negocio. | `02_CONTROL` |
| Análisis | Agregar resultados para inventario, compras y proveedores. | Hojas `30_PVT_Inventory`, `31_PVT_Procurement` y `32_PVT_Suppliers` |
| Automatización | Coordinar carga, recálculo, tablas dinámicas, evaluación por etapas y registro del estado. | [VBA](../vba/README.es.md) |
| Informes | Presentar prioridades operativas e indicadores gerenciales. | `40_RPT_Replenishment` y `41_DASH_Management` |

La implementación usa tablas y referencias estructuradas, fórmulas de matrices dinámicas, nombres definidos, validación de datos, formato condicional, tablas dinámicas y VBA. El modelo actual funciona con tablas de Excel y prescinde de Power Pivot. Consulta la [arquitectura detallada](ARCHITECTURE.md) y el [diseño de informes de la fase 10](phases/PHASE_10_REPORTING_DESIGN.md).

## Modelo y claves

| Origen | Grano y clave comprobada | Filas |
| --- | --- | ---: |
| `parts_master.csv` | Una pieza por `part_id` | 300 |
| `supply_chain_history.csv` | Una observación semanal por fecha, centro y pieza (`date + site_id + part_id`) | 280.800 |
| `purchase_orders.csv` | Una orden por `po_id` | 29.666 |
| `quality_incidents.csv` | Un incidente por `incident_id` | 368 |

Las dimensiones son producto, centro, proveedor y fecha. Los hechos representan inventario semanal, órdenes de compra e incidentes de calidad. El motor de reposición cubre las 1.800 combinaciones de 300 productos y 6 centros. El modelo de proveedores tiene 40 filas, una por proveedor.

El [diccionario de datos](DATA_DICTIONARY.md) detalla claves foráneas, tipos, valores nulos, dominios y campos derivados. La [política de datos de origen](../data/README.es.md) explica cómo preparar la carpeta local.

## Fórmulas de reposición

La instantánea de inventario se elige con respecto a la fecha de reporte. La demanda histórica usa semanas completas e incluye semanas con consumo cero. El plazo observado se calcula con las recepciones conocidas en la fecha de reporte. Si falta historial de recepciones para la posición, se utiliza el plazo maestro.

| Campo | Regla |
| --- | --- |
| `AvailableStock` | Existencia física menos cantidad bloqueada, con un mínimo de cero. |
| `OpenPOQty` | Cantidad pedida en órdenes con fecha de pedido igual o anterior a la fecha de reporte y recepción posterior a esa fecha. |
| `SafetyStock` | Usa el nivel de servicio por criticidad y considera la variación de la demanda y del plazo de entrega en unidades semanales. |
| `ReorderPoint` | Demanda esperada durante el plazo de entrega más stock de seguridad. |
| `InventoryPosition` | Stock disponible más cantidad en órdenes abiertas menos pedidos pendientes. |
| `TargetStock` | Demanda esperada durante el plazo de entrega y el período de revisión, más stock de seguridad. |
| `RecommendedOrderQty` | Si la posición alcanza o cae por debajo del punto de pedido, repone hasta el stock objetivo en unidades enteras. Con demanda reciente nula y sin pedidos pendientes, la recomendación es cero. |

Los estados se evalúan por prioridad en este orden: `STOCKOUT`, `CRITICAL`, `REORDER`, `ATTENTION`, `EXCESS` y `HEALTHY`. El [catálogo de fórmulas](FORMULAS.md) conserva las expresiones exactas, sus referencias estructuradas y las fórmulas de validación.

## Proveedores e informes

El modelo de proveedores reúne métricas de recepción, puntualidad, plazos y calidad. El tablero calcula la puntualidad global como la suma de las órdenes recibidas a tiempo dividida entre la suma de todas las órdenes recibidas. Esta agregación pondera cada proveedor según su volumen de recepciones.

El informe operativo usa el estado calculado por el motor y permite filtrar por centro, familia, criticidad, riesgo del proveedor y estado del inventario. El tablero resume riesgo, cantidades recomendadas, pedidos pendientes, órdenes abiertas, entrega a tiempo e incidentes de calidad. Consulta la [guía de usuario](USER_GUIDE.es.md) para navegar por las hojas y aplicar filtros.

## Calidad y actualización

`qc_PipelineHealth` verifica archivos, columnas, errores de preparación y recuentos. `02_CONTROL` combina esa evidencia con controles de configuración, integridad, conciliación, reglas de negocio y estado de la automatización.

El punto de entrada `RefreshProcureFlow` coordina las etapas y publica el estado de cada intento. La marca `LastSuccessfulRefresh` avanza tras una ejecución aceptada. En una ejecución fallida se conserva la marca anterior y se registra el paso que falló. La [validación del proyecto](PROJECT_HISTORY.es.md#validación-y-aceptación) explica cómo se comprobó ese comportamiento.

## Decisiones y fundamentos de VBA

El proyecto conserva los CSV originales separados del libro y versiona las consultas y módulos en texto. Los parámetros de negocio residen en `01_CONFIG`. La fecha de reporte gobierna los cortes temporales. Las fórmulas mantienen las decisiones auditables en las hojas y los informes consumen las salidas ya calculadas.

La fase 8 practicó el editor de VBA, procedimientos, tipos, referencias a objetos de Excel, condiciones, ciclos, funciones y manejo de errores. Sus [ejemplos](../vba/examples/phase08/) están separados de los módulos de producción que se incorporaron en la fase 9. Consulta el [registro de decisiones](DECISIONS.md) y los [fundamentos de VBA](VBA_FOUNDATIONS.md) para ver la justificación y los ejercicios.
