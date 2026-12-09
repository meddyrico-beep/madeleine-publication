# MADELEINE — F11 RC2.3 | Revisión estructural de cierres y fragmentos

**Fecha:** 2026-12-09  
**Estado:** `SOURCE_TRIAGE_COMPLETE / MATH_SEMANTIC_ACCEPTANCE_OPEN / PREMERGE_BLOCKED`  
**Autoridad:** auditoría documental, no ampliación de claims ni resultado experimental nuevo.

## Entradas verificadas

- `F11(2).txt`, 19.704 líneas, SHA-256 `8DD67FE775246E8BA095DC64C2E6B1C60540D5C37B69FFE59B60C0F8924FB424`.
- `F11_RC2_2_REGISTRO_291.csv`, 291 alertas, SHA-256 `2EA96F978D00638E56133DA9DD172D9C881476444694EC2CE19475428F29B5E8`.
- `X674_ANALYTIC_REVIEW_INPUTS_v1.zip`, SHA-256 `01B4CD7CE829D0547045D4CE18A4402B2C614AC47410FDB80AD9A6DC11BA9665`; se utilizó el código D5 congelado para cotejo puntual.

## Resultado de la revisión

**Los 70/70 cierres antes sin pareja fueron localizados y examinados estructuralmente:**
- 34 inmediatamente precedidos de expresiones TeX;
- 25 precedidos de una llave final `}`;
- 10 precedidos de fórmulas o tokens matemáticos;
- 1 sin contenido de fórmula (`F11-CORE-027`, fuente 16846–16850).

De los **176/176 fragmentos degradados** en el inventario histórico:
- 129 son flujos fragmentados sin testigo compacto detectable con el criterio de cribado;
- 23 contienen candidatos compactos que necesitan cotejo semántico;
- 24 incluyen prosa extensa mezclada con extracción matemática; requieren separación y revisión de posibles falsos positivos.

Las clases son **diagnósticos textuales automáticos**, no pruebas matemáticas ni reconstrucciones certificadas. Se conservan las **249 alertas abiertas declaradas tras RC2.2** hasta una decisión individual sustentada por fuente suficiente.

## Dos casos concretos

1. **F11-CORE-014, línea 8468:** aparece la cola `-0.055m_n+u_n` sin lado izquierdo. El código D5 congelado (`d5_native_lab.py:251–256`) y el parámetro `rho=0.945` sí respaldan la identidad local:
   ```text
   m[n+1] - m[n] = -0.055*m[n] + u[n]
   ```
   Este cotejo se limita al modelo D5 nativo. No certifica LAC→D5 ni el resto de la monografía.
2. **F11-CORE-027, línea 16850:** después de «Por tanto:» la fuente contiene líneas vacías y un `]` sin ecuación. **No se debe rellenar una demostración ausente mediante inferencia.**

También requieren inspección prioritaria CORE-002:891 (expresión previa sin izquierda), CORE-022:13551 (residuo matricial sin declaración completa) y CORE-030:18707–18758/19167 (cociente de umbral fragmentado y evolución aproximada sin izquierda).

**Prioridad de cotejo detallado:** los núcleos 017, 022, 023, 024, 026, 027 y 030 acumulan 49 tramos degradados. Se trata de una prioridad de riesgo editorial por proximidad al certificado y a la aproximación histórica, no de 49 fallas científicas.

## Preservación y reglas de publicación

- Mantener Tomos I–III, Fase 10, los archivos y hashes X670–X675 y el tag `v0.2.1` intactos.
- Mantener F11 como anexo de continuidad bajo Tomo III, capítulos 20–23. No promover la candidata de 436 pasos a garantía universal.
- Las reparaciones tipográficas requieren contraste de fórmula completa y su papel en la prueba; si no existe testigo original, marcar `SOURCE_UNAVAILABLE` y retirar o limitar la inferencia.
- El paquete autocontenido completo para reproducir X670–X673b sigue pendiente de revisión; no declarar replay autónomo desde RC1.
- El PDF integral RC1 **no se sustituye** por este informe. RC2/RC2.1/RC2.2/RC2.3 son artefactos de revisión.
- Solo tras el gate de contenido, hashes, reproducción, privacidad, derechos y preservación se podrá considerar merge + nuevo tag y nueva **versión del registro Zenodo existente**, evitando un depósito independiente que rompa el linaje DOI.
- **No** se ha hecho merge, creado release o actualizado Zenodo por esta auditoría.

## Evidencia local y reproducibilidad

Se han generado en el entorno de revisión un PDF de 5 páginas, reporte Markdown, CSV individual de 70 cierres, CSV individual de 176 fragmentos, registro extendido de 291 entradas, QA JSON, script de clasificación y paquete ZIP. La reproducción del script requiere los archivos originales `F11(2).txt` y `X674_ANALYTIC_REVIEW_INPUTS_v1.zip` externos al paquete; las fuentes brutas no deben redistribuirse automáticamente sin revisión de privacidad y derechos.

**Dictamen:** `RC2.3 STRUCTURAL_TRIAGE_PASS`; `SCIENTIFIC_PUBLICATION_GATE_OPEN`; `ZENODO_UNCHANGED`.
