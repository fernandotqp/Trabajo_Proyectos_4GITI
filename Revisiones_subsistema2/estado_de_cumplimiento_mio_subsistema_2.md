# Estado de Cumplimiento de los 22 Puntos MIO — Subsistema 2

* **Fecha de corte:** `02/12/2026` (**Rev. 5 sincronizada en Word, P&ID y Modelo 3D**)
* **Fuentes cruzadas:** `Revision_MIO.md` y `Revision_S1.md` frente a los archivos actuales verificados sobre disco en `Documentos_generados/` y `PROYECTO_SUBSISTEMA_2_V2/` (`ProcessPower.dcf`, `Piping.dcf`, `P&ID_SUBSISTEMA_2*.dwg`, `3D_S2.dwg`).
* **Resumen global:** **18 cumplidos** · **4 pendientes finales/externos** (exportación `.pdf` congelada de los 7 `.docx`, registro S1/compras en documentos puntuales `Req. 8`, y dependencias externas de S5/PO/S6)

> **Diagnóstico general:** Toda la documentación Word técnica (7 documentos en **Rev. 5**), el P&ID (`SP-PID-201_Rev5.pdf` / `ProcessPower.dcf`) y el Modelo 3D (`3D_S2.dwg` / `3D_S2_Rev5.dwg` / `Piping.dcf`) ya se encuentran alineados entre sí y con los criterios de la auditoría MIO y la revisión cruzada del S1. Únicamente resta congelar los entregables `.docx` a `.pdf` (verificando cero páginas en blanco) y realizar el seguimiento externo con S5, PO y S6.

---

## 2.1. P&ID — Req. 1

* ✅ **Material `PVC-U` y código de servicio en `L-501-C` y `L-502-C` — CUMPLIDO:**
  * En `SP-PID-201_Rev5.pdf`, `ProcessPower.dcf` y `3D_S2.dwg`/`Piping.dcf` ambas líneas figuran en `DN8`, `PVC-U` y código de servicio `CH` (*Chemical Dosing*: `8-PVC-U-CH-L-501-C` / `8-PVC-U-CH-L-502-C`), con caña `IQ-501` en `PVDF`, sin nota de material pendiente en `L-502-C` y documentadas en la Memoria y Lista de Líneas (`Rev. 5`).
* ✅ **Resolver mezcla de specs `SCH40` (`L-101-B`) con `16HC01` y derivación `L-201-I` — CUMPLIDO:**
  * Añadido el *spec break* `SCH40 → 16HC01` en el límite de batería de `L-101-B` y actualizadas `L-201-I`, `LV-211` y `TK-201 N-3` a **`DN20`** en el P&ID (`SP-PID-201_Rev5.pdf`), en `3D_S2.dwg` (`Piping.dcf`) y en toda la documentación `Rev. 5`.
* ✅ **Solapamientos, etiquetas y ruta lateral del PDF — CUMPLIDO:**
  * Generado el plano único oficial [`SP-PID-201_Rev5.pdf`](../Documentos_generados/SP-PID-201_Rev5.pdf) (`0` cruces/solapes, sin sufijo `-Ramal`, `13` `PipeLineGroup` limpios tras purgar huérfanos en `ProcessPower.dcf`, sin ruta local impresa en el borde derecho) y retirados del repositorio los PDFs obsoletos anteriores (`P&ID_SUBSISTEMA_2_23_11.pdf`, `P&ID_SUBSISTEMA_2_Rev4.pdf`, `P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf`).
* ✅ **Código normalizado y cajetín completo — CUMPLIDO:**
  * Consta `SP-PID-201`, `Rev. 5` y la ubicación `Tarragona` en el cajetín.
* ✅ **Criterio unificado del prefijo `S2-` en instrumentos — CUMPLIDO:**
  * Eliminado el prefijo `S2-` en toda la instrumentación y válvulas de control de `P&ID_SUBSISTEMA_2.dwg`, `P&ID_SUBSISTEMA_2_Limpio.dwg` (`ProcessPower.dcf`), `3D_S2.dwg` (`Piping.dcf`) y los 7 `.docx` (`Rev. 5`), cumpliendo el `StudentPack` (§6.3).

