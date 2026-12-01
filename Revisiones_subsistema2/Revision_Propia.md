# Auditoría Exhaustiva del Proyecto — Subsistema 2 (Agua de Enfriamiento)

- **Fecha de auditoría:** `01/12/2026`
- **Responsables del subsistema:** Fernando Ramírez Alonso · Fernando Torres-Quevedo Paz
- **Alcance auditado:** Documentación Word en raíz y `Documentos/`, planos P&ID (`.dwg` y `.pdf`), bases CAD de Plant 3D (`ProcessPower.dcf`, `Piping.dcf`, `3D_S2.dwg`), contraste frente a `StudentPack.pdf` y la Auditoría de Integradores MIO (`corte 26/11/2026`, págs. 3 y 6).
- **Dictamen global actual:** **NO CONFORME (pendiente de cierre antes de la entrega final)**

> [!IMPORTANT]
> El modelo 3D (`3D_S2.dwg`) y el P&ID limpio (`P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf`) están muy avanzados, pero **la documentación Word no incorpora todavía los cambios de la Rev. 4** ([Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md](Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md)) **ni las exigencias clave de la Auditoría MIO (pág. 3)**. Además, persisten fallos de planteamiento termodinámico/hidráulico, códigos de servicio erróneos y archivos duplicados o contradictorios que conviene corregir antes de entregar hoy.

---

## Documentación e inventario inspeccionado

- **P&ID:** `P&ID_SUBSISTEMA_2_Limpio.dwg` / `Documentos/P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf`, `P&ID_SUBSISTEMA_2.dwg` / `Documentos/P&ID_SUBSISTEMA_2_Rev4.pdf`, `Documentos/P&ID_SUBSISTEMA_2_23_11.pdf`, `ProcessPower.dcf`.
- **Modelo 3D:** `PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/PLANT 3D Models/3D_S2.dwg`, `Piping.dcf`.
- **Documentación técnica:**
  - `Documentos/Memoria Subsistema2.docx`
  - `Documentos/Subsistema_2_Lista_de_Lineas.docx` y copia duplicada `Subsistema_2_Lista_de_Lineas.docx` (raíz)
  - `Documentos/Lista_instrumentos_S2.docx` y copia duplicada `Lista_instrumentos_S2.docx` (raíz)
  - `Documentos/LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx`
  - `Documentos/Interconexiones_Subsistema2.docx`
  - `Documentos/Subsistema_2_Tabla_Equipos_y_Justificacion.docx`
  - `Documentos/Comparacion_alternativas_S2.docx`
  - `Documentos/DIAMETROS_SUBSITEMA2.docx`
  - `README.md` y `Instrucciones_IA_3D/Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md`

---

## 1. Problemas de planteamiento y cálculos (aspectos evaluables por el profesor)

### 1.1. [CRÍTICO] Cálculo hidráulico de pérdidas de carga y tabla de `P/T` de diseño mecánico ausentes en la Memoria
- **Situación:** En [Memoria Subsistema2.docx](../Documentos/Memoria%20Subsistema2.docx) se toman directamente los `3,5 bar(g)` del `StudentPack` para seleccionar `P-201A/B` (`16,7 kW` → motor `18,5 kW`) sin justificar mediante Darcy–Weisbach las pérdidas de carga del circuito de impulsión (`L-201-A → MX-501 → L-201-K → E-201 a +4,0 m → L-201-B → boquillas de CT-201 a +3,8 m`).
- **Comprobación numérica con longitudes reales de `3D_S2.dwg`:**
  - Longitud conjunta en `DN150` (`L-201-A` `5,14 m` + `L-201-K` `3,77 m` + `L-201-B` `13,82 m`) = `22,73 m`; a `120 m³/h` (`DI = 159,3 mm`, `v = 1,67 m/s`, `f ≈ 0,017`) las pérdidas en tubería + accesorios son de `≈ 1,5 m c.a. (≈ 0,15 bar)`, el desnivel + boquillas de pulverización en torre `≈ 7,5 m c.a. (≈ 0,75 bar)`, `MX-501` `≈ 2–4 m c.a.` y `E-201` `≈ 5–8 m c.a.`, sumando `≈ 18–20 m c.a. (≈ 1,8–2,0 bar)` por debajo de los `3,5 bar(g)` nominales.
