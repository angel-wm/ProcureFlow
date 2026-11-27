# ProcureFlow — Guía de usuario

[English](USER_GUIDE.md) · **Español** · [Inicio](../README.es.md)

## Requisitos y preparación

El flujo de producción requiere Microsoft Excel 365 de escritorio para Windows, el libro [ProcureFlow.xlsm](../workbook/ProcureFlow.xlsm), los cuatro [CSV originales](../data/README.es.md) y autorización para ejecutar macros de VBA según la política del entorno.

```text
ProcureFlow/
├── workbook/
│   └── ProcureFlow.xlsm
└── data/
    └── raw/
        ├── parts_master.csv
        ├── supply_chain_history.csv
        ├── purchase_orders.csv
        └── quality_incidents.csv
```

Mantén la ubicación relativa de las carpetas. El libro obtiene la ruta de los CSV mediante el nombre definido `cfg_RawDataFolder`. Conserva los nombres, el esquema y el contenido de los archivos originales. Power Query se encarga de importar, tipar, preparar y validar los datos.

## Hojas principales

| Hoja | Uso |
| --- | --- |
| `00_HOME` | Navegación, **Refresh ProcureFlow**, fecha de reporte, última actualización exitosa y estado general de calidad |
| `01_CONFIG` | Parámetros editables en `B6:B12` |
| `02_CONTROL` | Estado de la automatización, errores, controles, recuentos de excepciones y conciliaciones |
| `40_RPT_Replenishment` | Acciones y cantidades de reposición por producto y centro |
| `41_DASH_Management` | Indicadores gerenciales de inventario, compras y proveedores |
| `30_PVT_Inventory`, `31_PVT_Procurement`, `32_PVT_Suppliers` | Análisis detallado mediante tablas dinámicas |

## Configuración

| Etiqueta en Excel | Valor inicial |
| --- | --- |
| Reporting Date | Fecha válida del conjunto de datos |
| Demand History Weeks | 26 |
| Review Period Weeks | 1 |
| Service Level A | 99 % |
| Service Level B | 97 % |
| Service Level C | 95 % |
| Excess Buffer Weeks | 4 |

La fecha de reporte debe estar dentro del intervalo de los datos. El máximo inicial del conjunto oficial es el 23 de diciembre de 2024. Los niveles de servicio deben ser estrictamente mayores que 0 % y menores que 100 % porque el cálculo de stock de seguridad usa `NORM.S.INV()`. Excel y los controles de calidad validan ese intervalo.

## Actualizar y aceptar los resultados

1. Abre el libro y revisa `01_CONFIG`.
2. Desde `00_HOME`, pulsa **Refresh ProcureFlow**, que invoca `RefreshProcureFlow`.
3. Espera hasta que termine. La ejecución completa de la fase 11 tardó aproximadamente 12 minutos con todos los datos. El tiempo depende del equipo y del entorno.
4. Comprueba en `02_CONTROL` el estado de la ejecución y el control de calidad antes de usar los informes.

VBA registra el intento, actualiza de forma síncrona las ocho salidas cargadas de Power Query, valida la actualización técnica, recalcula las fórmulas, actualiza cinco cachés y diez tablas dinámicas, evalúa los controles por etapas y guarda el resultado.

| Resultado | Cómo interpretarlo |
| --- | --- |
| `SUCCESS` y calidad `PASS` | Confirma que `PivotRefreshStatus = PASS`, que los campos de error estén vacíos y que `LastSuccessfulRefresh` muestre la hora de la nueva actualización aceptada. |
| `WARNING` | Identifica el control y analiza la excepción en `02_CONTROL` antes de tomar decisiones con los resultados afectados. |
| `FAILED` o un control aplicable en `FAIL` | Revisa el paso y el error registrados. Corrige la causa y repite la actualización antes de usar los resultados del intento. |
| `NOT EVALUATED` | El control aún no se ha evaluado cuando aplica este estado. |

Un intento fallido conserva la hora de la última actualización aceptada. Para evaluar el intento actual, usa su estado y los controles de calidad, aunque veas una hora anterior o cambien valores en las hojas.

## Reposición y análisis

En `40_RPT_Replenishment` revisa la fecha, el contexto de actualización, la prioridad y la cantidad recomendada. Puedes filtrar por centro, familia de piezas, criticidad, riesgo del proveedor y estado del inventario. La vista inicial `ACTIONABLE` excluye únicamente las posiciones `HEALTHY` y conserva las clasificaciones del motor de cálculo.

El tablero `41_DASH_Management` muestra posiciones `STOCKOUT`, `CRITICAL` y `REORDER`, unidades recomendadas, pedidos pendientes, cantidades en órdenes de compra abiertas, entregas a tiempo e incidentes de calidad. También presenta el estado del inventario por centro y las entregas por clase de riesgo. La tasa global de entrega a tiempo se pondera como `SUM(OnTimePOCount) / SUM(ReceivedPOCount)`.

Para investigar plazos de entrega, compras o calidad de proveedores, usa `31_PVT_Procurement` y `32_PVT_Suppliers`.

## Áreas editables y protección

Usa `01_CONFIG!B6:B12` y los filtros de los informes para la operación habitual. La protección de `01_CONFIG`, `20_CALC_Replenishment` y `21_CALC_SupplierPerformance` reduce cambios accidentales. En la línea base de la fase 11 las fórmulas se pueden inspeccionar, la navegación y los filtros siguen disponibles y las hojas protegidas carecen de contraseña.

Conserva las consultas, tablas, nombres definidos, fórmulas, cachés y módulos VBA como parte de la implementación mantenida. Si cambian los datos de origen, reemplaza los CSV mediante el flujo de archivos y vuelve a ejecutar la actualización.

## Solución de problemas

| Síntoma | Qué revisar y cómo confirmar la corrección |
| --- | --- |
| El botón no inicia la actualización | Abre el libro en Excel 365 de escritorio para Windows, confirma que la política permite ejecutar VBA y usa el botón de `00_HOME`. En `02_CONTROL`, verifica que se registre un nuevo intento y que avance. |
| No se encuentra o no se carga un CSV | Comprueba los cuatro nombres exactos y la ubicación relativa `workbook/` → `data/raw/`. Restaura la estructura si cambió. Repite el proceso y comprueba el paso de ingestión y el estado final. |
| Un control devuelve `FAIL` | Inspecciona el control, su recuento de excepciones y el error asociado. Corrige la causa de origen, configuración, cálculo o ejecución. Repite el flujo y confirma el resultado del control. |
| Excel rechaza el nivel de servicio | Introduce un valor estrictamente entre 0 % y 100 %, por ejemplo, 99 %, 97 % o 95 %. Comprueba la validación de la hoja y el control tras actualizar. |
| El intento más reciente falla y queda una fecha anterior | Consulta el error del intento actual en `02_CONTROL`, corrígelo y vuelve a ejecutar la actualización. Confirma que la marca de tiempo avance cuando se acepte el nuevo resultado. |

## Alcance validado

La versión de mantenimiento documentada `v1.0.2` utiliza el libro ejecutable validado en `v1.0.0`. El alcance comprende la plataforma, estructura, archivos, esquemas, parámetros y entrada de producción descritos aquí. Consulta el [historial y la validación](PROJECT_HISTORY.es.md) para revisar las pruebas de reposición, proveedores, actualización y fallos de calidad.
