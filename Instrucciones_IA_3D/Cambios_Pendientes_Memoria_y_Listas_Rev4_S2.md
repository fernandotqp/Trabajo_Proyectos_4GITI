# Checklist de Cambios Pendientes en Memoria, Listas y Presupuesto — Subsistema 2 (Rev. 4)

**Proyecto:** Planta de Servicios Auxiliares Industriales — Subsistema 2 (Agua de enfriamiento)  
**Fecha:** 28–29/11/2026  
**Referencia P&ID vigente:** `SP-PID-201` — Rev. 4 (`P&ID_SUBSISTEMA_2_Limpio.dwg` / `P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf`)  
**Modelo 3D vigente:** `3D_S2.dwg` (sincronizado al 100 % con el P&ID Rev. 4)

---

## 1. Resumen de lo YA realizado en AutoCAD Plant 3D (P&ID + Modelo 3D)

Toda la parte gráfica y de base de datos CAD está terminada y verificada:

1. **Nuevo P&ID limpio y sin cruces (`P&ID_SUBSISTEMA_2_Limpio.dwg` y `Documentos/P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf`):**
   - Hoja oficial `PID ISO A1 Title Block` (`1:1`, estilo `PID.ctb`), **1 única página** sin hojas en blanco y **0 cruces de líneas**.
   - **Drawing Number** corregido en el cajetín a **`SP-PID-201`**.
   - Añadida fila **Rev. 4 (`28/11/2026`)** en la tabla de revisiones y bloque de **General Notes**.
   - Líneas químicas desde S5 actualizadas a **`8-PVC-U-CWR-L-501-C`** (hipoclorito sódico) y **`8-PVC-U-CWR-L-502-C`** (antiincrustante), ambas en **`DN8` y `PVC-U`**.
   - Símbolo y rótulo de **caña de inyección `IQ-501 (Caña PVDF)`** en la acometida de `L-501-C` sobre `L-201-A`, aguas arriba de `MX-501`.
   - Nota explícita sobre `L-502-C`: *«Nota (L-502-C): Material pendiente de confirmar compatibilidad con el producto»*.
   - Alineación 100 % con el modelo 3D: `S2-TT-202` sobre `L-201-E` a la salida de `CT-201`, `S2-AT-207` sobre `L-201-A` aguas arriba de `L-201-F`, filtros en Y etiquetados como **`ST-201A`** y **`ST-201B`** (`DN200`), orden en impulsión de bombas `HA-201/202 → S2-PI-201-A/B → HV-202/204`, y bocas en contracorriente de `E-201` idénticas al 3D.
   - *(Se conserva además intacto `P&ID_SUBSISTEMA_2.dwg` / `P&ID_SUBSISTEMA_2_Rev4.pdf` también actualizado a Rev. 4).*

2. **Modelo 3D (`3D_S2.dwg` y `Piping.dcf`):**
   - Acometidas `DN8` en `X = 7.800 mm` (`L-502-C`) y `X = 9.000 mm` (`L-501-C`) actualizadas en metadatos y etiquetas 3D a **`PVC-U`**, con caña **`IQ-501` en `PVDF`** en `L-501-C` y nota de compatibilidad pendiente en `L-502-C`.
   - Válvulas de control `S2-LV-201` (`DN20`), `S2-AV-207` (`DN25`) y `S2-LV-211` (`DN25`) con actuador eléctrico a `230 V / 50 Hz`.
   - Rejilla (`StructureGrating`) de la plataforma `+4,00 m` ejecutada con los **5 pasos circulares** (`Ø260 mm` en las 4 líneas `DN150` de `E-201` y `Ø220 mm` en `L-201-G` `DN50` bajo `TK-201`).
   - Descripciones individuales verificadas en los 8 instrumentos 3D.

---

## 2. Cambios que hay que hacer en `Memoria Subsistema2.docx`

### 2.1. Tabla de control de revisiones (al principio del documento)
- Actualizar la fecha de la fila **Rev. 4** a **`28/11/2026`** y completar su descripción con un texto equivalente a:
  > *«Adopción de actuadores eléctricos (230 V monofásica, 50 Hz) en las válvulas de control LV-201, AV-207 y LV-211 y lógica de reserva 1 + 1 de P-201A/B desde CCM. Acometidas químicas L-501-C y L-502-C en DN8 y PVC-U, con caña de inyección IQ-501 en PVDF en L-501-C y compatibilidad de material pendiente de confirmar en L-502-C. Actualización del P&ID SP-PID-201 a Rev. 4 e incorporación del apartado de Modelo 3D (incluidos pasos de tubería en rejilla de plataforma +4,00 m).»*

### 2.2. Apartado «Dimensionamiento de la potencia y capacidad de los componentes (balances térmicos)»
- **Eliminar literalmente la frase:**
  > ~~*«El dato está confirmado con la dirección del proyecto.»*~~
  *(Requisito directo del punto 3 de los integradores).*
- Mantener la justificación técnica tal cual: se adopta el caso de diseño de `120 m³/h` y `ΔT = 8 °C` (`≈ 1.110 kW`) porque es el caudal nominal fijado para las bombas `P-201A/B` en el StudentPack y cubre de forma segura tanto `1.110 kW` como `500 kW`.

