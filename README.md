# Trabajo_Proyectos_4GITI — Subsistema 2 (Agua de Enfriamiento)

Proyecto de la asignatura **Proyectos (4.º GITI — UPM)**: diseño de ingeniería básica y de detalle del **Subsistema 2: Circuito de Agua de Enfriamiento** integrado en la *Planta de Servicios Auxiliares Industriales (Tarragona)*.

* **Autores (S2):** Fernando Ramírez Alonso · Fernando Torres-Quevedo Paz
* **Caso de diseño adoptado:** Recirculación `120 m³/h` · salto térmico $\Delta T = 8\ ^\circ\text{C}$ ($35 \to 27\ ^\circ\text{C}$ en torre) · potencia térmica `≈ 1.110 kW` (`CT-201` + `P-201A/B` `1+1` + `E-201` + `TK-201` a `+4,00 m`)
* **Repositorio remoto:** `https://github.com/fernandotqp/Trabajo_Proyectos_4GITI.git` (rama `main`)
* **Ruta local de trabajo recomendada:** `D:\Vault\02_Universidad\01_GITI\4_GITI\Proyectos\Trabajo_Proyectos\Trabajo_Proyectos_4GITI` *(trabajar siempre fuera de OneDrive para evitar borrados o conflictos en archivos de Plant 3D)*

---

## 1. Estado actual del proyecto (corte `02/12/2026`)

> [!IMPORTANT]
> **Sincronización Word ↔ CAD en Rev. 5 completada (`02/12/2026`):** Los **7 documentos Word** de [`Documentos_generados/`](Documentos_generados/), el **P&ID** (`SP-PID-201_Rev5.pdf`, `P&ID_SUBSISTEMA_2*.dwg`, `ProcessPower.dcf`) y el **Modelo 3D** (`3D_S2.dwg`, `Piping.dcf`, `3D_S2_Rev5.dwg` y las 3 vistas `.png`) están ya alineados en **Rev. 5**. Para cerrar por completo la entrega únicamente falta exportar las copias `.pdf` congeladas de los `.docx` (verificando `0` páginas en blanco) y mantener el seguimiento externo con S5/PO y S6.

### A. Documentación Word en Rev. 5 (`01–02/12/2026` — actualizada)
Ubicada en [`Documentos_generados/`](Documentos_generados/):
* `Memoria Subsistema2.docx` — **Rev. 5** (`01/12/2026`): incorpora la revisión cruzada del S1 (`F. Falero y L. Chini, 30/11/2026`) y auditoría MIO (capítulos numerados, pérdidas Darcy–Weisbach, diseño mecánico `P/T`, justificación de bulbo húmedo, `NPSHa` en carga con balsa a `+0,80 m`, margen térmico `E-201`, retirada del prefijo `S2-`, `L-201-I` en `DN20`, caudales reales de S5 y actuadores `20 W`).
* `Subsistema_2_Lista_de_Lineas.docx` — **Rev. 5** (`01/12/2026`): referencia a `SP-PID-201 (Rev. 5)`, `L-201-I` en `DN20`, caudales S5 (`8 L/h` y `0,2 L/h`), `IQ-501`, tabla específica de `P/T` op./diseño, material/`spec` y cotas de eje, y aclaración de ausencia de conexiones físicas con S6.
* `Lista_instrumentos_S2.docx` — **Rev. 5** (`01/12/2026`): tags sin prefijo `S2-` (`PI-201-A`, `LT-201`, `LV-201`, etc.), tipo de señal, rango, consigna/alarmas, cota y alimentación `24 Vdc`.
* `Interconexiones_Subsistema2.docx` — **Rev. 5** (`01/12/2026`): presión de llegada `L-101-B` (`3,3–3,7 bar(g)` menos pérdidas; diseño `6,0 bar(g) / 50 °C`), `L-201-I (DN20)`, llenado de `TK-201` solo en puesta en marcha y datos S5 (`L-501-C`, `L-502-C`, `IQ-501`).
* `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx` — **Rev. 5** (`01/12/2026`): desglose `24 Vdc` (SAI) frente a `230 V` (analizador/PLC/actuadores `≈ 20 W`) y fecha actualizada.
* `Comparacion_alternativas_S2.docx` — **Rev. 5** (`01/12/2026`): alineada con los criterios vigentes (alternativa recomendada C: `120 m³/h · 8 °C`).
* `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` — **Rev. 5** (`02/12/2026`): unificada con `SP-PID-201 (Rev. 5)`, `Memoria S2 (Rev. 5)` y `3D_S2_Rev5.dwg`; incorpora columna explícita de **masa en prueba hidrostática** en Tablas 2.1 y 2.2, `TK-201` con `N-3 DN20` y rebose `N-2` a `Z = +7.250 mm` (`15,18 m³` útiles), nivel operativo de balsa `CT-201` a `+0,80 m` (`z_s = +0,30 m`), **Apdo. 5 con croquis acotados** (planta general y alzados por equipo) + vistas 3D limpias, y citación de la revisión cruzada por S1 (`30/11/2026`).