- **Acción:** Incorporar este desglose hidráulico completo en la Memoria (también exigido expresamente por MIO pág. 3) junto con una **tabla de condiciones de diseño mecánico (`P_diseño` y `T_diseño`)** que justifique por qué `16HC01 / PN16` y `T_diseño` cubren con margen `3,5 bar(g)` y `38 °C`.

### 1.2. [ALTO] Planteamiento termodinámico de `CT-201`: salto `35 → 27 °C` sin mencionar la temperatura de bulbo húmedo (`T_bh`)
- **Situación:** El `StudentPack` (§2) establece `T_amb,máx = 35 °C`. Enfriar agua hasta `27 °C` con aire ambiente a `35 °C` únicamente es posible en una torre evaporativa porque el límite termodinámico es la **temperatura de bulbo húmedo (`T_bh`)**, no la seca.
- **Riesgo académico:** No explicar que en verano en Tarragona `T_bh ≈ 23–24 °C` (resultando un *approach* realista de `3–4 K` y un rango `8 K`) deja sin justificación física la cifra de `27 °C` frente al aire a `35 °C`.

### 1.3. [ALTO] Ecuación de `NPSHa` incompleta y riesgo de descebado según cotas reales del 3D
- **Situación:** La Memoria escribe `NPSHa = (P_atm − P_v)/(ρ·g) − h_f`, omitiendo el término de altura estática de aspiración `+ z_s`.
- **Contradicción entre documentos y 3D:**
  - En `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` (§3.3) se adopta una lámina de agua operativa de **`+0,25 m`** en la balsa de `CT-201`.
  - En `3D_S2.dwg` (`Piping.dcf`), las bridas de aspiración `N-1` de `P-201A` y `P-201B` están en `Z = +500 mm` (`+0,50 m`) y los ejes `L-201-E` / válvulas `HV-201`/`HV-203` en `Z = +460,3 mm` (`+0,46 m`).
  - Eso implica **`z_s = −0,25 m` (aspiración negativa)**: unas bombas centrífugas horizontales convencionales perderían el cebado al parar.
- **Acción:** Incluir `+ z_s` en la fórmula de `NPSHa` y definir un nivel operativo normal de balsa `≥ +0,60 m` (coherente con el transmisor `S2-LT-201` en `Z = 400 mm` y la entrada de reposición `N-3` a `Z = 600 mm`) para asegurar aspiración en carga (`z_s > 0`).

### 1.4. [ALTO] Capacidad útil real de `TK-201` en `3D_S2.dwg` inferior a los `15 m³` exigidos
- **Situación:** En `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` (§3.1) se dimensiona `TK-201` con `Ø 2.450 mm` (`A = 4,714 m²`) y `H = 3.600 mm`, necesitando **`3,18 m`** de lámina de agua para alojar **`15,0 m³`** útiles.
- **Fallo en `3D_S2.dwg` (`Piping.dcf`):** El fondo de `TK-201` apoya en `Z = +4.030 mm`, pero la boquilla de rebose `N-2` (`L-201-H`, `DN50`) está colocada en **`Z = +6.830 mm` (`+2,80 m` sobre el fondo)**. El volumen máximo hasta el eje del rebose es `4,714 × 2,80 ≈ 13,2 m³ < 15,0 m³` requeridos por el `StudentPack` (§5.2).
- **Acción:** Subir en el 3D la boquilla de rebose `N-2` y el tramo horizontal inicial de `L-201-H` al menos `400 mm` (p. ej. a `Z ≈ 7.210–7.250 mm`) para superar los `3,18 m` de lámina útil.

### 1.5. [MEDIO] Justificación térmica de `E-201` (`LMTD = 3 K` y `U = 4.000 W/m²·K`)
- Con `27 → 35 °C` (torre) y `38 → 30 °C` (planta) existe un cruce de temperaturas de `5 °C` (`35 °C > 30 °C`) y un `NTU = 8 / 3 = 2,67`, que requiere obligatoriamente contracorriente pura en un paso.
- Un coeficiente global `U = 4.000 W/(m²·K)` incluyendo ensuciamiento con agua abierta de torre es exigente: conviene añadir una breve justificación indicando placas de alta turbulencia (`ΔP ≈ 0,5–0,8 bar`) con bajo factor de ensuciamiento (`R_f ≤ 0,5·10⁻⁴ m²·K/W`) gracias a la filtración a `100 µm` en S1, el tratamiento biocida/antiincrustante de S5 y el carácter desmontable del intercambiador.

