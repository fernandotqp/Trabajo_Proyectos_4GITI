# Estado de Cumplimiento de los 22 Puntos MIO — Subsistema 2

* **Fuentes cruzadas:** `Revision_MIO.md` frente a los archivos actuales del repositorio en Vault (`Documentos_generados/`, `PROYECTO_SUBSISTEMA_2_V2/` y `Revision_S1.md`).
* **Resumen global:** **3 hechos** · **6 a medias** · **13 sin aplicar todavía**

> **Diagnóstico general:** Casi todo el trabajo en CAD 2D/3D está adelantado, pero ninguno de los cambios exigidos por MIO en la Memoria, Listas y CDPE se ha volcado todavía en los documentos Word.

---

## 2.1. P&ID — Req. 1

* ⚠️ **Material `PVC-U` en `L-501-C` y `L-502-C` — APLICADO EN CAD, FALTA EN WORD Y SERVICIO:**
  * **Sí hecho:** En `P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf` y en `3D_S2.dwg` ya figuran en `DN8` y `PVC-U` (con caña `IQ-501` en `PVDF` y nota en `L-502-C`).
  * **Falta:** Quitarles el código `CWR` (`8-PVC-U-CWR-...`) y reflejar `PVC-U` + `IQ-501` en la Memoria y en la Lista de Líneas.
* ❌ **Resolver mezcla de specs `SCH40` (`L-101-B`) con `16HC01` — NO APLICADO:**
  * Sigue sin indicarse en el P&ID el corte de especificación (*spec break*) en el límite de batería S1/S2 (`SCH40 PN10` $\to$ `16HC01 PN16`) y `L-201-I` sale en `DN25 16HC01` de una línea `DN20 SCH40` (observado también en `Revision_S1.md`).
* ⚠️ **Solapamiento `HV-204` / `HA-202` y etiqueta cortada `L-501-C` — RESUELTO EN EL LIMPIO, PERO SIGUEN LOS PDFs VIEJOS:**
  * **Sí hecho:** En `P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf` no hay ni un solo solape ni corte.
  * **Falta:** Borrar de `Documentos_generados/` tanto `P&ID_SUBSISTEMA_2_Rev4.pdf` (donde sigue pisándose `HV-204` / `HA-202`) como `P&ID_SUBSISTEMA_2_23_11.pdf`, vincular el limpio en `ProcessPower.dcf` y quitar la ruta impresa en el borde derecho.
* ✅ **Sustituir `Drawing Number: 1` por código normalizado — APLICADO:**
  * Ya pone `SP-PID-201` (S1 sugiere añadir «Tarragona» en la dirección del proyecto).
* ❌ **Unificar criterio del prefijo `S2-` en instrumentos — NO APLICADO:**
  * El P&ID, el 3D y la lista de la raíz llevan `S2-` (`S2-LT-201`), mientras Memoria, CDPE y la lista de `Documentos_generados/` van sin `S2-` (`LT-201`).

---

## 2.2. Memoria de cálculo (`Memoria Subsistema2.docx`) — Req. 2

* ❌ **Añadir cálculo justificativo de pérdidas de carga del circuito de impulsión ($3,5\text{ bar}$ de `P-201A/B`) — NO APLICADO.**
* ❌ **Añadir tabla de $P/T$ de diseño mecánico — NO APLICADO.**
* ❌ **Resolver contradicción interna en caudal de `L-502-C` ($5\text{–}50\text{ L/h}$ vs $0,2\text{ L/h}$) — NO APLICADO:**
  * La Memoria y la Lista de Líneas de `Documentos_generados/` mantienen $5\text{–}50\text{ L/h}$, mientras la Lista de Líneas duplicada en la raíz mantiene $0,2\text{ L/h}$ (*Pend. De confirmación*).
* ❌ **Numeración inconsistente de capítulos — NO APLICADO:**
  * Los apartados siguen sin numerar (*Dimensionamiento de líneas.*, etc.).
* ⚠️ **Página 7 en blanco — PENDIENTE DE EXPORTAR PDF LIMPIO:**
  * Aún no hay PDF generado en `Documentos_generados/`; el `.docx` tiene párrafos en blanco sueltos (`P68–P71`, `P88`) que hay que limpiar al exportar a PDF.

---

## 2.3. Lista de líneas e instrumentos — Req. 3

* ❌ **Añadir en Lista de Líneas columnas de $P/T$ op., $P/T$ diseño, material/spec y cotas — NO APLICADO:**
  * `Subsistema_2_Lista_de_Lineas.docx` sigue con las 7 columnas básicas.