### B. CAD AutoCAD Plant 3D — P&ID y Modelo 3D en Rev. 5 (`02/12/2026`)
* **P&ID (`P&ID_SUBSISTEMA_2.dwg` / `P&ID_SUBSISTEMA_2_Limpio.dwg` / `ProcessPower.dcf` → `SP-PID-201_Rev5.pdf`):** en **Rev. 5** (`13` `PipeLineGroup` exactos tras purgar 9 huérfanos y unificar `L-201-E`, `15` `PipeLines`, `5` `Equipment`, `15` `Instrumentation`). Tags sin prefijo `S2-`, `L-201-I` y `LV-211` en `DN20`, códigos de servicio normalizados (`CWS`, `CWR`, `RW`, `BD`, `CH`), *spec break* `SCH40 → 16HC01` en `L-101-B`, `DN8 PVC-U` y caña `IQ-501 (PVDF)` confirmados, cajetín con `Tarragona` y `Rev. 5`, sin ruta local impresa ni solapes/cruces en `SP-PID-201_Rev5.pdf`.
* **Modelo 3D (`3D_S2.dwg` / `Piping.dcf` → `Documentos_generados/3D_S2_Rev5.dwg` + 3 capturas `.png`):** en **Rev. 5** (`13` `P3dLineGroup` exactos, `0` grupos `Ramal`, `156` `PipeRunComponent`, `48` `Pipe`, `11` `Valve`, `8` `Instrument`, `5` `Equipment`, servicios alineados `CWS`/`CWR`/`RW`/`BD`/`CH`). Incluye `CT-201`, `P-201A/B` (`1+1`), `E-201` y `TK-201` con rebose `N-2` (`L-201-H`) elevado a `Z = +7.250 mm` (`3,22 m` sobre fondo → `15,18 m³` útiles), `N-3` y `L-201-I`/`LV-211` en `DN20`, 8 instrumentos 3D sin prefijo `S2-`, 3 válvulas de control eléctricas, inyecciones `DN8`, plataforma `+4,00 m`, copia entregable `3D_S2_Rev5.dwg` y 3 capturas limpias (`Vista1_General`, `Vista2_Bombas_Quimicos`, `Vista3_Plataforma_E201_TK201`).

### C. Pendientes restantes para entrega final
1. **Exportar entregables Word `Rev. 5` a PDF congelado:**
   - Generar `.pdf` de los 7 documentos `.docx` de `Documentos_generados/` verificando **0 páginas en blanco** (opcionalmente incrustar las vistas 3D limpias también en `Memoria Subsistema2.docx`).
2. **Cierre formal MIO Req. 8 y dependencias externas:**
   - Asegurar que las listas auxiliares/documentos restantes que corresponda referencian la revisión cruzada del S1 (`30/11/2026`, F. Falero y L. Chini) al exportar a PDF y confirmar el consumo `20 W` con fabricante en compra.
   - Seguimiento externo con **S5/PO** (aprobación del rango de bombas `P-502/P-504` y correcciones de tags en la documentación del S5) y **S6** (coordinación de ubicación de hidrantes en el modelo integrado).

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
├── Documentos_generados/                      # Entregables oficiales del Subsistema 2 (Rev. 5)
│   ├── Memoria Subsistema2.docx               # Rev. 5 (01/12/2026)
│   ├── Subsistema_2_Lista_de_Lineas.docx      # Rev. 5 (01/12/2026)
│   ├── Lista_instrumentos_S2.docx             # Rev. 5 (01/12/2026)
│   ├── LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx # Rev. 5 (01/12/2026)
│   ├── Interconexiones_Subsistema2.docx       # Rev. 5 (01/12/2026)
│   ├── Comparacion_alternativas_S2.docx       # Rev. 5 (01/12/2026)
│   ├── Subsistema_2_Tabla_Equipos_y_Justificacion.docx # Rev. 5 (02/12/2026, prueba hidrostática + croquis)
│   ├── SP-PID-201_Rev5.pdf                    # Plano P&ID limpio oficial (Rev. 5)
│   ├── 3D_S2_Rev5.dwg                         # Copia entregable congelada del modelo 3D (Rev. 5)
│   ├── 3D_S2_Rev5_Vista1_General.png          # Vista 3D limpia: conjunto general
│   ├── 3D_S2_Rev5_Vista2_Bombas_Quimicos.png  # Vista 3D limpia: tren bombas + inyecciones DN8
│   └── 3D_S2_Rev5_Vista3_Plataforma_E201_TK201.png # Vista 3D limpia: plataforma +4,00 m y rebose N-2
│
├── PROYECTO_SUBSISTEMA_2_V2/
│   └── PROYECTO_SUBSISTEMA_2_V1/              # Paquete completo editable de AutoCAD Plant 3D
│       ├── Project.xml                        # Archivo raíz para abrir el proyecto en Plant 3D
│       ├── ProcessPower.dcf                   # Base SQLite de P&ID (Rev. 5)
│       ├── Piping.dcf                         # Base SQLite de tuberías/equipos 3D (Rev. 5)
│       ├── PID DWG/
│       │   ├── P&ID_SUBSISTEMA_2_Limpio.dwg   # Plano P&ID limpio sin cruces (Rev. 5)
│       │   └── P&ID_SUBSISTEMA_2.dwg          # Plano P&ID enlazado a ProcessPower.dcf (Rev. 5)
│       ├── PLANT 3D Models/
│       │   └── 3D_S2.dwg                      # Modelo 3D principal editable del Subsistema 2 (Rev. 5)
│       ├── Spec Sheets/                       # Especificaciones (.pspc/.pspx, incl. 16HC01 ampliada)
│       ├── Isometric/ | Orthos/ | ReportTemplates/
│       └── *.xml / projSymbolStyle.dwg        # Mapeos y estilos del proyecto Plant 3D
│
├── Revisiones_subsistema2/                    # Control de calidad, auditorías y revisiones cruzadas
│   ├── (Revision_MIO_completa)_Auditoría de Faltantes, Erratas y Cumplimiento MIO (S1–S6) (1).pdf
│   ├── Revision_MIO.md                        # Lista de puntos de control MIO para S2
│   ├── estado_de_cumplimiento_mio_subsistema_2.md # Estado actualizado de cumplimiento MIO en Rev. 5 (02/12/2026)
│   ├── Revision_S1.md                         # Revisión cruzada oficial por S1 (30/11/2026)
│   ├── Revision_Propia.md                     # Autoauditoría histórica previa a la actualización Rev. 5
│   ├── plan_de_correcciones_cad_subsistema_2.md # Plan maestro ejecutado para alinear P&ID y 3D a Rev. 5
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
   * Mantener coherencia exacta entre los `.docx` de `Documentos_generados/` (**Rev. 5**) y los planos P&ID (`SP-PID-201_Rev5.pdf`) / modelo 3D (`3D_S2_Rev5.dwg`).
   * Al exportar PDFs desde Word, revisar que no queden **páginas en blanco** ni referencias de revisión anteriores.

