# Auditoría Técnica y Documental Completa — Subsistema 2 (Agua de Enfriamiento)

**Fecha de auditoría:** 03/12/2026  
**Revisión auditada:** Rev. 5 (corte de repositorio `02–03/12/2026`)  
**Alcance auditado (sin consultar `Revisiones_subsistema2/` para evitar sesgo):**
- **Bases de diseño y enunciado:** [StudentPack.pdf](../Documentos_base/StudentPack.pdf) y [PIR.(AuxPltTarragona).(14-08-2026).(v1.0) (1).pdf](../Documentos_base/PIR.%28AuxPltTarragona%29.%2814-08-2026%29.%28v1.0%29%20%281%29.pdf).
- **Entregables documentales y mediciones (`Rev. 5`):** [Memoria Subsistema2.docx](../Documentos_generados/Memoria%20Subsistema2.docx), [Subsistema_2_Lista_de_Lineas.docx](../Documentos_generados/Subsistema_2_Lista_de_Lineas.docx), [Lista_instrumentos_S2.docx](../Documentos_generados/Lista_instrumentos_S2.docx), [LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx](../Documentos_generados/LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx), [Interconexiones_Subsistema2.docx](../Documentos_generados/Interconexiones_Subsistema2.docx), [Comparacion_alternativas_S2.docx](../Documentos_generados/Comparacion_alternativas_S2.docx), [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx), [Mediciones S2.xlsx](../Documentos_generados/Mediciones%20S2.xlsx) y [README.md](../README.md).
- **Planos, capturas y bases de datos CAD Plant 3D:** [SP-PID-201_Rev5.pdf](../Documentos_generados/SP-PID-201_Rev5.pdf), [3D_S2_Rev5.dwg](../Documentos_generados/3D_S2_Rev5.dwg), las 3 vistas `.png` en `Documentos_generados/`, [Project.xml](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Project.xml), [ProcessPower.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/ProcessPower.dcf), [Piping.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Piping.dcf), [3D_S2.dwg](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/PLANT%203D%20Models/3D_S2.dwg) y los dos `.dwg` de `PID DWG/`.

---

## 1. Valoración Global

El trabajo presenta un **nivel de ingeniería muy sólido y notablemente superior a la media académica** en resolución de inconsistencias del enunciado (`500 kW` vs `120 m³/h · 8 °C ≈ 1.110 kW`), balances de masa/energía en la torre (`E = 1,65 m³/h`, `B = 0,54 m³/h`, `M = 2,20 m³/h` — verificados exactos), justificación de Darcy–Weisbach y `NPSHa`, separación de inyecciones químicas con caña de `PVDF` (`IQ-501`), limpieza de grupos de línea (`13` exactos en `ProcessPower.dcf` y `Piping.dcf`, `0` huérfanos de tubería) y pre-análisis estructural crítico de las vigas `IPE-200`.

Sin embargo, la auditoría independiente ha detectado **4 hallazgos críticos/altos**, **5 discrepancias medias** y **4 observaciones normativas/formales** que conviene corregir o cerrar antes de la entrega final (`04/12/2026`).

---

## 2. Hallazgos Críticos y de Alta Prioridad

