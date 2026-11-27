# ProcureFlow — Datos de origen

[English](README.md) · **Español** · [Inicio](../README.es.md)

ProcureFlow utiliza el conjunto **Aerospace Supply Chain Performance & Forecasting**. Coloca los archivos originales en `data/raw/` con estos nombres:

- `parts_master.csv`
- `supply_chain_history.csv`
- `purchase_orders.csv`
- `quality_incidents.csv`

`.gitignore` excluye los CSV originales. Conserva su contenido. Power Query realiza la ingestión, asignación de tipos, limpieza, validación y transformación.

`data/sample/` está reservada para muestras pequeñas que puedan incorporarse en el futuro con fines de documentación o portafolio.