---

## 2.2. Memoria de cálculo (`Memoria Subsistema2.docx`) — Req. 2

* ✅ **Pérdidas de carga del circuito de impulsión (`3,5 bar` de `P-201A/B`) — CUMPLIDO (`Rev. 5`):**
  * Incorporado el desglose completo por Darcy–Weisbach con longitudes reales del 3D (`≈ 19,6 m c.a.` frente a `3,5 bar` nominales) y el término `+ z_s` en `NPSHa` (balsa `≥ +0,60 m` / normal `+0,80 m`).
* ✅ **Tabla de $P/T$ de diseño mecánico — CUMPLIDO (`Rev. 5`):**
  * Añadida tabla completa de `P/T` de operación y diseño mecánico y justificación de `T_bh` en `CT-201` y margen térmico en `E-201`.
* ✅ **Contradicción interna en caudal de `L-502-C` ($5\text{–}50\text{ L/h}$ vs $0,2\text{ L/h}$) — CUMPLIDO (`Rev. 5`):**
  * Unificado en `8 L/h` (`L-501-C`) y `0,2 L/h` (`L-502-C`, pendiente solo de confirmación formal del PO sobre las bombas S5) y retirada la copia obsoleta de la raíz.
* ✅ **Numeración de capítulos y encabezado — CUMPLIDO (`Rev. 5`):**
  * Capítulos numerados y encabezado corregido.
* ⚠️ **Exportación PDF final (`0` páginas en blanco) — FALTA EXPORTAR EL PDF CONGELADO:**
  * El archivo `.docx` ya está en `Rev. 5 (01/12/2026)`; solo falta exportar `Memoria Subsistema2.pdf` comprobando `0` páginas en blanco.

---

## 2.3. Lista de líneas e instrumentos — Req. 3

* ✅ **Completar Lista de Líneas (`Subsistema_2_Lista_de_Lineas.docx`) — CUMPLIDO (`Rev. 5`):**
  * Incorpora tabla adicional completa con `Nº de línea (P&ID)`, `Material / spec`, `P/T operación`, `P/T diseño` y `Cotas de eje (m)`, aclaración sin líneas procedentes de S6 (`L-101-B DN20`, `L-201-I DN20`), y eliminado el duplicado `Rev. 3` de la raíz.
* ✅ **Completar Lista de Instrumentos (`Lista_instrumentos_S2.docx`) — CUMPLIDO (`Rev. 5`):**
  * Incluye las 8 columnas exigidas (`Tag`, `Elemento`, `Ubicación en el P&ID`, `Se conecta con`, `Tipo de señal`, `Rango`, `Consigna / alarmas`, `Cota (m)`), sin prefijo `S2-`, y eliminado el duplicado `Rev. 3` de la raíz.
* ⚠️ **Exportación PDF final (`0` páginas en blanco) — FALTA EXPORTAR LOS PDFs CONGELADOS:**
  * Solo resta generar `Subsistema_2_Lista_de_Lineas.pdf` y `Lista_instrumentos_S2.pdf` desde sus `.docx` `Rev. 5`.

---

## 2.4. Listado eléctrico CDPE (`LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx`) — Req. 4

* ✅ **Fecha, revisión `Rev. 5` y desglose `24 Vdc` (SAI) vs `230 V` — CUMPLIDO (`Rev. 5`):**
  * Separadas explícitamente las filas de transmisores a `24 Vdc` (SAI), analizador/PLC a `230 V` y actuadores `LV-201`, `AV-207`, `LV-211` (`230 V`).
* ⚠️ **Confirmar consumo de actuadores (`≈ 20 W`) con fabricante — PENDIENTE DE COMPRA:**
  * Unificado a `≈ 20 W` entre Memoria y CDPE (*a confirmar con fabricante en compra*). Falta exportar `.pdf` congelado.

---

## 2.5. Ficha y croquis para Estructura (`Subsistema_2_Tabla_Equipos_y_Justificacion.docx`) — Req. 5