### 🔴 C1. Desfase de entregables congelados en `Documentos_generados/` respecto a los últimos cambios CAD
Tras generarse las copias "definitivas" de `Documentos_generados/` en la madrugada del `02/12/2026`, se realizaron ediciones posteriores (commits `a4012d6` a las `09:53` y `19507df` a las `11:16`) sobre los archivos editables de Plant 3D **sin regenerar todos los entregables congelados**:
1. **Modelo 3D desactualizado:** [3D_S2_Rev5.dwg](../Documentos_generados/3D_S2_Rev5.dwg) (`1.728 KB`, `02/12 00:45`, `sha256=d9926961...`) es distinto y 10 horas anterior a [3D_S2.dwg](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/PLANT%203D%20Models/3D_S2.dwg) (`996 KB`, `02/12 10:41`, `sha256=dca90ccd...`).
2. **Capturas 3D desactualizadas:** [3D_S2_Rev5_Vista1_General.png](../Documentos_generados/3D_S2_Rev5_Vista1_General.png), [3D_S2_Rev5_Vista2_Bombas_Quimicos.png](../Documentos_generados/3D_S2_Rev5_Vista2_Bombas_Quimicos.png), [3D_S2_Rev5_Vista3_Plataforma_E201_TK201.png](../Documentos_generados/3D_S2_Rev5_Vista3_Plataforma_E201_TK201.png) y las dos vistas incrustadas en `Figura 5.3` de [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx) son de las `00:44–00:45` (p. ej., muestran la boquilla `N-4` del techo de `TK-201` abierta hacia arriba, sin el cuello de cisne añadido posteriormente).
3. **PDF del P&ID anterior a la última edición de `P&ID_SUBSISTEMA_2_Limpio.dwg`:** [SP-PID-201_Rev5.pdf](../Documentos_generados/SP-PID-201_Rev5.pdf) tiene `CreationDate = 02/12/2026 07:46`, mientras que [P&ID_SUBSISTEMA_2_Limpio.dwg](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/PID%20DWG/P&ID_SUBSISTEMA_2_Limpio.dwg) se modificó a las `10:41` (commit `19507df`). Además, `P&ID_SUBSISTEMA_2_Limpio.dwg` no está sincronizado con `P&ID_SUBSISTEMA_2.dwg` (`07:52`).
4. **Ausencia de exportaciones `.pdf` de los `.docx`:** Ninguno de los 7 documentos Word tiene aún su `.pdf` congelado en `Documentos_generados/`.

---

### 🔴 C2. Intercambiador `E-201` conectado en EQUICORRIENTE (y cruzado en diagonal) en P&ID y en 3D
En [Memoria Subsistema2.docx](../Documentos_generados/Memoria%20Subsistema2.docx) se demuestra acertadamente que con `27 → 35 °C` (torre) y `38 → 30 °C` (planta) existe cruce de temperaturas (`35 °C > 30 °C`, $\text{LMTD} = 3\text{ K}$, $\text{NTU} \approx 2,7$), por lo que **`E-201` debe operar obligatoriamente en contracorriente pura** (*"en equicorriente sería imposible"*). Sin embargo:
- **En el modelo 3D ([Piping.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Piping.dcf)):**
  - **Ambas entradas entran por abajo (`Z = +4.300 mm`):** `L-201-K` (`27 °C`) entra en `S10001 / N-1` (`X = 12.500`) y `L-201-D` (`38 °C`) entra en `S10003 / N-3` (`X = 14.000`).
  - **Ambas salidas salen por arriba (`Z = +5.500 mm`):** `L-201-B` (`35 °C`) sale por `S10002 / N-2` (`X = 14.000`) y `L-201-C` (`30 °C`) sale por `S10004 / N-4` (`X = 12.500`).
  - Esto configura **flujo paralelo ascendente (equicorriente)** y además **cruzado en diagonal** entre ambos cabezales (`izq-inf → dcha-sup` y `dcha-inf → izq-sup`), contrario a la disposición estándar de placas tipo Alfa Laval M15-BFG (donde un fluido ocupa las dos bocas verticales de un lado subiendo `27 → 35 °C` y el otro ocupa las dos bocas verticales del lado opuesto **bajando en contracorriente**: entrada caliente `L-201-D` arriba a `Z = +5.500 mm` y salida fría `L-201-C` abajo a `Z = +4.300 mm`).
- **En el P&ID ([SP-PID-201_Rev5.pdf](../Documentos_generados/SP-PID-201_Rev5.pdf) y [ProcessPower.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/ProcessPower.dcf)):**
  - Gráficamente también aparece en **equicorriente** (`L-201-K` abajo-izq → `L-201-B` arriba-izq; `L-201-D` abajo-dcha → `L-201-C` arriba-dcha).
  - Además, las boquillas están invertidas respecto al 3D: en `ProcessPower.dcf` `L-201-C` conecta a `N-3` y `L-201-D` a `N-4`, mientras que en `Piping.dcf` `L-201-C` conecta a `S10004` (`N-4`) y `L-201-D` a `S10003` (`N-3`).