### 2.3. Apartado «Dimensionamiento de líneas» y párrafo «Inyecciones separadas»
- En la tabla/texto de las líneas **`L-501-C`** y **`L-502-C`** y en el párrafo **«Inyecciones separadas»**, precisar:
  1. Ambas líneas procedentes del Subsistema 5 (`L-501-C`, dosificación de hipoclorito sódico; `L-502-C`, dosificación de antiincrustante) son **`DN8` en `PVC-U`** (conforme a la nota (2) de interconexiones con S5).
  2. La acometida de **`L-501-C`** sobre `L-201-A` (`X = 9.000 mm`, aguas arriba de `MX-501`) incorpora una **caña de inyección `IQ-501` ejecutada en `PVDF`**.
  3. En la línea **`L-502-C`** (`X = 7.800 mm`, aguas arriba de `MX-501`), indicar expresamente: **«material `PVC-U` pendiente de confirmar compatibilidad química con el producto comercial seleccionado»**.

### 2.4. Apartado de dimensionamiento de bombas `P-201A` y `P-201B`
- En la frase *«Cada bomba dispone de válvula de aislamiento en aspiración e impulsión, filtro en Y en la aspiración y válvula de retención en la impulsión»*, añadir los tags entre paréntesis para trazabilidad 1:1 con el P&ID Rev. 4 y el 3D:
  - Aislamiento en aspiración (`DN200`): **`HV-201`** y **`HV-203`**.
  - Filtros en Y en aspiración (`DN200`): **`ST-201A`** y **`ST-201B`**.
  - Antirretorno en impulsión (`DN150`): **`HA-201`** y **`HA-202`**.
  - Manómetros locales en impulsión: **`PI-201-A`** y **`PI-201-B`**.
  - Aislamiento en impulsión (`DN150`): **`HV-202`** y **`HV-204`**.

### 2.5. Apartado «Actuadores eléctricos y configuración 1 + 1»
- Sustituir la referencia antigua *«que figura en el P&ID congelado (Rev. 3)»* por **`que figura en el P&ID SP-PID-201 (Rev. 4)`**, señalando que en las *General Notes* del propio P&ID Rev. 4 ya queda indicado el accionamiento eléctrico modulante (`230 V, 50 Hz`) de `S2-LV-201`, `S2-AV-207` y `S2-LV-211` (sin consumo de aire de instrumentos del S4).

### 2.6. Apartado «Modelo 3D en AutoCAD Plant 3D»
- **Subapartado «Inyecciones químicas del Subsistema 5 (`DN8`)»:** actualizar el texto indicando que las acometidas en `X = 7.800 mm` (`L-502-C`) y `X = 9.000 mm` (`L-501-C`) están especificadas en **`DN8` `PVC-U`** (pendiente de confirmar compatibilidad con el producto en `L-502-C`), incorporando en `L-501-C` la **caña de inyección `IQ-501` en `PVDF`**.
- **Pasos de tuberías en plataforma `+4,00 m`:** añadir una frase indicando que la rejilla (`StructureGrating`) de la plataforma `+4,00 m` cuenta con **5 aberturas circulares de paso** (`Ø260 mm` para los cuatro tramos verticales `DN150` de `E-201` y `Ø220 mm` para la línea `L-201-G` `DN50` bajo `TK-201`), evitando interferencias geométricas entre tuberías y tramex.

---

## 3. Cambios en `Subsistema_2_Lista_de_Lineas.docx` (y otros entregables)

1. **Cabecera del documento `Subsistema_2_Lista_de_Lineas.docx`:**
   - **Fecha:** `28/11/2026`
   - **Referencia P&ID:** `SP-PID-201 — P&ID_SUBSISTEMA_2 (Rev. 4)`
   - **Revisión / Estado:** `Rev. 4 – Caso de diseño (120 m³/h · 1.110 kW)` *(el archivo actual en `Documentos/` seguía en Rev. 2, y en Drive estaba en Rev. 3)*.
2. **Filas `L-501-C` y `L-502-C` en la tabla de líneas:**
   - **`L-501-C`** (`DN8`): indicar en material/especificación/observaciones **`PVC-U`; acometida con caña de inyección `IQ-501` en `PVDF` aguas arriba de `MX-501`**.
   - **`L-502-C`** (`DN8`): indicar en material/especificación/observaciones **`PVC-U` (material pendiente de confirmar compatibilidad con el producto), aguas arriba de `MX-501`**.
3. **Tabla de revisiones al final de la Lista de Líneas:**
   - Añadir la fila **Rev. 4 | `28/11/2026` | `L-501-C y L-502-C en DN8 PVC-U (caña IQ-501 en PVDF y nota de compatibilidad en L-502-C); actualización de referencia a SP-PID-201 Rev. 4`**.
4. **`Interconexiones_Subsistema2.docx` (opcional pero recomendable si se vuelve a subir):**
   - En las filas de `L-501-C` y `L-502-C`, añadir `PVC-U` (y `caña IQ-501 en PVDF` en `L-501-C`; *pendiente confirmar compatibilidad* en `L-502-C`).
