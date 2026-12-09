# Trabajo_Proyectos_4GITI — Subsistema 2 (Agua de Enfriamiento)

Proyecto de la asignatura **Proyectos (4.º GITI — UPM)**: diseño de ingeniería básica y de detalle del **Subsistema 2: Circuito de Agua de Enfriamiento** integrado en la *Planta de Servicios Auxiliares Industriales (Tarragona)*.

* **Autores (S2):** Fernando Ramírez Alonso · Fernando Torres-Quevedo Paz
* **Caso de diseño adoptado:** Recirculación `120 m³/h` · salto térmico $\Delta T = 8\ ^\circ\text{C}$ ($35 \to 27\ ^\circ\text{C}$ en torre; $30 \to 38\ ^\circ\text{C}$ en condiciones de diseño en planta y recuperación de $27 \to 35\ ^\circ\text{C}$ con $T_{\text{bh}} \le 21\ ^\circ\text{C}$ mediante `TIC-202 SP = 24 °C`) · potencia térmica `≈ 1.110 kW` (`CT-201` + `P-201A/B` `1+1` + `E-201` + `TK-201` a `+4,00 m`)
* **Repositorio remoto:** `https://github.com/fernandotqp/Trabajo_Proyectos_4GITI.git` (rama `main`)
* **Ruta local de trabajo recomendada:** `D:\Vault\02_Universidad\01_GITI\4_GITI\Proyectos\Trabajo_Proyectos\Trabajo_Proyectos_4GITI` *(trabajar siempre fuera de OneDrive para evitar borrados o conflictos en archivos de Plant 3D)*

---

## 1. Estado actual del proyecto (corte `09/12/2026`)

> [!IMPORTANT]
> **Sincronización Word ↔ CAD en Rev. 6 completada (`08–09/12/2026`):** Los **9 documentos Word** y [`Mediciones_S2.xlsx`](Documentos_generados/Mediciones_S2.xlsx) (entregable congelado Rev. 6) de [`Documentos_generados/`](Documentos_generados/), el **P&ID** (`SP-PID-201_Rev6.pdf`, `P&ID_SUBSISTEMA_2*.dwg`, `ProcessPower.dcf`) y el **Modelo 3D** (`3D_S2.dwg`, `Piping.dcf`, `3D_S2_Rev6.dwg` y las **4 vistas `.png`**) están alineados en **Rev. 6**. Queda únicamente la exportación opcional a `.pdf` de los `.docx` y el seguimiento externo con Estructuras/S5/S6.

