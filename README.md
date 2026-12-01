# Trabajo_Proyectos_4GITI — Subsistema 2 (Agua de Enfriamiento)

Proyecto de la asignatura **Proyectos (4.º GITI — UPM)**: diseño de ingeniería básica y de detalle del **Subsistema 2: Circuito de Agua de Enfriamiento** integrado en la *Planta de Servicios Auxiliares Industriales (Tarragona)*.

* **Autores (S2):** Fernando Ramírez Alonso · Fernando Torres-Quevedo Paz
* **Caso de diseño adoptado:** Recirculación `120 m³/h` · salto térmico $\Delta T = 8\ ^\circ\text{C}$ ($35 \to 27\ ^\circ\text{C}$ en torre) · potencia térmica `≈ 1.110 kW` (`CT-201` + `P-201A/B` `1+1` + `E-201` + `TK-201` a `+4,00 m`)
* **Repositorio remoto:** `https://github.com/fernandotqp/Trabajo_Proyectos_4GITI.git` (rama `main`)
* **Ruta local de trabajo recomendada:** `D:\Vault\02_Universidad\01_GITI\4_GITI\Proyectos\Trabajo_Proyectos\Trabajo_Proyectos_4GITI` *(trabajar siempre fuera de OneDrive para evitar borrados o conflictos en archivos de Plant 3D)*

---

## 1. Estado actual del proyecto (corte `01/12/2026`)

> [!IMPORTANT]
> **Desfase actual entre documentos y CAD:** el bloque principal de documentos Word ya fue actualizado el `01/12/2026` a **Rev. 5**, mientras que el P&ID (`P&ID_SUBSISTEMA_2*.dwg`), el modelo 3D (`3D_S2.dwg`) y la tabla de equipos (`26/11/2026`) siguen en **Rev. 4 o anterior**. Antes de la entrega final es imprescindible sincronizar CAD ↔ Word ↔ PDFs congelados.

### A. Documentación en Rev. 5 (`01/12/2026` — actualizada)
Ubicada en [`Documentos_generados/`](Documentos_generados/):
* `Memoria Subsistema2.docx` — **Rev. 5** (`01/12/2026`): incorpora la revisión cruzada del S1 (`30/11/2026`) y auditoría MIO (capítulos numerados, pérdidas Darcy–Weisbach, diseño mecánico `P/T`, justificación de bulbo húmedo, `NPSHa`, margen térmico `E-201`, retirada del prefijo `S2-`, `L-201-I` en `DN20`, caudales reales de S5 y actuadores `20 W`).
* `Subsistema_2_Lista_de_Lineas.docx` — **Rev. 5** (`01/12/2026`): referencia a `SP-PID-201 (Rev. 5)`, `L-201-I` en `DN20`, caudales S5 (`8 L/h` y `0,2 L/h`), `IQ-501`, tabla `P/T`/material/cotas y retirada de menciones antiguas a S6.
* `Lista_instrumentos_S2.docx` — **Rev. 5** (`01/12/2026`): tags sin prefijo `S2-` (`PI-201-A`, `LT-201`, `LV-201`, etc.), señal, rango y alimentación `24 Vdc`.
* `Interconexiones_Subsistema2.docx` — **Rev. 5** (`01/12/2026`): presión de llegada `L-101-B` (`3,3–3,7 bar(g)` menos pérdidas; diseño `6,0 bar(g) / 50 °C`), `L-201-I (DN20)`, llenado de `TK-201` solo en puesta en marcha y datos S5 (`L-501-C`, `L-502-C`, `IQ-501`).
* `LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx` — **Rev. 5** (`01/12/2026`): desglose `24 Vdc` vs `230 V` y fecha actualizada.
* `Comparacion_alternativas_S2.docx` — **Rev. 5** (`01/12/2026`): alineada con los criterios vigentes.