5. **Páginas en blanco en los PDF (punto 4 de integradores):**
   - Al exportar desde Word a PDF (`Memoria`, `Lista de Líneas`, etc.), revisar el número total de páginas y borrar cualquier salto de párrafo final que genere una última hoja en blanco.
6. **Presupuesto CAPEX en Excel (`Subsistemas > PRESUPUESTO`, fecha límite lunes 30/11):**
   - Rellenar **precio, fuente/enlace o catálogo y fecha de consulta** en todas las filas del Subsistema 2:
     - Torre de enfriamiento `CT-201` (`120 m³/h`, `1.110 kW`, ventilador `7,5 kW`).
     - **Variador de frecuencia (VFD) de `7,5 kW` (`400 V` III)** para el ventilador de `CT-201` *(recordado expresamente por los integradores)*.
     - Bombas centrífugas horizontales `P-201A` y `P-201B` (`120 m³/h @ 3,5 bar`, `18,5 kW`, 2 uds.).
     - Intercambiador de calor de placas `E-201` (`≈ 102 m²`, `DN150`, AISI 316).
     - Tanque de compensación `TK-201` (`15 m³`, PRFV).
     - Válvulas de control motorizadas (`230 V`) `S2-LV-201` (`DN20`), `S2-AV-207` (`DN25`) y `S2-LV-211` (`DN25`), válvulas manuales/retención/filtros Y (`HV-201..204`, `HA-201..202`, `ST-201A/B`), caña `IQ-501` (`PVDF`, si no la presupuesta S5) e instrumentación.

---

## 4. Tabla de verificación rápida de coherencia 100 % (P&ID Rev. 4 ↔ 3D ↔ Memoria)

| Elemento / Línea | P&ID Rev. 4 (`SP-PID-201`) | Modelo 3D (`3D_S2.dwg`) | Memoria y Listas (Rev. 4) |
|---|---|---|---|
| **Torre y ventilador** | `CT-201` + `VARIADOR VENTILADOR CT-201` | `CT-201` en `(0, 0, 0)` | `CT-201` (`+0,0 m`, motor `7,5 kW` + VFD) |
| **Bombas (1 + 1)** | `P-201A` y `P-201B` simétricas | `P-201A` `(6500,800,0)` y `P-201B` `(6500,2700,0)` | `120 m³/h @ 3,5 bar`, motor `18,5 kW` (`1+1`) |
| **Tren aspiración bombas** | `HV-201/203` (`200`) → `ST-201A/B` (`200`) | `HV-201/203` → `ST-201A/B` (`DN200`, `16HC01`) | Compuerta `DN200` + filtro Y `DN200` |
| **Tren impulsión bombas** | `HA-201/202` → `S2-PI-201-A/B` → `HV-202/204` (`150`) | `HA` (`Z=1197`) → `PI` (`Z=1500`) → `HV` (`Z=1655`) | Retención + manómetro + compuerta `DN150` |
| **Intercambiador (+4,0 m)** | `E-201` (izq.: `L-201-K/B`; dcha.: `L-201-D/C`) | `E-201` `(13250,1900,4030)` bocas idénticas | Placas `≈ 102 m²` en contracorriente (`+4,0 m`) |
| **Tanque expansión (+4,0 m)** | `TK-201` (`L-201-G`, `L-201-H`, `L-201-I`) | `TK-201` `(16900,2500,4030)` | `15 m³` PRFV a `+4,0 m` |
| **Reposición y llenado** | `20-SCH40-CWR-L-101-B` y `25-16HC01-CWR-L-201-I` | `L-101-B` (`DN20`) y derivación `L-201-I` (`DN25`) | `L-101-B` (`2,2 m³/h`, `DN20`) y `L-201-I` (`DN25`) |
| **Químicos S5** | `8-PVC-U-CWR-L-502-C` y `8-PVC-U-CWR-L-501-C` + `IQ-501 (PVDF)` | `DN8 PVC-U` (`X=7800` y `X=9000`) + `IQ-501 PVDF` | `DN8 PVC-U`, caña `IQ-501 PVDF`, nota en `L-502-C` |
| **Lazo Tª torre (`202`)** | `S2-TT-202` en `L-201-E` bajo `CT-201` → `S2-TIC-202` → VFD | `S2-TT-202` en `(3900,1750,378)` sobre `L-201-E` | `TT-202` en `L-201-E` (salida de torre) |
| **Lazo purga (`207`)** | `S2-AT-207` en `L-201-A` antes de `L-201-F` → `AIC-207` → `AV-207` | `S2-AT-207` (`X=7000`) antes de `L-201-F` (`X=7300`) | `AT-207` en `L-201-A` antes de `L-201-F` (`DN25`) |
| **Actuadores válvulas control** | `S2-LV-201`, `S2-AV-207`, `S2-LV-211` (Nota 1: `230 V, 50 Hz`) | `Regulating valve PN 16, C, Electric` (`230 V`) | Eléctricos modulantes `230 V, 50 Hz` (sin aire S4) |