### A. Documentación Word y Mediciones en Rev. 6 (`08–09/12/2026`)
Ubicada en [`Documentos_generados/`](Documentos_generados/):
* `Memoria Subsistema2.docx` — **Rev. 6** (`08–09/12/2026`): incorpora la respuesta al PO (opción (b) con `E-201` aprobada el `28/11`), control `TIC-202` (`SP = 24 °C`, recuperación de `27 °C` en envío a planta cuando `Tbh ≤ 21 °C`), `PSV-201 (DN25×40, 6,0 bar(g))` y línea de descarga `L-201-J (DN40)`, `U = 4.000 W/m²K` en servicio sucio y referencia exacta a la tabla IDAE de bulbo húmedo, apartado de cumplimiento legal del PIR (`RD 2060/2008`/`RD 809/2021`, `RD 656/2017`, `Ley 31/1995`/`RD 486/1997`/`ISO 14122-3`, `Llei 20/2009`/`RD 1/2016`/`BREF ICS`, `RD 840/2015`, `RD 487/2022`/`UNE 100030`), detalle 3D Rev. 6 (`E-201` en contracorriente, `14` diagonales `HEB-120`, escalera en 2 tramos a `35,0°`, desviación `< 2 %` frente a `Mediciones_S2.xlsx` dentro de Clase 4) y notas cerradas de `L-502-C` (`PVC-U`) y dilución `2–4 %`.
* `Subsistema_2_Lista_de_Lineas.docx` — **Rev. 6** (`08–09/12/2026`): referencia a `SP-PID-201 (Rev. 6)`, incorpora `L-201-J (DN40, descarga de PSV-201 → balsa CT-201)`, operación `27/35 °C` (`Tbh ≤ 21 °C`) y diseño `30/38 °C` en `L-201-C/D`, velocidad real `0,24 m/s` en `L-201-F`, cotas reales de `L-201-I` (`+0,60 → +8,30 / N-3 +7,80`) y `L-201-J` (`+3,22 → +0,40`), y nota cerrada de `L-502-C` en `PVC-U`.
* `Lista_instrumentos_S2.docx` — **Rev. 6** (`08–09/12/2026`): incorpora `PSV-201` (cota `+3,22 m`, tarado `6,0 bar(g)`), `TIC-202 (SP = 24 °C)`, `TI-201-B` (`35 °C` con `Tbh ≤ 21 °C`) y ubicación de `LV-211` en tramo vertical ascendente.
* `Interconexiones_Subsistema2.docx` — **Rev. 6** (`08–09/12/2026`): incluye todos los datos necesarios para las bombas de planta (`120 m³/h`, pérdida de carga del lado planta de `E-201` y tuberías, `P/T` de diseño, cota máxima del circuito planta por debajo del nivel de `TK-201`, tratamiento químico del circuito cerrado), datum de presión estática de `TK-201` (`≈ 0,40–0,71 bar(g)` a `±0,00 m`, `≈ 0,57 bar(g)` nominal a `+5,83 m`; `≈ 0,13–0,44 bar(g)` en eje de `L-201-D` a `+2,70 m`) y notas cerradas de S5 (`L-502-C` en `PVC-U`, dilución `2–4 %`).
* `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx` — **Rev. 6** (`08/12/2026`): desglose `24 Vdc` (SAI) frente a `230 V` (analizador/PLC/actuadores `≈ 20 W`) y Nota 5 actualizada confirmando la ausencia de impacto eléctrico por la `PSV-201` (válvula mecánica) y el cambio de consigna `TIC-202 SP = 24 °C`.
* `Comparacion_alternativas_S2.docx` — **Rev. 6** (`08/12/2026`): alternativa recomendada C (`120 m³/h · 8 °C`, `≈ 1.110 kW`), recuperación de `27 °C` en envío a planta con `Tbh ≤ 21 °C` y huella real 3D (`20 × 5 m = 100 m²`).
* `Comparacion_con_sin_E201_S2.docx` — **Rev. 6** (`08/12/2026`): comparativa aprobada por el PO (opción (b) con `E-201`), recuperación `27 → 35 °C` si `Tbh ≤ 21 °C`, inclusión de `PSV-201` y `L-201-J` dentro del alcance del circuito cerrado y plataforma arriostrada `≈ 6,3 t`.
* `Mapa_funcionamiento_CT201_bulbo_humedo.docx` — **Rev. 6** (`08/12/2026`): mapa de operación de `CT-201` y `E-201` según $T_{\text{bh}}$, referencia de tabla IDAE, control `TIC-202 SP = 24 °C` y desglose del margen de ensuciamiento en `E-201`.
* `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` — **Rev. 6** (`08–09/12/2026`): masas en vacío, operación y prueba hidrostática en Tablas 2.1 y 2.2, Tabla 4.1 actualizada con la estructura arriostrada Rev. 6 (`10` `HEB-160`, `9` `IPE-200`, `14` diagonales `HEB-120`, `6` paneles de rejilla, escalera en 2 tramos a `35,0°`, `~6.300 kg` acero `S235JR`), bancada de `P-201A/B` incluida en `Z_N1 = +0,50 m`, `U` en servicio sucio / `TIC-202 SP = 24 °C` y Fig. 5.3 actualizada con las vistas 3D Rev. 6.
* `Mediciones_S2.xlsx` — **Rev. 6** *(entregable congelado)*: hoja oficial de mediciones y presupuesto del Subsistema 2 (equipos, tuberías, válvulas, instrumentación y estructura).

