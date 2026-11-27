# ProcureFlow — Estado, historial y validación

**Español** · [Inicio](../README.es.md)

## Estado publicado

El proyecto completó el alcance de compras, inventario, reposición, proveedores, control de calidad, actualización e informes en la fase 12. El libro ejecutable validado corresponde a `v1.0.0`. La revisión de mantenimiento `v1.0.2` consolidó las mejoras R1–R4 de legibilidad y la verificación final del repositorio.

El [estado vigente](CURRENT_STATE.md) registra las versiones y las correcciones posteriores. La [especificación](PROJECT_SPEC.md) detalla el alcance funcional, los requisitos de operación y los criterios de finalización. La [hoja de ruta](ROADMAP.md) conserva la secuencia completa y los hitos.

## Fases del proyecto

Cada fase culminó con implementación, validación, documentación y publicación según sus criterios de cierre. La tabla enlaza a la evidencia original en inglés.

| Fase | Entrega | Versión de cierre |
| ---: | --- | --- |
| 0 | [Diseño del proyecto](phases/PHASE_00_CLOSEOUT.md). Definió el alcance, los requisitos y la arquitectura. | `v0.1.0` |
| 1 | [Diseño de datos](phases/PHASE_01_CLOSEOUT.md). Validó fuentes, claves, grano y relaciones. | `v0.2.0` |
| 2 | [Base del libro](phases/PHASE_02_CLOSEOUT.md). Estableció las hojas, la configuración y la estructura de trabajo. | `v0.3.0` |
| 3 | [Flujo de Power Query](phases/PHASE_03_CLOSEOUT.md). Implementó la ingestión, preparación y carga reproducibles. | `v0.4.0` |
| 4 | [Modelo operativo](phases/PHASE_04_CLOSEOUT.md). Creó las posiciones de producto por centro y la estructura del modelo de proveedores. | `v0.5.0` |
| 5 | [Reglas de negocio y fórmulas](phases/PHASE_05_CLOSEOUT.md). Implementó el cálculo de reposición y el desempeño de proveedores. | `v0.6.0` |
| 6 | [Control de calidad](phases/PHASE_06_CLOSEOUT.md). Incorporó controles y conciliaciones centralizados. | `v0.7.0` |
| 7 | [Análisis y tablas dinámicas](phases/PHASE_07_CLOSEOUT.md). Habilitó vistas de inventario, compras y proveedores. | `v0.8.0` |
| 8 | [Fundamentos de VBA](phases/PHASE_08_CLOSEOUT.md). Documentó ejercicios de programación para el contexto del proyecto. | `v0.8.1` |
| 9 | [Automatización](phases/PHASE_09_CLOSEOUT.md). Coordinó cargas, recálculo, tablas dinámicas y controles mediante VBA. | `v0.9.0` |
| 10 | [Informes y tablero](phases/PHASE_10_CLOSEOUT.md). Entregó el informe operativo y el tablero gerencial. | `v0.10.0` |
| 11 | [Pruebas y robustecimiento](phases/PHASE_11_CLOSEOUT.md). Ejecutó la regresión del sistema y la aceptación de usuario. | `v0.11.0` |
| 12 | [Documentación y publicación](phases/PHASE_12_CLOSEOUT.md). Cerró la aceptación y preparó el repositorio de portafolio. | `v1.0.0` |

## Validación y aceptación

La fase 11 cubrió reposición, desempeño de proveedores, actualización y fallos de calidad. Evaluó el flujo con los datos oficiales completos, incluidos el registro del fallo y la conservación de la última marca de actualización exitosa cuando un intento falla.

En la fase 12 se revisaron el diseño visual, la navegación y los artefactos públicos. La regresión detectó una desviación en la agregación de `Avg Lead Time Days` de `pvtSupplierRiskPerformance`. Se corrigió a `AVERAGE` y se contrastaron las siete medidas de esa tabla dinámica con el contrato analítico y el modelo de 40 proveedores.

| Evidencia final de la fase 12 | Resultado |
| --- | --- |
| Regresión posterior a los ajustes visuales | 9 de 9 pruebas aprobadas |
| Controles de calidad | 35 `PASS`, 0 `WARNING`, 0 `FAIL`, 0 excepciones |
| Criterios de finalización | 32 de 32 aceptados |
| Defectos críticos conocidos al cierre | 0 |
| Apertura del libro después de cerrarlo | Sin advertencias de reparación |

La [revisión de aceptación final en español](phases/PHASE_12_ACCEPTANCE.es.md) contiene los 32 criterios. El [registro de pruebas en inglés](TESTING.md) documenta los casos, comprobaciones de regresión y evidencia de auditoría.

## Artefactos para revisión

- [Libro de Excel con macros](../workbook/ProcureFlow.xlsm) y [guía de usuario](USER_GUIDE.es.md).
- [Código de Power Query](../power-query/README.es.md) y [módulos VBA](../vba/README.es.md).
- [Vista previa del portafolio](../README.es.md#vista-previa-del-proyecto) y [referencia técnica](TECHNICAL_OVERVIEW.es.md).