---

## 4. Contexto obligatorio para nuevas conversaciones con modelos de IA

Si inicias un chat nuevo sobre este repositorio, sigue estas pautas antes de proponer o ejecutar cambios:

1. **Orden de lectura recomendado al empezar:**
   * **Siempre:** este `README.md` y [`Documentos_base/StudentPack.pdf`](Documentos_base/StudentPack.pdf).
   * **Si vas a editar documentos o auditar coherencia:** [`Documentos_generados/`](Documentos_generados/) (los 7 `.docx` en **Rev. 5** son la referencia vigente), [`Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md`](Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md) y [`Revisiones_subsistema2/Revision_S1.md`](Revisiones_subsistema2/Revision_S1.md).
   * **Si vas a tocar AutoCAD Plant 3D (`3D_S2.dwg` o `P&ID_SUBSISTEMA_2*.dwg`) por MCP:** leer **íntegra y obligatoriamente** [`Instrucciones_IA_3D/plant3d-mcp-rules.md`](Instrucciones_IA_3D/plant3d-mcp-rules.md) antes de la primera llamada a `dwg-mcp`.
2. **Reglas críticas para edición CAD vía `dwg-mcp` (resumen):**
   * Ejecutar `dwg_list_available_targets` → `dwg_switch_target` (`rebind: true, verify: true`) → `dwg_health` → `dwg_list_open_documents` **estrictamente en serie**.
   * Respetar fronteras de transacción en `dwg_send_code`: `PipePart.CreatePipe().Append(...)`, `BranchWrapper`, `PnP3dTagFormat` y `LayoutManager.Current` van **fuera** de cualquier `Transaction`; usar `PipingObjectAdder` en transacción corta + `Commit()` antes de alinear puertos y conectar con `ConnectionManager.Connect(...)`.
   * Prohibido llamar `RoutingHelper.Connect` entre diámetros distintos, `ConnectorWrapper.Connect` en transacción, editar `.pspc` en caliente sin `PnPRowRelations`, usar `dwg_run_lisp` o barrer todo `ModelSpace` con `GetAllProperties`/`GeometricExtents` en un solo script (>30 s timeout).
   * Para guardar `3D_S2.dwg` si `dwg_save_drawing` excediera los 30 s por `THUMBSAVE = 1`, guardar vía `dwg_send_code` poniendo temporalmente `THUMBSAVE = 0` alrededor de `db.SaveAs(...)`, validar `openPortsCount == 10` (extremos abiertos esperados) y reportar con `dwg_report_task_result`.
3. **Verificación sobre disco antes de responder:**
   * [`Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md`](Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md) refleja el estado actualizado tras completar la sincronización **Rev. 5 (`02/12/2026`)**, mientras que [`Revisiones_subsistema2/Revision_Propia.md`](Revisiones_subsistema2/Revision_Propia.md) se conserva como foto histórica previa a dicha actualización. Comprobar siempre el contenido real actual en `Documentos_generados/` y `Piping.dcf`/`ProcessPower.dcf` antes de marcar un punto como pendiente.