### B. CAD AutoCAD Plant 3D — P&ID y Modelo 3D en Rev. 6 (`08/12/2026`)
* **P&ID (`P&ID_SUBSISTEMA_2.dwg` / `P&ID_SUBSISTEMA_2_Limpio.dwg` / `ProcessPower.dcf` → `SP-PID-201_Rev6.pdf`):** en **Rev. 6** (`08/12/2026`, A1 apaisado), con `E-201` en contracorriente, rótulo `"30 → 38 °C en condiciones de diseño"` (`120 m³/h`) en el límite de batería, `TIC-202 (SP = 24 °C)`, `PSV-201 (DN25×40, 6,0 bar(g))` y línea `L-201-J (DN40)` de descarga a balsa `CT-201`, tabla de revisiones actualizada a `Rev. 6` y PDF limpio sin rutas locales ni solapes.
* **Modelo 3D (`3D_S2.dwg` / `Piping.dcf` → `Documentos_generados/3D_S2_Rev6.dwg` + 4 capturas `.png`):** en **Rev. 6** (`08/12/2026`): `14` `P3dLineGroup` (incluyendo `L-201-J` `DN40`), `12` `Valve` (incluyendo `PSV-201` `DN25×40`), `8` `Instrument`, `5` `Equipment`; `E-201` en contracorriente manteniendo invariantes los puntos de interconexión en límite de batería, `6` paneles `StructureGrating` con pasos de tubería realineados, refuerzo estructural (`33` `StructureMember` en acero `S235JR`: `10` `HEB-160`, `9` `IPE-200`, `14` diagonales `HEB-120`, `~6,3 t`), escalera conforme a ISO 14122-3 en 2 tramos (`2,015 m` c/u, `35,0°`) con descansillo intermedio arriostrado a `+2,015 m` y `11` tramos de barandilla (`43,45 m`), copia entregable congelada `3D_S2_Rev6.dwg` y 4 vistas limpias `.png` (`Vista1_General`, `Vista2_Bombas_Quimicos`, `Vista3_Plataforma_E201_TK201`, `Vista4_Escalera_Estructura`).

### C. Pendientes restantes / seguimiento externo
1. **Exportación opcional de los 9 `.docx` a `.pdf`:**
   - Generar copias `.pdf` congeladas de los 9 documentos `.docx` de `Documentos_generados/` verificando **0 páginas en blanco** cuando se requiera entrega en PDF.
2. **Seguimiento externo:**
   - Confirmación en fase de compra del consumo `20 W` de los actuadores eléctricos.
   - Coordinación externa con **Estructuras** (cargas y arriostramiento Rev. 6 de la plataforma `+4,00 m`), **S5/PO** (rango de bombas `P-502/P-504` y tags de S5) y **S6** (ubicación de hidrantes en el modelo integrado).

---

## 2. Organización de carpetas