* ❌ **Eliminar mención a líneas procedentes de S6 en pág. 2 de Lista de Líneas — NO APLICADO:**
  * Sigue literal *«procedentes de otros subsistemas (S1, S5 y S6)»*.
* ❌ **Añadir en Lista de Instrumentos columnas de tipo de señal, rangos, consignas/alarmas y cotas — NO APLICADO:**
  * `Lista_instrumentos_S2.docx` sigue con solo 4 columnas, y además está duplicada en la raíz.
* ⚠️ **Eliminar página 2 en blanco en Lista de Instrumentos — EN `.docx` OCUPA 1 PÁGINA:**
  * Falta generar el `.pdf` para sustituir al PDF antiguo de Drive.

---

## 2.4. Listado eléctrico CDPE (`LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx`) — Req. 4

* ❌ **Añadir fecha (y actualizar rev 3) — NO APLICADO.**
* ❌ **Desglosar instrumentación ($24\text{ Vdc}$ SAI frente a analizador/actuadores $230\text{ V}$) — NO APLICADO:**
  * Los actuadores sí tienen su fila, pero transmisores `LT`/`TT`, analizador `AT-207` y controladores siguen juntos en una única fila a $230\text{ V}$ ($< 0,5\text{ kW}$).
* ❌ **Confirmar consumo de actuadores ($20\text{ W}$) con fabricante — NO APLICADO:**
  * Sigue poniendo *«$\approx 20\text{ W}$ ... Pendiente de fabricante»* (y choca con los $50\text{ W}$ de la Memoria).

---

## 2.5. Ficha y croquis para Estructura (`Subsistema_2_Tabla_Equipos_y_Justificacion.docx`) — Req. 5

* ⚠️ **Ficha de Estructura de `CT-201`, `E-201`, `TK-201` y `P-201A/B` — APLICADO PARCIALMENTE:**
  * **Sí hecho:** El documento existe y detalla dimensiones, coordenadas 3D, apoyos y masas en vacío y operación de los 5 equipos.
  * **Falta:**
    1. Insertar croquis gráficos acotados en el propio documento (ahora pone solo *«Sí (en 3D_S2.dwg)»*).
    2. Añadir columna explícita de **Masa en prueba hidrostática** para todos los equipos.
    3. Unificar revisiones de cabecera (`Rev. 1` vs `Rev. 2`).

---

## 2.6. Datos de interfaces (`Interconexiones_Subsistema2.docx`) — Req. 6

* ⚠️ **Crear documento vigente de interfaces — CREADO, PERO DESACTUALIZADO:**
  * Existe en la carpeta, pero no tiene nº de revisión, sigue citando P&ID `Rev. 3` y mantiene $3,5\text{ bar(g)}$ en `L-101-B` (en vez de $3,3\text{–}3,7\text{ bar(g)}$ menos pérdidas).
* ❌ **Cerrar interfaz con S5 (`L-501-C` = $8\text{ L/h}$, `L-502-C` y justificación escrita de compatibilidad del acero al carbono en `L-201-A`) — SOLO HECHO EN CAD (`IQ-501`), PENDIENTE EN DOCUMENTOS:**
  * En el texto y tablas sigue poniendo $5\text{–}50\text{ L/h}$ y falta redactar la justificación química de `L-201-A`.

---

## 2.7. Modelo 3D individual (`3D_S2.dwg`) — Req. 7

* ✅ **Ubicar `TK-201`, `E-201` y `P-201A/B` en `3D_S2.dwg` — APLICADO:**
  * Están los 5 equipos, tuberías, válvulas, instrumentos y plataforma $+4,00\text{ m}$ con los 5 pasos de rejilla.
* ✅ **Paquete editable completo de Plant 3D — PRESENTE EN EL REPOSITORIO:**
  * Alojado en `PROYECTO_SUBSISTEMA_2_V2/PROYECTO_SUBSISTEMA_2_V1/`.
* ❌ **Nº de revisión en el nombre del archivo 3D y capturas de apoyo — NO APLICADO:**
  * Sigue llamándose `3D_S2.dwg` a secas y no hay ninguna captura 3D (`.jpg`/`.png`) en el proyecto.

---

## 2.8. Revisión técnica independiente — Req. 8

* ⚠️ **Revisor independiente y control de pendientes — RECIBIDA, FALTA REFLEJARLA EN VUESTROS DOCUMENTOS:**
  * **Sí tenéis ya:** `Revision_S1.md` (y el `.docx` en `Z_old/`) firmada por Fernando Falero y Lorenzo Chini (S1) el `30/11/2026`.
  * **Falta:** Cerrar sus observaciones y añadir la referencia a esa revisión independiente (autores revisores y fecha `30/11/2026` / cierre `01/12/2026`) en las tablas de control de vuestros documentos de S2.