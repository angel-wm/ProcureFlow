# ProcureFlow — Power Query Source

[Ver versión en español](README.es.md)

This directory contains the text-source representation of the Power Query M code implemented in `workbook/ProcureFlow.xlsm`.

## Purpose

The Excel workbook is a binary `.xlsm` file, so Git cannot provide meaningful line-by-line diffs for embedded Power Query queries.

The `.pq` files in this directory provide:

- inspectable Power Query M source;
- meaningful Git diffs;
- technical documentation;
- implementation traceability;
- easier code review.

## Query Layers

### `src/`

Source-access queries.

Responsibilities:

- resolve the configured raw-data folder;
- open official CSV files;
- parse CSV content;
- promote source headers.

No business cleansing or business-rule logic belongs here.

### `stg/`

Staging and preparation queries.

Responsibilities:

- rename source fields to ProcureFlow logical names;
- apply explicit data types;
- standardize objective representations;
- surface invalid technical values.

### `dim/`

Final dimension-query definitions.

Implemented dimensions:

- `dim_Product`
- `dim_Site`
- `dim_Supplier`
- `dim_Date`

### `fact/`

Final fact-query definitions.

Implemented facts:

- `fact_InventoryWeekly`
- `fact_PurchaseOrders`
- `fact_QualityIncidents`

### `qc/`

Technical Quality Control queries.

Implemented query:

- `qc_PipelineHealth`

Responsibilities:

- verify availability of the four official source files;
- verify required source columns;
- surface staging / type-conversion errors;
- reconcile source and loaded row populations;
- expose current valid technical refresh evaluation;
- surface Power Query execution errors.

The query is loaded to `02_CONTROL` as:

`tblQCPipelineHealth`

and provides technical evidence consumed by the formal Phase 6 Quality Control system.

## Source of Truth

The production implementation runs inside `workbook/ProcureFlow.xlsm`.

The `.pq` files must be kept synchronized with the corresponding workbook queries whenever Power Query code changes.

## Language

Power Query queries are written in the Power Query M language.

M is separate from Visual Basic for Applications (VBA).

Power Query M is primarily responsible for ingestion and reproducible data preparation.

VBA is implemented under `vba/modules/` as the workflow orchestration and automation layer.