```text
Trabajo_Proyectos_4GITI/
├── README.md                                  # Este documento (estado, estructura y guía estudiantes/IA)
├── .gitignore                                 # Excluye locks (*.dwl, *.dwl2, *.plck), backups y copias OneDrive
│
├── Documentos_base/                           # Normativa y enunciado oficial de la asignatura
│   ├── StudentPack.pdf
│   └── PIR.(AuxPltTarragona).(14-08-2026).(v1.0) (1).pdf
│
├── Documentos_generados/                      # Entregables oficiales del Subsistema 2 (Rev. 6)
│   ├── Memoria Subsistema2.docx               # Rev. 6 (08–09/12/2026)
│   ├── Subsistema_2_Lista_de_Lineas.docx      # Rev. 6 (08–09/12/2026)
│   ├── Lista_instrumentos_S2.docx             # Rev. 6 (08–09/12/2026)
│   ├── LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx # Rev. 6 (08/12/2026)
│   ├── Interconexiones_Subsistema2.docx       # Rev. 6 (08–09/12/2026)
│   ├── Comparacion_alternativas_S2.docx       # Rev. 6 (08/12/2026)
│   ├── Comparacion_con_sin_E201_S2.docx       # Rev. 6 (08/12/2026)
│   ├── Mapa_funcionamiento_CT201_bulbo_humedo.docx # Rev. 6 (08/12/2026)
│   ├── Subsistema_2_Tabla_Equipos_y_Justificacion.docx # Rev. 6 (08–09/12/2026, prueba hidrostática + croquis + vistas 3D)
│   ├── Mediciones_S2.xlsx                     # Rev. 6 (entregable congelado de mediciones/presupuesto)
│   ├── SP-PID-201_Rev6.pdf                    # Plano P&ID limpio oficial (Rev. 6)
│   ├── 3D_S2_Rev6.dwg                         # Copia entregable congelada del modelo 3D (Rev. 6)
│   ├── 3D_S2_Rev6_Vista1_General.png          # Vista 3D limpia: conjunto general
│   ├── 3D_S2_Rev6_Vista2_Bombas_Quimicos.png  # Vista 3D limpia: tren bombas + inyecciones DN8
│   ├── 3D_S2_Rev6_Vista3_Plataforma_E201_TK201.png # Vista 3D limpia: plataforma +4,00 m y E-201/TK-201
│   └── 3D_S2_Rev6_Vista4_Escalera_Estructura.png # Vista 3D limpia: escalera 2 tramos y diagonales HEB-120
│
├── PROYECTO_SUBSISTEMA_2_V2/
│   └── PROYECTO_SUBSISTEMA_2_V1/              # Paquete completo editable de AutoCAD Plant 3D
│       ├── Project.xml                        # Archivo raíz para abrir el proyecto en Plant 3D
│       ├── ProcessPower.dcf                   # Base SQLite de P&ID (Rev. 6)
│       ├── Piping.dcf                         # Base SQLite de tuberías/equipos 3D (Rev. 6)
│       ├── PID DWG/
│       │   ├── P&ID_SUBSISTEMA_2_Limpio.dwg   # Plano P&ID limpio sin cruces (Rev. 6)
│       │   └── P&ID_SUBSISTEMA_2.dwg          # Plano P&ID enlazado a ProcessPower.dcf (Rev. 6)
│       ├── PLANT 3D Models/
│       │   └── 3D_S2.dwg                      # Modelo 3D principal editable del Subsistema 2 (Rev. 6)
│       ├── Spec Sheets/                       # Especificaciones (.pspc/.pspx, incl. 16HC01 ampliada)
│       ├── Isometric/ | Orthos/ | ReportTemplates/
│       └── *.xml / projSymbolStyle.dwg        # Mapeos y estilos del proyecto Plant 3D
│
├── Revisiones_subsistema2/                    # Control de calidad, auditorías y revisiones cruzadas
│   ├── (Revision_MIO_completa)_Auditoría de Faltantes, Erratas y Cumplimiento MIO (S1–S6) (1).pdf
│   ├── Auditoria_Completa_Rev5_2026-12-03.md  # Auditoría histórica realizada sobre Rev. 5
│   ├── Problemas_PID_SP-PID-201_Rev5.md       # Registro histórico de incidencias de P&ID en Rev. 5
│   ├── Revision_MIO.md                        # Lista de puntos de control MIO para S2
│   ├── estado_de_cumplimiento_mio_subsistema_2.md # Foto histórica de cumplimiento MIO al cierre de Rev. 5 (02/12/2026)
│   ├── Revision_S1.md                         # Revisión cruzada oficial por S1 (30/11/2026)
│   ├── Revision_Propia.md                     # Autoauditoría histórica previa a la actualización Rev. 5
│   ├── plan_de_correcciones_cad_subsistema_2.md # Plan maestro ejecutado para alinear P&ID y 3D en Rev. 5
│   └── Z_old/                                 # Borradores previos de revisión cruzada
│
└── Instrucciones_IA_3D/                       # Guías técnicas y reglas para asistentes IA / Plant 3D
    ├── plant3d-mcp-rules.md                   # REGLAS OBLIGATORIAS para editar Plant 3D vía dwg-mcp sin crashes
    ├── Cambios_Pendientes_Memoria_y_Listas_Rev4_S2.md
    ├── Revision_Valvulas_e_Instrumentacion_S2.docx / .pdf
    ├── Tuberías del S2 en Plant 3D guía paso a paso.pdf
    └── Válvulas, accesorios e instrumentos del S2 en Plant 3D.pdf
```

---

## 3. Guía rápida para estudiantes (uso seguro del proyecto)

1. **Abrir siempre desde `Vault` (nunca desde OneDrive):**
   * En AutoCAD Plant 3D, abrir explícitamente `PROYECTO_SUBSISTEMA_2_V2\PROYECTO_SUBSISTEMA_2_V1\Project.xml` dentro de `D:\Vault\...\Trabajo_Proyectos_4GITI`.
   * **No** usar *Recientes* si apunta a rutas antiguas de OneDrive.
2. **Evitar conflictos binarios y locks:**
   * No ejecutar `git pull --rebase`, `git rebase`, `git stash` ni `git checkout` mientras Plant 3D esté abierto con `.dwg`/`.dcf`.
   * Lo más seguro es cerrar Plant 3D y Word antes de hacer *commit* y *push* desde **GitHub Desktop**.
   * Los ficheros `.dwl`, `.dwl2`, `.plck` y `~$*` están ignorados en `.gitignore` y nunca deben subirse.