### 1.6. [MEDIO] Discrepancias numéricas menores y redacción en documentos de cálculo
1. **Velocidades en líneas auxiliares:**
   - La Memoria y la Lista de Líneas citan `UNE-EN 10220` (`DI = 27,3 mm` en `DN25` y `DI = 21,7 mm` en `DN20`). Con esos diámetros internos, `0,54 m³/h` en `L-201-F` dan **`0,256 ≈ 0,26 m/s`** (no `0,27 m/s`, que corresponde a `Sch 40`), y `2,2 m³/h` en `L-101-B` dan **`1,65 m/s`** en `UNE-EN 10220` o **`1,78 m/s`** en `Sch 40` (criterio de S1), frente a los `1,69 m/s` escritos. Además, `3D_S2.dwg` usa tubos `DIN 2448` (`219,1×5,9`, `33,7×2,6`, `26,9×2,3`), por lo que conviene alinear la norma citada.
2. **Consumo de actuadores eléctricos contradictorio:**
   - `Memoria Subsistema2.docx` (`P67`) indica **`≈ 50 W` por actuador** (`150 W` totales).
   - `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx` indica **`≈ 20 W` por actuador (`≈ 0,06 kW` totales)**.
3. **Inconsistencias en [Comparacion_alternativas_S2.docx](../Documentos/Comparacion_alternativas_S2.docx):**
   - El OPEX eléctrico (`≈ 28 k€/año`) suma `16,7 kW` (potencia mecánica en eje, sin rendimiento de motor `η_m ≈ 0,92`) en lugar de potencia eléctrica absorbida de red (`≈ 18,2 kW`).
   - Los párrafos `P11` y `P12` se contradicen: `P11` afirma que *«la potencia del ventilador depende del calor que tiene que disipar»*, mientras `P12` dice *«la misma que en B ya que solo depende del caudal»*.
   - La conclusión (`§8`) sigue recomendando la **Alternativa A** (`500 kW · 54 m³/h`), aunque todo el proyecto adoptó finalmente la **Alternativa C** (`120 m³/h · 1.110 kW`).
4. **Nota hidrostática de `TK-201` en [Interconexiones_Subsistema2.docx](../Documentos/Interconexiones_Subsistema2.docx) (Nota 1):**
   - Afirma que la presión del circuito cerrado `L-201-C/D` la fija la planta principal y, a la vez, que `TK-201` es un vaso abierto a `+4,00 m` conectado a `L-201-D`. Físicamente, al estar conectado en un circuito cerrado de retorno, es el propio `TK-201` quien fija la presión estática en el punto de conexión (`≈ 0,39 bar(g)`); una presión estática superior en el retorno provocaría el desbordamiento continuo por `L-201-H`.

---

## 2. Discrepancias P&ID ↔ Memoria ↔ Listas ↔ 3D y desorden documental

### 2.1. [CRÍTICO] Código de servicio `CWR` erróneo en líneas de proceso, químicos, reposición y purga
Tanto en [P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf](../Documentos/P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf) como en `ProcessPower.dcf` y `Piping.dcf`, **todas** las líneas llevan el código `CWR` (*Cooling Water Return*), generando incoherencias graves:
- **Inyecciones químicas de S5:** `8-PVC-U-CWR-L-501-C` (hipoclorito sódico) y `8-PVC-U-CWR-L-502-C` (antiincrustante) están etiquetadas como retorno de agua de enfriamiento.
- **Líneas de impulsión/envío de agua fría:** `L-201-A`, `L-201-K` y `L-201-C` deberían identificarse como suministro (`CWS` o diferenciado de `CWR`).
- **Reposición desde S1 (`L-101-B`):** figura como `20-SCH40-CWR-L-101-B`; tratándose de agua bruta filtrada, debe acordarse un código común con S1 (p. ej. `RW`, coordinado también en `Auditoría MIO` y revisión cruzada de S1).
- **Purga (`L-201-F`):** debería diferenciar servicio de purga/efluentes (p. ej. `CWB`/`BD`) en lugar de `CWR`.