* ✅ **Columna explícita de masa en prueba hidrostática, croquis acotados y alineación `Rev. 5` — CUMPLIDO (`02/12/2026`):**
  * Añadida columna de **Masa prueba hidrost. (kg)** en Tablas 2.1 y 2.2 (cargas críticas en plataforma `+4,00 m`: `165,8 kN` oper. / `185,1 kN` prueba hidrostática en base PRFV; planta baja: `128,2 kN` oper. / `148,8 kN` prueba balsa).
  * Actualizado `TK-201` (`N-3 DN20` y rebose `N-2` a `Z = +7.250 mm` garantizando `15,18 m³` útiles) y `CT-201` (nivel operativo de balsa `+0,80 m`).
  * Incrustados **croquis técnicos acotados** (planta general Fig. 5.1, alzados por equipo con boquillas y apoyos Fig. 5.2) y dos **capturas limpias del modelo 3D** (Fig. 5.3), verificado en Word COM (`10` páginas, `0` páginas en blanco). Solo resta exportar a `.pdf` junto con el resto de Word.

---

## 2.6. Datos de interfaces (`Interconexiones_Subsistema2.docx`) — Req. 6

* ✅ **Documento actualizado a `Rev. 5` e interfaz `L-101-B` / `S5` — CUMPLIDO (`01/12/2026`):**
  * Consigna `SP-PID-201 (Rev. 5)`, `3,3–3,7 bar(g)` menos pérdidas en `L-101-B`, diseño `6,0 bar(g) / 50 °C`, transición `SCH40 PN10 → 16HC01 PN16`, `L-201-I DN20`, caudales `8 L/h` (`L-501-C`) y `0,2 L/h` (`L-502-C`), `IQ-501 (PVDF)` y justificación química del acero al carbono en `L-201-A`. Queda únicamente en seguimiento externo la aprobación definitiva del PO sobre `P-502`/`P-504` en S5 y las correcciones de tags en la documentación propia de S5.

---

## 2.7. Modelo 3D individual (`3D_S2.dwg` / `3D_S2_Rev5.dwg`) — Req. 7

* ✅ **Modelo 3D completo, paquete Plant 3D editable, versión `Rev. 5` y capturas limpias — CUMPLIDO (`02/12/2026`):**
  * Boquilla `N-2` (`L-201-H`) de `TK-201` elevada a `Z = +7.250 mm` (`15,18 m³ ≥ 15,0 m³` útiles), `N-3`/`L-201-I`/`LV-211` en `DN20`, servicios unificados (`CWS`/`CWR`/`RW`/`BD`/`CH`), sin prefijo `S2-`, `0` grupos `Ramal` (`13` `P3dLineGroup`), `Revision = "5"` en `PnPDrawings`.
  * Generada copia entregable congelada [`3D_S2_Rev5.dwg`](../Documentos_generados/3D_S2_Rev5.dwg) junto con 3 capturas limpias (`3D_S2_Rev5_Vista1_General.png`, `3D_S2_Rev5_Vista2_Bombas_Quimicos.png`, `3D_S2_Rev5_Vista3_Plataforma_E201_TK201.png`).

---

## 2.8. Revisión técnica independiente — Req. 8

* ⚠️ **Control de pendientes y validación independiente — PARCIALMENTE REFLEJADO:**
  * **Ya incorporado en:** [`Revision_S1.md`](Revision_S1.md) (Fernando Falero y Lorenzo Chini, `30/11/2026`), [`Memoria Subsistema2.docx`](../Documentos_generados/Memoria%20Subsistema2.docx) (`Rev. 5`) y [`Subsistema_2_Tabla_Equipos_y_Justificacion.docx`](../Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx) (`Rev. 5`).
  * **Pendiente menor:** Si se requiere trazabilidad uniforme en cada anexo al exportar a PDF, añadir la referencia al revisor independiente (`F. Falero y L. Chini, 30/11/2026`) en los cuadros de control restantes (`Lista de Líneas`, `Lista de Instrumentos`, `CDPE` e `Interconexiones`).
