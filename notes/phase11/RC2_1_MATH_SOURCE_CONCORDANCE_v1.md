# MADELEINE — F11 RC2.1 | Concordancia de fuentes matemáticas

**Fecha:** 2026-11-15  
**Estatus:** `PREPUBLICATION_MATH_SOURCE_GATE_PARTIAL_PASS`; aprobación de monografía integral: **BLOQUEADA**.  
**Conservación:** no cambia Tomos I–III, Fase 10, X670–X675, release `v0.2.1` ni Zenodo.

## Fuentes inspeccionadas de manera directa

- `F11(2).txt`, 19.704 líneas, SHA-256 `8DD67FE775246E8BA095DC64C2E6B1C60540D5C37B69FFE59B60C0F8924FB424`.
- `F11(1).txt`, 4.306 líneas, SHA-256 `A2AD1BC8D7C7DED185D034E0D94836C099D26AC9CCD84F090983FB6AF629910C`. **Hallazgo:** es una reproducción *literal* de `F11(2).txt` desde la línea 15.399. No sirve de testigo independiente para corregir el tramo 025–030.
- `X674_ANALYTIC_REVIEW_INPUTS_v1.zip`, 16 miembros, SHA-256 `01B4CD7CE829D0547045D4CE18A4402B2C614AC47410FDB80AD9A6DC11BA9665`. Dentro: `d5_native_lab.py`, SHA-256 `BBDE69B8D02DC9C79E2799D6394ADBC8787269824237BEE8E4CE2EAC621424DF`; `X670_enlarged_tube.py`, SHA-256 `33276980E67F30B24130868B1B2F8D93C66DC3CF04774FEC47F2908ACDD9399B`.
- Archivo de trayectoria `d5_native_v06/series.csv` dentro del ZIP de evidencia: **4001** registros de datos.
- PDF RC2 local congelado (sin sustituir en GitHub): SHA-256 `A0B2B37177DF53D29778F65FEFC09A923B2861D211E2A810D5DAAAC2FA9D532B`.

## Depuración de las 291 alarmas RC2

| Clasificación original | Total | Cotejo RC2.1 |
|---|---:|---|
| Matemáticas fragmentadas | 176 | **1** pasaje de memoria verificado con código; **175** pendientes |
| Cierre de fórmula sin apertura | 90 | **90** pendientes |
| TeX sin delimitadores de bloque | 25 | **1** pasaje de reloj verificado; **5** falsos bloqueos de *display math* (prosa con fórmula inline); **19** pendientes |
| **Total** | **291** | **2** cotejos primarios, **5** reclasificaciones de detector, **284** pendientes |

**Verificaciones específicas que pueden incorporarse en una futura edición:**

1. `F11(2).txt:6682–6742` → `d5_native_lab.py:251–256`: actualización exacta de memoria. **Es `+a_m*c[n]` y NO `+a_m*mem[n]`.**
2. `F11(2).txt:11446–11456` → `d5_native_lab.py:265–272`: reloj adaptativo con términos lineales, cúbico y saturación a `[0.05,0.14]`.

**Cinco falsos bloqueos de delimitación de fórmula de bloque:** F11(2) líneas **698–699, 1658, 1863–1864, 1882 y 1917**. Son fragmentos de *prosa con matemáticas inline*. Ello **no equivale** a aceptar automáticamente su precisión matemática.

## Comprobaciones simbólicas independientes

Con `SymPy`, sobre ramas regulares y sin repetir los cálculos de X670:

- Hessiano directo de posición frente a regla del producto: **49/49 PASS**.
- Hessiano de exponencial de coherencia: **49/49 PASS**.
- Hessiano de memoria sobre ramas de signo fijo: **49/49 ZERO**.
- Hessiano de reloj adaptativo: **49/49 PASS**.
- Gradiente radial: **7/7 PASS**.

Estas identidades no sustituyen los **149.548 hessianos intervalares**, las condiciones de ramas ni la inducción de X670–X675. El cierre finito F11-CORE-031 permanece descrito como candidato computacional auditado internamente.

## Edición y preservación

El nuevo suplemento RC2.1 se entrega **localmente** en PDF maquetado (5 páginas), fuente Markdown, script verificador, QA y tabla íntegra de las 291 incidencias. **No se publica un nuevo PDF integral como definitivo** ni se sustituye el binario RC1 de esta rama.

El mapa del corpus sigue siendo:

- Tomo I = fundamento;
- Tomo II = canon, jerarquía y traducción;
- Tomo III = metodología, admisión, demos, claims y continuidad;
- F11 = **anexo científico posterior**, no refundación del canon.

**Gate:** `MERGE_NOT_AUTHORIZED`, `ZENODO_UNCHANGED`. Para RC3: resolver las 284 brechas remanentes o retirarlas claramente del cuerpo demostrativo, revisar ecuaciones compuestas y cerrar procedencia/reproducibilidad del paquete publicable.