### 2.2. [CRÍTICO] Archivos duplicados, obsoletos y desincronizados en la carpeta
1. **Dos listas de líneas incompatibles:**
   - Raíz [Subsistema_2_Lista_de_Lineas.docx](../Subsistema_2_Lista_de_Lineas.docx): `Rev. 3 (23/11/2026)`, anota `L-502-C = 0,2 L/h (Pend. De confirmación)` y carece de fila `Rev. 4`.
   - [Documentos/Subsistema_2_Lista_de_Lineas.docx](../Documentos/Subsistema_2_Lista_de_Lineas.docx): `Rev. 4 (27/11/2026)`, volvió a poner `L-502-C = 5-50 L/h` y **sigue conservando en pág. 2 la mención a «líneas procedentes de S6»** (error ya advertido literalmente en MIO pág. 3).
2. **Dos listas de instrumentos incompatibles:**
   - Raíz [Lista_instrumentos_S2.docx](../Lista_instrumentos_S2.docx): `REV 3 (23/11)`, todos los tags **con prefijo `S2-`** (`S2-LT-201`, etc.).
   - [Documentos/Lista_instrumentos_S2.docx](../Documentos/Lista_instrumentos_S2.docx): sin nº de revisión ni fecha, todos los tags **sin prefijo `S2-`** (`LT-201`, etc.).
3. **Tres PDFs de P&ID conviviendo en `Documentos/`:**
   - [P&ID_SUBSISTEMA_2_23_11.pdf](../Documentos/P&ID_SUBSISTEMA_2_23_11.pdf) (obsoleto de `Rev. 3`).
   - [P&ID_SUBSISTEMA_2_Rev4.pdf](../Documentos/P&ID_SUBSISTEMA_2_Rev4.pdf) (conserva el solapamiento `HV-204 / HA-202` señalado en MIO pág. 3).
   - [P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf](../Documentos/P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf) (plano limpio sin cruces, aunque `ProcessPower.dcf` sigue registrando únicamente `P&ID_SUBSISTEMA_2.dwg` y arrastra un segmento huérfano `?-?-?-?` y el grupo muerto `L-601-A`).
4. **Archivo [DIAMETROS_SUBSITEMA2.docx](../Documentos/DIAMETROS_SUBSITEMA2.docx) obsoleto:** sigue reflejando la hipótesis antigua (`Reposición ~1 m³/h en DN25`, `Purga ~0,25 m³/h`, `Dosificación DN15`).
5. **Errata menor en [README.md](../README.md):** escribe *«Subsiste 2: Agua de enfriamiento»* en lugar de *«Subsistema 2»*.

### 2.3. [ALTO] Inconsistencia del prefijo `S2-` en instrumentación y numeración de lazos
- El `StudentPack` (§6.3) define el formato `[Letras][Número de lazo]` sin prefijo de subsistema (ej. `LT-201`), como hace el resto de subsistemas. Actualmente **P&ID y 3D usan `S2-`** (`S2-LT-201`), mientras `Memoria`, `CDPE`, `Tabla de Equipos` y `Documentos/Lista_instrumentos_S2.docx` **no lo usan** (`LT-201`). Hay que unificar un único criterio (preferiblemente retirar `S2-` según `StudentPack` §6.3 y MIO pág. 3).
- El número de lazo **`201`** está repetido en tres variables sin relación funcional (`LT-201/LIC-201/LV-201`, `PI-201-A/B` y `TI-201-A/B`).
- En P&ID y 3D aparece la línea `L-201-E-Ramal` (y un grupo sobrante `L-201-E-Ramal?` en `Piping.dcf`), que no figura como línea independiente en la Lista de Líneas.

### 2.4. [ALTO] Cambios de `Rev. 4` pendientes de volcar en Word
Todavía no se han aplicado en [Memoria Subsistema2.docx](../Documentos/Memoria%20Subsistema2.docx) ni en las listas las actualizaciones descritas en [Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md](Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md):
- Eliminar literalmente *«El dato está confirmado con la dirección del proyecto.»* (punto exigido por MIO).
- Actualizar la fila `Rev. 4` (`28/11/2026`), sustituir la referencia antigua `P&ID congelado (Rev. 3)` por `SP-PID-201 (Rev. 4)`, incorporar `DN8 PVC-U`, caña `IQ-501 (PVDF)`, nota de compatibilidad en `L-502-C`, tags `HV-201..204`, `HA-201..202`, `ST-201A/B` y los 5 pasos de tubería en rejilla `+4,00 m`.
- Numerar capítulos de la Memoria, corregir el encabezado (`Fernando RamírezFernando Torres-Quevedo` sin separación) y revisar saltos de página para evitar hojas finales o intermedias casi vacías.

