# ProcureFlow — Código de Power Query

[English](README.md) · **Español** · [Inicio](../README.es.md)

Los archivos `.pq` exponen el código M incrustado en [ProcureFlow.xlsm](../workbook/ProcureFlow.xlsm) para que se pueda revisar y comparar línea por línea en Git. El libro ejecuta las consultas. Cuando cambie una consulta del libro, sincroniza su archivo de texto.

| Capa | Responsabilidad |
| --- | --- |
| [src/](src/) | Resuelve la carpeta configurada, abre los CSV, analiza su contenido y promueve los encabezados. |
| [stg/](stg/) | Renombra campos, asigna tipos explícitos, estandariza representaciones y expone valores técnicos inválidos. |
| [dim/](dim/) | Define `dim_Product`, `dim_Site`, `dim_Supplier` y `dim_Date`. |
| [fact/](fact/) | Define `fact_InventoryWeekly`, `fact_PurchaseOrders` y `fact_QualityIncidents`. |
| [qc/](qc/) | Define `qc_PipelineHealth`, que verifica archivos y columnas, expone errores de conversión y ejecución, concilia recuentos y publica la evaluación técnica. |

`qc_PipelineHealth` se carga en `02_CONTROL` como `tblQCPipelineHealth` y sirve de entrada al control de calidad implementado en la fase 6. M se encarga de la ingestión y la preparación reproducible. [VBA](../vba/README.es.md) coordina la ejecución.