---

### 🔴 C3. Geometría 3D, interferencias físicas y cumplimiento PRL/implantación en la plataforma `+4,00 m`
1. **Escalera `StructureStair` (`PnPID 1436`) fuera de huella, enterrada y fuera de límite reglamentario PRL:**
   - **Invasión de huella Norte (+4,80 m):** En `Piping.dcf`, la escalera arranca en `Y = 5.000 mm` (`Z = +4.030 mm`), tiene `COG Y = 7.400 mm` y desembarca en planta baja en **`Y ≈ 9.800 mm`**, sobresaliendo **`4,80 m` fuera del rectángulo límite del S2 (`Y = 0–5.000 mm`)** con riesgo de interferencia en la integración de parcela ([PIR](../Documentos_base/PIR.%28AuxPltTarragona%29.%2814-08-2026%29.%28v1.0%29%20%281%29.pdf), *Constraint #2*). Además, su `BOS = -261,1 mm` penetra `26 cm` bajo cota `+0,00 m`, y en el croquis `Figura 5.1` de [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx) está dibujada erróneamente paralela al borde Norte ocupando apenas `~0,6 m`.
   - **Incumplimiento de altura máxima sin descansillo (`Ley 31/1995` / `RD 486/1997`):** El PIR exige cumplimiento de la `Ley 31/1995`. Según el **RD 486/1997 (Anexo I.A, §7.4)**, en escaleras fijas industriales la altura máxima entre descansos es de **`3,70 m`** (en el modelo se salvan **`4,03 m`** de un único tramo continuo sin meseta intermedia).
2. **Interferencias físicas (clashes) y piezas flotantes en el modelo 3D:**
   - Las **4 bajantes `DN150` de `E-201`** (`X = 12.500, Y = 300/900` y `X = 14.000, Y = 600/1.000`) y la **boquilla inferior `N-1 DN50` de `TK-201`** (`Z = 4.030 → 3.830 mm`) **atraviesan los paños macizos de rejilla `StructureGrating` (`Z = 4.000–4.030 mm`)** sin huecos recortados ni rodapiés.
   - El transmisor **`LT-211`** (`X = 15.450, Y = 2.500, Z = 4.330`) aparece **flotando en el aire a `225 mm` de la envolvente de `TK-201`** (`X_pared = 15.675 mm`) al carecer la boquilla `N-5` de cilindro físico en el bloque del tanque.
   - La línea de purga **`L-201-F`** (`Part 3613`) termina cortada en el aire a **`Z = +1.182 mm`** (`1,18 m` sobre la solera), contradiciendo la Lista de Líneas (`+2,50 → +0,00 m, embudo de efluentes`).
3. **Estructura `IPE-200` sin reforzar en el `.dwg`:** Aunque [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx) documenta muy bien que las `IPE-200` superan en `> 2,4×` su resistencia plástica bajo `TK-201` y que el PRFV prohíbe apoyo directo sobre rejilla, el modelo `3D_S2.dwg` mantiene `TK-201` apoyado directamente sobre `StructureGrating` sin viguetas secundarias ni chapa de reparto.

---

### 🔴 C4. Presupuesto CAPEX sin valorar (`0 €`), sin equipos principales y discrepancias `Mediciones S2.xlsx` ↔ `Piping.dcf`
1. **CAPEX incompleto frente a requisitos del PIR:** El [PIR](../Documentos_base/PIR.%28AuxPltTarragona%29.%2814-08-2026%29.%28v1.0%29%20%281%29.pdf) exige para el `04/12/2026` una estimación CAPEX Clase 4 (`+30 % / -20 %`). En [Mediciones S2.xlsx](../Documentos_generados/Mediciones%20S2.xlsx), la hoja `Resumen presupuesto` tiene **todos los precios unitarios en blanco (`Total materiales S2 = 0 €`)** y **no incluye como partidas los 5 equipos principales (`CT-201`, `P-201A`, `P-201B`, `E-201`, `TK-201`)**, ni soportación de tuberías, ni aparamenta eléctrica/VFD/PLC/cableado.
2. **Diferencia entre `Piping.dcf` y `Mediciones S2.xlsx`:** La hoja `Notas` afirma que todas las mediciones proceden íntegramente de `Piping.dcf`, pero en `Piping.dcf` existen **36 bridas**, **22 codos 90°** y **2 tes**, frente a las **46 bridas**, **24 codos 90°** y **5 tes** de Excel:
   - **9 contrabridas ausentes en 3D:** Las boquillas bridadas `CT-201` (`N-1`, `N-2`), `E-201` (`N-1..N-4`) y `TK-201` (`N-1`, `N-2`, `N-3`) están conectadas directamente a `Pipe` sin objeto `Flange` en `Piping.dcf`.
   - **Venteo `N-4` de `TK-201` ausente en `Piping.dcf`:** `Nozzle 2080` (`N-4 DN50`, `Z = +7.796,4 mm`) figura con puerto `S2` abierto en `Piping.dcf` sin la brida ni los 2 codos 90° del cuello de cisne contabilizados en Excel (probablemente dibujados como geometría CAD no-Plant 3D en `3D_S2.dwg`).
   - **3 derivaciones modeladas sin `Tee`:** Las tomas `150×50` (`L-201-G`), `150×25` (`L-201-F`) y `20×20` (`L-201-I`) son picajes/`SingleBranchFitting` en `Piping.dcf`, pero se presupuestan como tes soldadas DIN 2615 en Excel. *(Presupuestar las 46 bridas y las tes es mejor criterio constructivo, pero debe matizarse la Nota 1 del Excel o completarse las contrabridas en 3D).*

---

## 3. Hallazgos de Severidad Media (Coherencia P&ID ↔ 3D ↔ Word y Cálculos)

### 🟠 M1. Posición de manómetros `PI-201-A/B` invertida entre P&ID y 3D (y sin válvula de raíz)
- En [SP-PID-201_Rev5.pdf](../Documentos_generados/SP-PID-201_Rev5.pdf), `PI-201-A` y `PI-201-B` están **aguas arriba** de las antirretorno `HA-201` y `HA-202`.
- En [Piping.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Piping.dcf), `HA-201/202` están en `Z = +1.197 mm` y `PI-201-A/B` en **`Z = +1.500 mm` (aguas abajo de la antirretorno)**. Con las válvulas de aislamiento `HV-202/204` normalmente abiertas para reserva automática `1+1`, ambos manómetros leerán permanentemente los `3,5 bar(g)` del colector común incluso con la bomba parada. Además, faltan válvulas manuales de bloqueo/purga de manómetro (`DN15`).

### 🟠 M2. Símbolos neumáticos de diafragma y metadatos erróneos/incompletos en `ProcessPower.dcf`
- **Actuadores en P&ID:** Las válvulas `LV-201`, `LV-211` y `AV-207` tienen símbolo gráfico de **seta neumática** y clase `Diaphragm Actuator` en [ProcessPower.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/ProcessPower.dcf), contradiciendo la Nota General 1 y todos los documentos Word (actuador motorizado eléctrico `230 V` sin aire de instrumentos).
- **`Spec Part` residual `DN25` en `L-201-I`:** En `ProcessPower.dcf` (`PnPID 1526`), `L-201-I` tiene `Size = '20'` pero conserva `Spec Part = 'Pipe DIN 2448-1.0037-33.7x2.6'` (**DN25**).
- **Boquillas discrepantes P&ID vs 3D en `CT-201`:** En `ProcessPower.dcf`, `L-101-B` entra por **`N-2`** (en 3D y croquis es **`N-3`**) y `L-201-B` no tiene boquilla asignada en `CT-201` (`To = ''`, cuando en 3D es **`N-2`**). Asimismo, `HA-201/202`, `LV-201`, `LV-211` y `AV-207` no tienen rellenos `Size`/`Spec` en la base P&ID.

### 🟠 M3. Contradicción entre cota de bombas (`+0,00 m`), dado de hormigón (`+0,15–0,20 m`) y `NPSHa` en carga (`z_s > 0`)
- En `Piping.dcf`, las bombas `P-201A/B` apoyan en `Z = 0` con eje de aspiración `N-1` en `Z = +0,50 m`, lo que en [Memoria Subsistema2.docx](../Documentos_generados/Memoria%20Subsistema2.docx) da $z_s = 0,60 - 0,50 = +0,10\text{ m} > 0$ en el nivel mínimo `LAL = +0,60 m`.
- Sin embargo, [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx) (§3.4 y `Figura 5.2D`) prescribe añadir bajo cada bancada un **dado de hormigón de `+0,15 a +0,20 m`**. Si ese dado elevase la bomba respecto al modelo actual, `N-1` subiría a `+0,65 / +0,70 m` y en `LAL = +0,60 m` resultaría **$z_s = -0,05\text{ a }-0,10\text{ m}$ (pérdida de aspiración en carga)**.
- *Solución sencilla:* Explicitar en `Tabla_Equipos` que la cota de eje `N-1 = +0,50 m` **ya incluye** la altura del dado de hormigón (`~0,18 m` dado + `~0,10 m` bancada + `0,225 m` eje de una NK 80-200 / Etanorm 100-080-200 = `0,505 m`).

### 🟠 M4. Pequeñas erratas numéricas y de cotas entre documentos Word
1. **Resta en perfil de presiones ([Memoria Subsistema2.docx](../Documentos_generados/Memoria%20Subsistema2.docx)):** Se afirma: *"Del salto entre L-201-K y L-201-B (≈ 2,5 bar), solo ≈ 0,7 bar corresponden a E-201 limpio; el resto, ≈ 1,6 bar, es margen de diseño"*. Aritméticamente $2,5 - 0,7 = 1,8\text{ bar}$ (el `1,6 bar` venía de restar $3,5 - 1,9\text{ bar}$ de la tabla Darcy–Weisbach, donde `L-201-A + aspiración + MX-501` suman `4,82 m ≈ 0,47 bar` y no `0,2 bar`).
2. **Velocidad en `L-201-F` (`0,26 m/s` vs `0,24 m/s`):** Con `0,54 m³/h` en `DN25` `16HC01` (`DIN 2448: 33,7 × 2,6 mm`, $\text{DI} = 28,5\text{ mm}$), la velocidad exacta es **`0,235 m/s ≈ 0,24 m/s`**. El valor `0,26 m/s` documentado proviene de haber usado el $\text{DI}$ de `Sch 40` (`26,64 mm → 0,269 m/s`), aunque `L-201-F` no es `Sch 40`.
3. **Cotas y descripciones de trazado en listas:**
   - En [Subsistema_2_Lista_de_Lineas.docx](../Documentos_generados/Subsistema_2_Lista_de_Lineas.docx), `L-201-I` indica llegada a `+7,6 m (techo de TK-201)`, mientras que en 3D sube hasta **`+8,30 m`** y acomete a `N-3` en **`+7,80 m`** (`7.796 mm`).
   - En [Lista_instrumentos_S2.docx](../Documentos_generados/Lista_instrumentos_S2.docx), la ubicación de `LV-211` dice *"tramo vertical que **baja** a TK-201"* (copiado de la apariencia esquemática del P&ID, cuando físicamente es la tubería exterior que **sube** desde `+0,60 m` hasta `+8,30 m`).
   - En `Figura 5.1` (planta) de [Subsistema_2_Tabla_Equipos_y_Justificacion.docx](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx), la zona naranja de extracción de placas de `E-201` (`≥ 1.500 mm`) está situada al Norte (`+Y`, lateral al eje largo `1.850 mm`), contradiciendo `Figura 5.2B` (alzado), donde las placas desplazan longitudinalmente a lo largo de la barra guía de `1.850 mm`.

### 🟠 M5. Operabilidad y mantenibilidad en P&ID (`E-201` y fallo de válvulas eléctricas)
- **Ausencia de aislamiento y drenaje/venteo en `E-201`:** La Memoria basa el alto coeficiente $U = 4.000\text{ W/(m}^2\cdot\text{K)}$ en que `E-201` es desmontable para limpieza periódica de placas, pero en `SP-PID-201_Rev5.pdf` no existen válvulas manuales de bloqueo ni purgas/venteos en las 4 conexiones `DN150` de `E-201` (ni en límites de batería `L-201-C/D`), lo que obligaría a vaciar ambos circuitos completos para abrir el paquete de placas.
- **Posición de fallo (`Fail Last`) sin respaldo SAI explícito en actuadores `230 V`:** En [LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx](../Documentos_generados/LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx), el PLC y transmisores tienen SAI, pero la fila de actuadores `LV-201 / AV-207 / LV-211` (`60 W` totales) no indica alimentación desde SAI; si falla el circuito de `230 V` con `AV-207` o `LV-201` abiertas (*"En fallo: última posición"*), la balsa quedaría purgando o reponiendo sin control.

---

## 4. Aspectos Normativos (`PIR`), Interconexiones y Formato Editorial

### 🟡 N1. Omisión de códigos legales obligatorios exigidos en el `PIR` y normativa de Legionella
- El [PIR](../Documentos_base/PIR.%28AuxPltTarragona%29.%2814-08-2026%29.%28v1.0%29%20%281%29.pdf) (*Success Criteria #3*, pág. 6) exige: *"The final design explicitly references compliance with current Spanish mandatory codes (RD 2060/2008 for Pressure Equipment, RD 656/2017 for Chemical Storage)"*, además de `Llei 20/2009` / `RD 1/2016` (AAI Cataluña) y `RD 840/2015` (SEVESO III). Ninguno de estos textos legales se cita en la Memoria ni en las listas del S2 *(nota: conviene citar `RD 2060/2008` por trazabilidad con el PIR precisando su actualización vigente por el **RD 809/2021** y Directiva `2014/68/UE`, Art. 4.3 para fluidos Grupo 2 a `6 bar(g)`).*
- Tratándose de una torre evaporativa (`CT-201`), falta citar el **RD 487/2022** y la norma **UNE 100030** (prevención y control de la **legionelosis** en torres de refrigeración), así como el documento europeo **BREF ICS** (*Industrial Cooling Systems*) en el capítulo de BAT.

### 🟡 N2. Caudal de antiincrustante (`0,2 L/h`) fuera del rango obligatorio del `PIR` (`5–50 L/h`) y compatibilidad abierta
- Tanto el `StudentPack` (§5.5) como el `PIR` (*Mandatory Service Quality and Operating Ranges*, págs. 5 y 8) fijan como criterio de aceptación un rango de dosificación química de **`5 a 50 L/h`**. El caudal de `0,2 L/h` en `L-502-C` queda fuera de dicho rango y sigue marcado como *"pendiente de aprobación del PO"*, al igual que *"PVC-U, pendiente de confirmar compatibilidad con el producto"*.
- *Recomendación técnica para coordinar con S5:* Si el PO no autoriza cambiar `P-502`, basta trabajar con solución diluida al `2–4 %` en `TK-502` para inyectar `5–10 L/h` dentro del rango nominal `5–50 L/h` del PIR; asimismo, el `PVC-U` es plenamente compatible a `5–35 °C` con antiincrustantes acuosos estándar (fosfonatos/poliacrilatos), por lo que puede cerrarse la nota pendiente.

### 🟡 N3. Rutas locales heredadas y archivos auxiliares en el proyecto Plant 3D
- [Project.xml](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Project.xml), [ProcessPower.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/ProcessPower.dcf) y [Piping.dcf](../PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/Piping.dcf) conservan en sus campos `Path`/`UNC` rutas antiguas de escritorios virtuales y OneDrive (`C:\Users\UPM\...`, `Z:\Compartido conmigo\...`, `D:\OneDrive_UPM\...`), y persiste en disco el archivo de bloqueo `projSymbolStyle.dwl2`.

### 🟡 N4. Detalles formales y editoriales en documentos Word, P&ID y `README.md`
- **[README.md](../README.md):** No incluye [Mediciones S2.xlsx](../Documentos_generados/Mediciones%20S2.xlsx) en el árbol ni en la relación de entregables.
- **Trazabilidad de revisión cruzada S1 y tablas de revisión:** `Lista_instrumentos_S2.docx`, `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx`, `Interconexiones_Subsistema2.docx` y `Comparacion_alternativas_S2.docx` carecen de cajetín/tabla de historial de revisiones y no citan la revisión cruzada del S1 (`30/11/2026`). En `Tabla_Equipos`, el historial salta de `Rev. 2` a `Rev. 5` sin mencionar que se omitieron `Rev. 3–4` para unificar numeración.
- **Estilo en [Memoria Subsistema2.docx](../Documentos_generados/Memoria%20Subsistema2.docx) y etiquetas en P&ID:** En la Memoria carece de pie de página paginado e índice, mezcla epígrafes acabados en punto y en dos puntos, y omite algunos espacios número-unidad (`1110kW`, `1m/s`, `0,5kW`). En [SP-PID-201_Rev5.pdf](../Documentos_generados/SP-PID-201_Rev5.pdf), los textos inferiores `"Entrada agua fría planta"` (`L-201-C`) y `"Salida agua caliente planta"` (`L-201-D`) están redactados desde la óptica de la Planta Principal; es más claro rotular `"A PLANTA PRINCIPAL (AGUA FRÍA, 30 °C)"` y `"DESDE PLANTA PRINCIPAL (RETORNO, 38 °C)"`.

---

## 5. Resumen Priorizado de Actuación Recomendada

| Prioridad | Acción recomendada antes del cierre | Archivos afectados |
| :--- | :--- | :--- |
| **1 (Crítica)** | Invertir las conexiones del lado planta (o torre) en `E-201` para que quede en **contracorriente real** y alinear tags de boquillas `N-1..N-4` (y `CT-201 N-2/N-3`) entre P&ID y 3D. | `3D_S2.dwg`, `Piping.dcf`, `P&ID_SUBSISTEMA_2*.dwg`, `ProcessPower.dcf` |
| **2 (Crítica)** | Re-exportar desde los modelos finales actualizados `3D_S2_Rev5.dwg`, las 3 capturas `.png`, `SP-PID-201_Rev5.pdf` y los 7 `.pdf` de Word (actualizando `Figura 5.3` en `Tabla_Equipos`). | `Documentos_generados/*` |
| **3 (Alta)** | Completar en `Mediciones S2.xlsx` los precios unitarios y las partidas de los 5 equipos principales (CAPEX Clase 4 del PIR), aclarando en `Notas` las 9 contrabridas y 3 tes añadidas sobre `Piping.dcf`. | `Mediciones S2.xlsx`, `README.md` |
| **4 (Alta)** | Revisar huella/orientación de la escalera (`Y = 9,80 m` fuera de límite y tramo `> 3,70 m` s/ RD 486/1997), bajar `L-201-F` a cota de embudo, corregir `LT-211` flotante y coordinar con Estructuras el refuerzo bajo `TK-201`. | `3D_S2.dwg`, `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` (`Fig. 5.1`) |
| **5 (Media)** | Unificar posición de `PI-201-A/B` (aguas arriba de `HA-201/202`), cambiar símbolo de actuadores a eléctrico (`M`) y limpiar `Spec Part` DN25 de `L-201-I` en P&ID; corregir erratas (`1,8 bar`, `0,24 m/s`, cota `+8,30 m`, dado bomba incluido en `+0,50 m`) y añadir referencias legales (`RD 2060/2008`–`RD 809/2021`, `RD 656/2017`, `RD 487/2022`, `BREF ICS`). | `Memoria Subsistema2.docx`, listas `.docx`, `P&ID_SUBSISTEMA_2*.dwg` |