### 2.5. [MEDIO] Detalles gráficos y de coherencia en P&ID y 3D
1. **`CT-201` en P&ID:** representada como depósito abierto genérico (`Open Top Tank`) en vez de símbolo de torre de enfriamiento con ventilador.
2. **Contradicción tanque abierto vs cerrado en `TK-201`:** en P&ID e `Interconexiones` (Nota 1) se describe como *tanque abierto*, mientras en `3D_S2.dwg` (`Piping.dcf`) es un depósito cerrado con boquillas superiores (`N-3` para `L-201-I` y `N-4` `DN50` de venteo en `Z = 7.796,4 mm`), por lo que conviene llamarlo **tanque atmosférico con venteo a la atmósfera**.
3. **Geometría de `E-201` en 3D:** las boquillas `N-1..N-4` en `Piping.dcf` distan `1.500 mm` en `X` (`12.500` a `14.000 mm`), frente a `650 mm` de ancho y `1.850 mm` de largo indicados en `Subsistema_2_Tabla_Equipos_y_Justificacion.docx`.
4. **Falta de válvulas de aislamiento en `E-201` y *bypass* en válvulas de control:** `E-201` no tiene válvulas de corte en P&ID ni en 3D (pese a citar válvulas en la Ficha de Equipos §3.5), y `LV-201`, `AV-207`, `LV-211` no llevan válvulas de aislamiento/*bypass* para mantenimiento en planta continua (`24 h / 350 días-año`).
5. **Maquetación de [P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf](../Documentos/P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf):** en el margen derecho sale impresa la ruta local `D:\OneDrive_UPM\...` y el nombre del segundo autor roza la línea del cajetín. Además, en `3D_S2.dwg` las tuberías figuran sin enlace topológico en `P3dPartConnection` sobre las boquillas de equipos (`conns = 0`).

---

## 3. Interconexiones pendientes de cerrar (S5 y S1)

1. **Con S5 (`L-501-C` y `L-502-C` — señalado en MIO pág. 3 y pág. 6):**
   - Fijar los caudales nominales reales acordados con S5 (**`8 L/h`** en `L-501-C` hipoclorito sódico y **`0,2 L/h`** o rango validado `0,05–1 L/h` de bombas en `L-502-C` antiincrustante) en lugar de mantener el rango genérico `5–50 L/h` en Memoria, Lista de Líneas (`Documentos/`) e Interconexiones.
   - Incorporar la justificación técnica de **compatibilidad del acero al carbono (`16HC01`) de `L-201-A`** en la zona de inyección (inyección al centro de la vena fluida mediante caña `IQ-501` en `PVDF` aguas arriba de `MX-501`, dilución `~1:15.000` en `120 m³/h` e inhibidor antiincrustante).
2. **Con S1 (`L-101-B`):**
   - Actualizar la presión real de llegada en [Interconexiones_Subsistema2.docx](../Documentos/Interconexiones_Subsistema2.docx) (`3,3–3,7 bar(g)` tras `FL-101`, en coherencia con el cálculo de S1 Rev. H) y explicitar la brida de transición de especificación en el límite de batería (`SCH40 PN10 → 16HC01 PN16`).

---

## 4. Estado frente a los 8 Requisitos de la Auditoría MIO (pág. 3)

| Req. MIO | Estado actual | Qué falta exactamente para quedar 100 % conforme |
|---|---|---|
| **1. P&ID vigente** | **Parcial** | Dejar un único P&ID (`SP-PID-201 Rev. 4`), corregir códigos de servicio (`CWR` en químicos/impulsiones/reposición), unificar prefijo `S2-`, limpiar sello de ruta lateral y vincularlo correctamente en `ProcessPower.dcf` (eliminando `?-?-?-?` y `L-601-A`). |
| **2. Memoria de cálculo** | **Incompleto** | Añadir pérdidas de carga del circuito de impulsión (`3,5 bar`), tabla de `P/T` de diseño mecánico, justificación de `T_bh` en `CT-201`, `+ z_s` y nivel `≥ +0,60 m` en `NPSHa`, justificar `E-201`, aplicar `Rev. 4` (`PVC-U`, `IQ-501`), quitar frase *«El dato está confirmado...»* y numerar capítulos. |
| **3. Listas líneas e inst.** | **Incompleto** | Unificar duplicados raíz/`Documentos`; añadir en Lista de Líneas columnas de **`P/T` operación y diseño**, **`Material/Spec`** y **`Cotas`** (retirando mención a S6); añadir en Lista de Instrumentos **`Tipo de señal`**, **`Rango`**, **`Consigna/Alarma`** y **`Cota`**. |
| **4. Listado CDPE** | **Incompleto** | Añadir **fecha y `Rev. 4`**, corregir saltos de página (ocupa 5 páginas dispersas), unificar `20 W` vs `50 W` en actuadores y **desglosar instrumentación `24 Vdc` (SAI) frente a analizador/actuadores `230 V`**. |
| **5. Ficha Estructura** | **Parcial** | Alinear cabecera (`Rev. 1` vs `Rev. 2`), añadir columna explícita de **Masa en prueba hidrostática**, adjuntar **croquis acotado planta/alzado** y subir el rebose de `TK-201` en 3D para garantizar `15 m³`. |
| **6. Interfaces** | **Parcial** | Actualizar a `Rev. 4` (`PVC-U`, `IQ-501`), reflejar `3,3–3,7 bar(g)` y transición `PN10→PN16` en `L-101-B`, cerrar caudales de S5 (`8 L/h` y `0,2 L/h`), justificar acero al carbono en `L-201-A` y corregir nota hidrostática de `TK-201`. |
| **7. Modelo 3D** | **Parcial** | Subir rebose `N-2` de `TK-201` a `≥ 3,18 m` sobre fondo (`≥ 15 m³`), limpiar grupo `L-201-E-Ramal?`, revisar orientación/ancho `E-201` y exportar **capturas 3D de apoyo** (vista general, bombas/inyecciones y plataforma `+4,00 m`). |
| **8. Entrega PDF y Rev. cruzada** | **Pendiente** | Exportar **copias PDF congeladas** de todos los Word (verificando cero páginas en blanco), retirar archivos obsoletos (`DIAMETROS_SUBSITEMA2.docx`, `P&ID_SUBSISTEMA_2_23_11.pdf`, duplicados) e incorporar evidencia de revisión técnica cruzada por otro subsistema. |

---

## 5. Checklist priorizado de ejecución para hoy

1. **Decisión rápida de criterios antes de editar:** confirmar (a) si se elimina el prefijo `S2-` en P&ID/3D para cumplir `StudentPack` §6.3, y (b) el código de servicio común con S1 para `L-101-B` (`RW`).
2. **Arreglos en CAD (`3D_S2.dwg` y `P&ID_SUBSISTEMA_2_Limpio.dwg`):**
   - Subir boquilla de rebose `N-2` (`L-201-H`) de `TK-201` en el 3D para asegurar `15,0 m³` útiles y limpiar `L-201-E-Ramal?`.
   - Corregir servicios de línea en el P&ID (`CWS`/`CWR`/`RW`/`CWB`/químicos), retirar `S2-` (si se acuerda), ocultar ruta lateral del cajetín y exportar 1 PDF limpio (`SP-PID-201_Rev4.pdf`).
   - Sacar 3 capturas 3D de apoyo limpias.
3. **Consolidación y actualización de los Word + exportación a PDF:**
   - Eliminar duplicados en raíz y archivos obsoletos (`DIAMETROS_SUBSITEMA2.docx`, `P&ID_SUBSISTEMA_2_23_11.pdf`, `P&ID_SUBSISTEMA_2_Rev4.pdf` solapado).
   - Actualizar `Memoria Subsistema2.docx` (cálculo pérdidas Darcy–Weisbach, tabla `P/T` diseño mecánico, `T_bh`, `+ z_s` y balsa `≥ +0,60 m` en `NPSHa`, justificación `E-201`, volcado completo `Rev. 4`, retirar frase *«El dato está confirmado...»*, numeración y encabezado).
   - Completar todas las columnas MIO en `Subsistema_2_Lista_de_Lineas.docx`, `Lista_instrumentos_S2.docx`, `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx` (`24 Vdc` SAI vs `230 V` actuadores/analizador), `Interconexiones_Subsistema2.docx` y `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` (prueba hidrostática + croquis).
   - Exportar todos los Word a PDF congelados comprobando **0 páginas en blanco** antes de subir a Drive/GitHub.