### B. CAD Plant 3D y archivos aún en Rev. 4 o anteriores
* **P&ID (`P&ID_SUBSISTEMA_2_Limpio.dwg` / `P&ID_SUBSISTEMA_2.dwg` / `ProcessPower.dcf`):** en **Rev. 4** (`62` `EngineeringItems`, `15` `PipeLines`, `23` `PipeLineGroup`, `5` `Equipment`, `15` `Instrumentation`). Ya incluye `SP-PID-201`, `DN8 PVC-U`, caña `IQ-501 (PVDF)` y 0 cruces en la versión limpia.
* **Modelo 3D (`3D_S2.dwg` / `Piping.dcf`):** en **Rev. 4** (`161` `EngineeringItems`, `48` `Pipe`, `11` `Valve`, `8` `Instrument`, `5` `Equipment`, `15` `P3dLineGroup`). Modelados los 5 equipos (`CT-201`, `P-201A/B`, `E-201`, `TK-201`), válvulas manuales/retención/filtros, 3 válvulas de control eléctricas (`LV-201`, `AV-207`, `LV-211`), 8 instrumentos 3D, acometidas `DN8` y plataforma `+4,00 m` con 5 pasos circulares.
* **Ficha de Equipos (`Documentos_generados/Subsistema_2_Tabla_Equipos_y_Justificacion.docx`):** sigue en versión del `26/11/2026` (referencia a `P&ID Rev. 3`, falta columna de masa en prueba hidrostática y croquis gráficos incrustados).

### C. Pendientes clave para cerrar entrega (Rev. 5 completa)
1. **Sincronizar CAD Plant 3D (`Rev. 4` → `Rev. 5`):**
   - Retirar el prefijo `S2-` en instrumentos tanto en P&ID como en `3D_S2.dwg` para coincidir con la documentación `Rev. 5` y `StudentPack` (§6.3).
   - Actualizar `L-201-I` a `DN20` en P&ID y 3D, revisar códigos de servicio (`CWS`/`CWR`/`RW`/purga/químicos) y purgar el `P3dLineGroup` sobrante `3747` (`L-201-E-Ramal?`).
   - Elevar en `3D_S2.dwg` la boquilla/rebose `N-2` (`L-201-H`) de `TK-201` (actualmente en `Z = +6.830 mm`, ~`13,2 m³` útiles) para garantizar $\ge 15,0\text{ m}^3$ útiles.
   - En `P&ID_SUBSISTEMA_2_Limpio.dwg`: añadir *spec break* `SCH40 → 16HC01` en `L-101-B`, quitar `-Ramal` de `L-201-E`, añadir `Tarragona` al cajetín, evitar imprimir la ruta local vertical en el PDF y exportar `SP-PID-201_Rev5.pdf`.
   - Sacar 3 capturas limpias del modelo 3D.
2. **Cerrar entregables Word y PDF:**
   - Actualizar `Subsistema_2_Tabla_Equipos_y_Justificacion.docx` (croquis acotados, masa en prueba hidrostática y referencias `Rev. 5`).
   - Exportar todos los `.docx` de `Rev. 5` a `.pdf` congelados verificando **0 páginas en blanco**.
3. **Limpieza del repositorio:**
   - Retirar duplicados obsoletos en raíz (`Lista_instrumentos_S2.docx`, `Subsistema_2_Lista_de_Lineas.docx` en `Rev. 3`), el borrador antiguo `Documentos_generados/DIAMETROS_SUBSITEMA2.docx` y los PDFs viejos del P&ID (`P&ID_SUBSISTEMA_2_23_11.pdf`, `P&ID_SUBSISTEMA_2_Rev4.pdf`).
   - Sincronizar rama `main` con `origin/main` en GitHub (`pull --rebase` o merge desde GitHub Desktop) antes del commit final.

---

## 2. Organización de carpetas

