# MADELEINE — RC2.2 | Auditoría de fragmentos TeX y cierres de fórmula

**Fecha:** 2026-11-15  
**Estado:** `PARTIAL_SOURCE_AND_MATH_AUDIT_NOT_RELEASE_READY`  
**Rama:** `publication/f11-core-001-031-rc1`  
**PR:** https://github.com/meddyrico-beep/madeleine-publication/pull/1

## Alcance

Se relee la fuente de `F11(2).txt` y se coteja el código congelado `d5_native_lab.py` aportado por `X674_ANALYTIC_REVIEW_INPUTS_v1.zip`. El objetivo es **editar fórmulas sin alterar resultados**, no crear nueva ciencia, retocar el certificado ni reabrir Tomos I–III.

Entrada longitudinal:
`F11(2).txt`, SHA-256 `8DD67FE775246E8BA095DC64C2E6B1C60540D5C37B69FFE59B60C0F8924FB424`.

Paquete X674:
SHA-256 `01B4CD7CE829D0547045D4CE18A4402B2C614AC47410FDB80AD9A6DC11BA9665`.

## Resultado de los 19 fragmentos TeX pendientes

| Evidencia de reconstrucción | Incidencias |
|:--|--:|
| Fórmulas comprobadas por código D5 congelado y derivación matemática | 3 |
| Fórmulas reconstruibles por álgebra interna y contexto fuente, sin testigo externo independiente | 14 |
| Fórmulas cuyo identificador/fuente original sigue ambiguo | 2 |
| **Total examinado** | **19** |

Los **tres** cotejos primarios corresponden a:
- `F11-CORE-016`, líneas 10090–10093: identidad de aceleración bajo la inversión de signos.
- `F11-CORE-018`, líneas 11953–11957: factor de expansión de una perturbación simultánea de posición y velocidad.
- `F11-CORE-028`, líneas 17394–17398: primera respuesta de fase a un impulso de memoria.

**Aclaración importante (F11-CORE-018):** el aparente conflicto entre el coeficiente `0.35` de la transcripción y el coeficiente `alpha_tau=0.31` de D5 **no existe**. La perturbación del pasaje modifica tanto `tau` como `vtau`, por lo cual hay contribuciones `0.31+0.04=0.35`. El factor calculado con `h0=0.11` es `1.096447548899501`, acorde con el registro original y compatible con expansión de un paso, no inestabilidad global.

**Dos reconstrucciones no admisibles todavía en texto público afirmativo:**
- `F11-CORE-005`, línea 3349: el predicado registrado `c(c)=y` puede pretender `P(c)=y`, pero necesita fuente del operador/proyección para su corrección editorial autorizada.
- `F11-CORE-009`, líneas 5277–5284: el miembro izquierdo de la coordenada vertical se infiere como `z_{5,i}`, pero no está sustentado por el `d5_native_lab.py` de X674 (otra línea de modelo).

## Los 90 cierres de fórmula

Hay 20 cierres que coinciden inmediatamente con el final de una de las 25 incidencias TeX originales:
- **18** conciliados con fórmulas editorialmente recuperadas o verificadas (incluye reloj D5 de RC2.1).
- **2** acompañan las fórmulas de identificador ambiguo.
- **70** cierres no tienen pareja inmediatamente anterior en el detector y siguen abiertos.

No se deducen nuevas identidades matemáticas de esa asociación: es una reconstrucción de **delimitadores**.

## Nueva contabilidad del registro de 291 alertas

| Grupo | Abiertas |
|:--|--:|
| Fuente matemática fragmentada (176 originales, 1 cotejada en RC2.1) | 175 |
| Fórmulas TeX con identificador pendiente | 2 |
| Cierres de bloque no aclarados | 72 |
| **Total de alertas editoriales pendientes** | **249** |

Esta reducción de 284 a 249 es editorial, y **no** equivale a 35 nuevos teoremas ni a verificación matemática externa. Los 14 casos reconstruidos algebraicamente deben conservar etiquetas de procedencia hasta que se cotejen con una fuente textual independiente, si existe.

## Material de revisión

Se generó un **anexo PDF de 12 páginas**, con las 19 fórmulas, contexto original, justificaciones, pruebas elementales y relación de cierres; su SHA-256 es:

`60AD2BDDCDF19B25D471E757C1BB4E01A8D72D0D38A5A1A4D8DDFD2BB34A4563`

El paquete local de auditoría contiene fuente Markdown, PDF, CSV/JSON de las 291 alertas, scripts reproducibles, QA y manifiesto SHA256. **No se sustituye aún el PDF principal de F11 en la PR:** quedan 249 alertas sin cierre editorial.

## Autoridad canónica y siguiente gate

- **Tomo I:** fundamento; intacto.
- **Tomo II:** canon y jerarquía; intacto.
- **Tomo III:** método y admisión; intacto, F11 como anexo de continuidad sujeto al criterio de sus capítulos 20–23.
- **Fase 10:** resultados positivos/negativos y reservas intactas.
- **X670–X675:** testigos originales y alcance de 436 pasos intactos.
- **GitHub v0.2.1 / Zenodo:** historia congelada, sin cambios.

**Decisión:** `PR_DRAFT / MERGE_BLOCKED / ZENODO_UNCHANGED`.

Siguiente trabajo permitido: revisar los 72 cierres restantes, priorizar los 175 fragmentos matemáticos degradados según dependencia de claims y componer una nueva edición integral solo con fórmulas verificables y reservas explícitas.