3. **Convenciones de entrega:**
   * Mantener coherencia exacta entre los **9 `.docx`** y `Mediciones_S2.xlsx` de `Documentos_generados/` (**Rev. 6**) y los planos P&ID (`SP-PID-201_Rev6.pdf`) / modelo 3D (`3D_S2_Rev6.dwg`).
   * Al exportar PDFs desde Word, revisar que no queden **páginas en blanco** ni referencias de revisión anteriores.

---

## 4. Contexto obligatorio para nuevas conversaciones con modelos de IA

Si inicias un chat nuevo sobre este repositorio, sigue estas pautas antes de proponer o ejecutar cambios:

1. **Orden de lectura recomendado al empezar:**
   * **Siempre:** este `README.md` y [`Documentos_base/StudentPack.pdf`](Documentos_base/StudentPack.pdf).
   * **Si vas a editar documentos o auditar coherencia:** [`Documentos_generados/`](Documentos_generados/) (los **9 `.docx`** y [`Mediciones_S2.xlsx`](Documentos_generados/Mediciones_S2.xlsx) en **Rev. 6** son la referencia vigente) y [`Revisiones_subsistema2/Revision_S1.md`](Revisiones_subsistema2/Revision_S1.md). Ten en cuenta que [`Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md`](Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md), [`Revisiones_subsistema2/Revision_Propia.md`](Revisiones_subsistema2/Revision_Propia.md) y [`Revisiones_subsistema2/Auditoria_Completa_Rev5_2026-12-03.md`](Revisiones_subsistema2/Auditoria_Completa_Rev5_2026-12-03.md) son registros históricos de **Rev. 5**.
   * **Si vas a tocar AutoCAD Plant 3D (`3D_S2.dwg` o `P&ID_SUBSISTEMA_2*.dwg`) por MCP:** leer **íntegra y obligatoriamente** [`Instrucciones_IA_3D/plant3d-mcp-rules.md`](Instrucciones_IA_3D/plant3d-mcp-rules.md) antes de la primera llamada a `dwg-mcp`.
2. **Reglas críticas para edición CAD vía `dwg-mcp` (resumen):**
   * Ejecutar `dwg_list_available_targets` → `dwg_switch_target` (`rebind: true, verify: true`) → `dwg_health` → `dwg_list_open_documents` **estrictamente en serie**.
   * Respetar fronteras de transacción en `dwg_send_code`: `PipePart.CreatePipe().Append(...)`, `BranchWrapper`, `PnP3dTagFormat` y `LayoutManager.Current` van **fuera** de cualquier `Transaction`; usar `PipingObjectAdder` en transacción corta + `Commit()` antes de alinear puertos y conectar con `ConnectionManager.Connect(...)`.
   * Prohibido llamar `RoutingHelper.Connect` entre diámetros distintos, `ConnectorWrapper.Connect` en transacción, editar `.pspc` en caliente sin `PnPRowRelations`, usar `dwg_run_lisp` o barrer todo `ModelSpace` con `GetAllProperties`/`GeometricExtents` en un solo script (>30 s timeout).
   * Para guardar `3D_S2.dwg` si `dwg_save_drawing` excediera los 30 s por `THUMBSAVE = 1`, guardar vía `dwg_send_code` poniendo temporalmente `THUMBSAVE = 0` alrededor de `db.SaveAs(...)`, validar `openPortsCount == 10` (extremos abiertos esperados) y reportar con `dwg_report_task_result`.
3. **Verificación sobre disco antes de responder:**
   * [`Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md`](Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md), [`Revisiones_subsistema2/Revision_Propia.md`](Revisiones_subsistema2/Revision_Propia.md) y [`Revisiones_subsistema2/Auditoria_Completa_Rev5_2026-12-03.md`](Revisiones_subsistema2/Auditoria_Completa_Rev5_2026-12-03.md) se conservan como fotos históricas de la etapa **Rev. 5** (`02–03/12/2026`). Comprobar siempre el contenido real actual de **Rev. 6** en `Documentos_generados/` y `Piping.dcf`/`ProcessPower.dcf` antes de marcar un punto como pendiente.