```text
Trabajo_Proyectos_4GITI/
├── README.md                          # Este documento (estado, estructura y guía estudiantes/IA)
├── .gitignore                         # Excluye locks (*.dwl, *.dwl2, *.plck), backups y copias OneDrive
├── Lista_instrumentos_S2.docx         # [OBSOLETO Rev. 3] Duplicado heredado en raíz → retirar
├── Subsistema_2_Lista_de_Lineas.docx  # [OBSOLETO Rev. 3] Duplicado heredado en raíz → retirar
│
├── Documentos_base/                   # Normativa y enunciado oficial de la asignatura
│   ├── StudentPack.pdf
│   └── PIR.(AuxPltTarragona).(14-08-2026).(v1.0) (1).pdf
│
├── Documentos_generados/              # Entregables oficiales del Subsistema 2
│   ├── Memoria Subsistema2.docx                    # Rev. 5 (01/12/2026)
│   ├── Subsistema_2_Lista_de_Lineas.docx           # Rev. 5 (01/12/2026)
│   ├── Lista_instrumentos_S2.docx                  # Rev. 5 (01/12/2026)
│   ├── LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx# Rev. 5 (01/12/2026)
│   ├── Interconexiones_Subsistema2.docx            # Rev. 5 (01/12/2026)
│   ├── Comparacion_alternativas_S2.docx            # Rev. 5 (01/12/2026)
│   ├── Subsistema_2_Tabla_Equipos_y_Justificacion.docx # Pendiente actualizar (26/11/2026)
│   ├── DIAMETROS_SUBSITEMA2.docx                   # [OBSOLETO] Borrador previo → retirar
│   ├── P&ID_SUBSISTEMA_2_Rev4_Limpio.pdf           # Plano limpio vigente actual (Rev. 4)
│   ├── P&ID_SUBSISTEMA_2_Rev4.pdf                  # [OBSOLETO] Versión con solape HV-204/HA-202
│   └── P&ID_SUBSISTEMA_2_23_11.pdf                 # [OBSOLETO] Rev. 3 antigua
│
├── PROYECTO_SUBSISTEMA_2_V2/
│   └── PROYECTO_SUBSISTEMA_2_V1/      # Paquete completo editable de AutoCAD Plant 3D
│       ├── Project.xml                # Archivo raíz para abrir el proyecto en Plant 3D
│       ├── ProcessPower.dcf           # Base SQLite de P&ID
│       ├── Piping.dcf                 # Base SQLite de tuberías/equipos 3D
│       ├── PID DWG/
│       │   ├── P&ID_SUBSISTEMA_2_Limpio.dwg        # Plano P&ID limpio sin cruces
│       │   └── P&ID_SUBSISTEMA_2.dwg               # Plano P&ID original enlazado
│       ├── PLANT 3D Models/
│       │   └── 3D_S2.dwg                           # Modelo 3D principal del Subsistema 2
│       ├── Spec Sheets/               # Especificaciones (148 archivos .pspc/.pspx, incl. 16HC01)
│       ├── Isometric/ | Orthos/ | ReportTemplates/
│       └── *.xml / projSymbolStyle.dwg             # Mapeos y estilos del proyecto Plant 3D
│
├── Revisiones_subsistema2/            # Control de calidad, auditorías y revisiones cruzadas
│   ├── (Revision_MIO_completa)_Auditoría de Faltantes, Erratas y Cumplimiento MIO (S1–S6) (1).pdf
│   ├── Revision_MIO.md                # Lista de puntos de control MIO para S2
│   ├── estado_de_cumplimiento_mio_subsistema_2.md  # Foto de cumplimiento previa a los Word Rev. 5
│   ├── Revision_S1.md                 # Revisión cruzada oficial por S1 (30/11/2026)
│   ├── Revision_Propia.md             # Autoauditoría exhaustiva previa a la actualización Rev. 5
│   └── Z_old/                         # Borradores previos de revisión cruzada
│
└── Instrucciones_IA_3D/               # Guías técnicas y reglas para asistentes IA / Plant 3D
    ├── plant3d-mcp-rules.md           # REGLAS OBLIGATORIAS para editar Plant 3D vía dwg-mcp sin crashes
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
   * No ejecutar `git pull`/`checkout` ni editar `.dcf`/`.pspc` con Plant 3D abierto.
   * Cerrar siempre Plant 3D y Word antes de hacer *commit* y *push* desde **GitHub Desktop**.
   * Los ficheros `.dwl`, `.dwl2`, `.plck` y `~$*` están ignorados en `.gitignore` y nunca deben subirse.
3. **Convenciones de entrega:**
   * Mantener coherencia exacta entre los `.docx` de `Documentos_generados/` (**Rev. 5**) y los planos P&ID / modelo 3D.
   * Al exportar PDFs desde Word o Plant 3D, revisar que no queden **páginas en blanco** ni rutas locales impresas en los márgenes del plano.

---

## 4. Contexto obligatorio para nuevas conversaciones con modelos de IA

Si inicias un chat nuevo sobre este repositorio, sigue estas pautas antes de proponer o ejecutar cambios:

1. **Orden de lectura recomendado al empezar:**
   * **Siempre:** este `README.md` y [`Documentos_base/StudentPack.pdf`](Documentos_base/StudentPack.pdf).
   * **Si vas a editar documentos o auditar coherencia:** [`Documentos_generados/`](Documentos_generados/) (los `.docx` en **Rev. 5** son la referencia vigente más reciente), [`Revisiones_subsistema2/Revision_MIO.md`](Revisiones_subsistema2/Revision_MIO.md) y [`Revisiones_subsistema2/Revision_S1.md`](Revisiones_subsistema2/Revision_S1.md).
   * **Si vas a tocar AutoCAD Plant 3D (`3D_S2.dwg` o `P&ID_SUBSISTEMA_2*.dwg`) por MCP:** leer **íntegra y obligatoriamente** [`Instrucciones_IA_3D/plant3d-mcp-rules.md`](Instrucciones_IA_3D/plant3d-mcp-rules.md) antes de la primera llamada a `dwg-mcp`.
2. **Reglas críticas para edición CAD vía `dwg-mcp` (resumen):**
   * Ejecutar `dwg_list_available_targets` → `dwg_switch_target` (`rebind: true, verify: true`) → `dwg_health` → `dwg_list_open_documents` **estrictamente en serie**.
   * Respetar fronteras de transacción en `dwg_send_code`: `PipePart.CreatePipe().Append(...)`, `BranchWrapper`, `PnP3dTagFormat` y `LayoutManager.Current` van **fuera** de cualquier `Transaction`; usar `PipingObjectAdder` en transacción corta + `Commit()` antes de alinear puertos y conectar con `ConnectionManager.Connect(...)`.
   * Prohibido llamar `RoutingHelper.Connect` entre diámetros distintos, `ConnectorWrapper.Connect` en transacción, editar `.pspc` en caliente sin `PnPRowRelations`, usar `dwg_run_lisp` o barrer todo `ModelSpace` con `GetAllProperties`/`GeometricExtents` en un solo script (>30 s timeout).
   * Guardar siempre con `dwg_save_drawing` (`{"confirm": true}`), validar `0` puertos abiertos en `PortType.Static` y reportar con `dwg_report_task_result`.
3. **Verificación sobre disco antes de responder:**
   * [`Revisiones_subsistema2/Revision_Propia.md`](Revisiones_subsistema2/Revision_Propia.md) y [`Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md`](Revisiones_subsistema2/estado_de_cumplimiento_mio_subsistema_2.md) reflejan el estado previo a la actualización de los Word a **Rev. 5 (`01/12/2026 20:15`)**; comprobar siempre el contenido real actual de `Documentos_generados/*.docx` y `Piping.dcf`/`ProcessPower.dcf` antes de marcar un punto como pendiente.
