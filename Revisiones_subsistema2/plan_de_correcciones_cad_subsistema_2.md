# Plan de Correcciones CAD — Subsistema 2 (P&ID y Modelo 3D)

## 0. Lo que YA está resuelto en CAD (no tocar)

Según `estado_de_cumplimiento_mio_subsistema_2.md`:

- `L-501-C` y `L-502-C` en DN8 PVC-U + caña de inyección `IQ-501` (PVDF) tanto en P&ID como en 3D.
- Solapamiento `HV-204` / `HA-202` y etiqueta cortada `L-501-C` corregidos en `P&ID_SUBSISTEMA_2_Limpio.dwg`.
- Código de plano `SP-PID-201` en el cajetín.
- Implantación 3D de los 5 equipos, actuadores eléctricos 230 V, 8 instrumentos y plataforma `+4,00 m` con escalera, barandilla y 5 pasos circulares en el tramex.

---

## 1. Cambios comunes en P&ID y Modelo 3D

### 1.1. Eliminar el prefijo `S2-` en instrumentos y válvulas de control

- **Origen:** `estado_de_cumplimiento_mio` (§2.1), `Revision_MIO` (§2.1), `Revision_Propia` (§2.3). Los Word Rev. 5 ya van sin `S2-`.
- **Qué cambiar:**
  - **En P&ID (15 elementos):** pasar `S2-PI-201-A/B`, `S2-TI-201-A/B`, `S2-LT-201`, `S2-LIC-201`, `S2-LV-201`, `S2-TT-202`, `S2-TIC-202`, `S2-AT-207`, `S2-AIC-207`, `S2-AV-207`, `S2-LT-211`, `S2-LIC-211`, `S2-LV-211` a `PI-201-A/B`, `LT-201`, `LV-201`, etc. Actualizar también la Nota 1 de *General Notes*.
  - **En Modelo 3D (11 elementos en `Piping.dcf`):** los 8 instrumentos físicos (`PnPID`: `3704`, `3717`, `3762`, `3781`, `3822`, `3870`, `3891`, `3896`) y las 3 válvulas motorizadas (`4007` `LV-201`, `4010` `AV-207`, `4013` `LV-211`).
- **Cómo abordarlo:** En **Data Manager** (vistas *P&ID Project Data* y *Plant 3D Project Data*), vaciar el campo `Area` (`S2` → vacío) o editar la columna `Tag` de cada instrumento y actualizar las burbujas/etiquetas visibles en `P&ID_SUBSISTEMA_2_Limpio.dwg`.

### 1.2. Pasar `L-201-I` (y `LV-211` + boquilla `TK-201 N-3`) de DN25 a DN20

- **Origen:** `estado_de_cumplimiento_mio` (§2.1) y `Revision_S1` (§3 obs. 2, Importante). En los Word Rev. 5 ya figura `20-16HC01-RW-L-201-I` y `LV-211` (DN20).
- **Qué cambiar:**
  - **En P&ID:** cambiar `25-16HC01-CWR-L-201-I` → `20-16HC01-RW-L-201-I`, boquilla `N-3` de `TK-201` (`PnPID 1537`) a DN20 y tamaño de `LV-211` a DN20.
  - **En Modelo 3D (`3D_S2.dwg`):** actualmente todo el grupo `L-201-I` (`P3dLineGroup 3651`, 12 piezas), la válvula `LV-211` (`PnPID 4013`, $L = 160\text{ mm}$ entre $Z = 1.420$ y $1.580\text{ mm}$) y la boquilla `N-3` de `TK-201` (`PnPID 2058` en `(16900, 2200, 7796.4)`) son DN25.
- **Cómo abordarlo en 3D:**
  1. Seleccionar `TK-201` → icono del lápiz (*Edit Nozzle*) → cambiar `N-3` de DN25 a DN20 (PN16, `16HC01`).
  2. Borrar la válvula `LV-211` (DN25) y los tramos/codos/bridas DN25 de `L-201-I`, revisando la derivación en `L-101-B` `(1000, -700, 600)` para que sea una Tee igual DN20 × DN20.
  3. Trazar `L-201-I` en DN20 (Spec `16HC01`) por el mismo recorrido: `(1000, -700, 600)` → `(17500, -700, 600)` → `(17500, -700, 8300)` → `(17500, 2200, 8300)` → `(16900, 2200, 8300)` → `N-3 (16900, 2200, 7796.4)`.
  4. Insertar `LV-211` en DN20 (misma pieza eléctrica `CPVI004064` $L = 150\text{ mm}$ usada en `LV-201`, centrada en $Z = 1.500\text{ mm}$ en el tramo vertical `(17500, -700, Z)`).

### 1.3. Corregir los códigos de servicio (`CWR` masivo → `CWS`, `CWR`, `RW`, `BD`, `CH`)

- **Origen:** `estado_de_cumplimiento_mio` (§2.1), `Revision_S1` (§3 y §4 nº 5), `Revision_Propia` (§2.1).
- **Asignación exacta ya fijada en `Subsistema_2_Lista_de_Lineas.docx` (Rev. 5):**

| Servicio nuevo | Líneas afectadas | Etiqueta resultante en P&ID |
| :--- | :--- | :--- |
| **CWS** (agua fría) | `L-201-E`, `L-201-A`, `L-201-K`, `L-201-C` | `200-16HC01-CWS-L-201-E`, `150-16HC01-CWS-L-201-A/K/C` |
| **CWR** (retorno/expansión) | `L-201-B`, `L-201-D`, `L-201-G`, `L-201-H` | *(Ya están en CWR, se mantienen)* |
| **RW** (agua bruta S1) | `L-101-B`, `L-201-I` | `20-SCH40-RW-L-101-B` / `20-16HC01-RW-L-101-B`, `20-16HC01-RW-L-201-I` |
| **BD** (purga / blowdown) | `L-201-F` | `25-16HC01-BD-L-201-F` |
| **CH** (químicos S5) | `L-501-C`, `L-502-C` | `8-PVC-U-CH-L-501-C`, `8-PVC-U-CH-L-502-C` |

- **Cómo abordarlo:** Añadir `RW`, `BD` y `CH` a la lista de servicios en *Project Setup → P&ID DWG Settings → Pipe Line Group → Service* (si no existen aún), actualizar la columna `Service` en **Data Manager** (tanto en `PipeLineGroup` de P&ID como en `P3dLineGroup` de 3D) y actualizar los rótulos en `P&ID_SUBSISTEMA_2_Limpio.dwg`.

### 1.4. Quitar `-Ramal` de `L-201-E` y unificar grupos en 3D

- **Origen:** `Revision_S1` (§2 y §4 nº 7), `Revision_Propia` (§2.3 y §4 Req. 7).
- **Diagnóstico en base de datos:** En `Piping.dcf` la aspiración está partida en 3 grupos: `L-201-E` (`2304`), `L-201-E-Ramal?` (`3747`, que no está vacío: aún contiene 3 piezas: codo 90° `3816`, tubo `3918` y codo 45° `3691`) y `L-201-E-Ramal` (`3783`, con 8 piezas).
- **Cómo abordarlo:**
  - **En 3D:** Seleccionar las 11 piezas de la rama norte hacia `P-201B` (las 3 de `L-201-E-Ramal?` + las 8 de `L-201-E-Ramal`) y asignarles `Line Number Tag = L-201-E` (`2304`). Cuando `3747` y `3783` queden con 0 piezas, purgar grupos no usados (`RemoveUnusedLineGroups` / Data Manager) para dejar exactamente los 13 grupos de línea reales.
  - **En P&ID:** Cambiar el rótulo `200-16HC01-CWR-L-201-E-Ramal` a `200-16HC01-CWS-L-201-E` y fusionar `PipeLineGroup 613` en `L-201-E` (`601`).

---

## 2. Cambios exclusivos en el P&ID

> **Nota importante de arquitectura CAD:** Actualmente `ProcessPower.dcf` tiene vinculado únicamente `P&ID_SUBSISTEMA_2.dwg` (1,22 MB), mientras que `P&ID_SUBSISTEMA_2_Limpio.dwg` (65 KB, de donde sale el PDF limpio sin cruces) es un dibujo 2D fuera de `PnPDrawings`. Conviene aplicar los cambios gráficos sobre `P&ID_SUBSISTEMA_2_Limpio.dwg`, añadirlo al proyecto desde *Project Manager → Copy Drawing to Project* y mantener limpia `ProcessPower.dcf` para la integración global de los 6 subsistemas.

1. **Añadir Spec Break (`SCH40` → `16HC01`) en `L-101-B`** (`estado_de_cumplimiento_mio` §2.1, `Revision_MIO` §2.1, `Revision_S1` §3):
   - Colocar un símbolo *Spec Break* a la entrada de `L-101-B` (límite de batería S1/S2, antes de la derivación de `L-201-I`), rotulando `20-SCH40-RW-L-101-B` (PN10) a la izquierda y `20-16HC01-RW-L-101-B` (PN16) a la derecha.
   - Cambiar también la boquilla `CT-201 N-2` (`PnPID 769`) de `SCH40` a `16HC01`.

2. **Retirar la nota de «material PVC-U pendiente de confirmar» en `L-502-C`** (`Revision_S1` §4 nº 3, Importante):
   - En los Word Rev. 5 el material PVC-U ya está confirmado con S5. Borrar el texto junto a `L-502-C` en el dibujo y quitar/sustituir la Nota 4 de *General Notes* (por ejemplo, indicando que el llenado de `TK-201` por `L-201-I` se realiza solo en puesta en marcha).

3. **Actualizar el cajetín a Rev. 5 (01/12/2026), añadir Tarragona y ajustar autor** (`Revision_S1` §4 nº 8–9, `Revision_Propia` §2.5.5):
   - En *Project Name and Address*, añadir: `Planta de Servicios Auxiliares Industriales — Tarragona`.
   - Añadir la fila: `5 | Revisión cruzada S1 y auditoría MIO (tags, servicios, L-201-I DN20, spec break) | 01/12/2026` (todos los Word Rev. 5 ya citan `SP-PID-201 (Rev. 5)`).
   - Ajustar el ancho de texto (*Width factor* $\approx 0.88$) de `Fernando Torres-Quevedo` en la casilla *Author* para que no pise la línea derecha del cajetín.

4. **Eliminar la ruta local vertical del margen derecho y exportar PDF único** (`estado_de_cumplimiento_mio` §2.1, `Revision_S1` §4 nº 4, Importante):
   - En el Layout de `P&ID_SUBSISTEMA_2_Limpio.dwg`, borrar o pasar a capa no imprimible (`Defpoints`) el texto/campo exterior derecho que imprime `D:\OneDrive_UPM\...` (y verificar en `PLOT` que *Plot stamp on* está desactivado).
   - Exportar con `DWG To PDF.pc3` (1:1, `PID.ctb`, 1 página) como `SP-PID-201_Rev5.pdf` / `P&ID_SUBSISTEMA_2_Rev5.pdf`, y borrar los PDFs antiguos de `Documentos_generados/`.

5. **Limpiar registros basura en `ProcessPower.dcf`** (`Revision_Propia` §2.2.3 y §4 Req. 1):
   - Purgar en Data Manager + `AUDITPROJECT` el grupo eliminado `L-601-A` (`PnPID 1519`), el segmento huérfano `?-?-?-?` (`667`), los 8 `PipeLineGroup` vacíos `?` y los 2 `PipingSpecialtyItems` `?-?`.

---

## 3. Cambios exclusivos en el Modelo 3D (`3D_S2.dwg`)

### 3.1. Elevar la boquilla de rebose `N-2` y `L-201-H` en `TK-201` a $Z = +7.250\text{ mm}$ ($\ge 15,0\text{ m}^3$ útiles)

- **Origen:** `Revision_Propia` (§1.4 y §4 Req. 5/7, Alto). En `Subsistema_2_Lista_de_Lineas.docx` (Rev. 5) ya se fijó la cota `+7,25 m`.
- **Datos exactos en `Piping.dcf`:**
  - `TK-201` apoya en $Z = +4.030\text{ mm}$ ($\varnothing 2.450\text{ mm}$, área $4,714\text{ m}^2$, techo en $Z \approx 7.630\text{ mm}$). Para $15,0\text{ m}^3$ útiles hace falta $Z \ge 7.212\text{ mm}$.
  - Ahora mismo la boquilla `N-2` (`PnPID 2035`, DN50) y el tramo horizontal `3756` + codo `3745` de `L-201-H` están en $Z = +6.830\text{ mm}$ ($13,2\text{ m}^3$). Hay que subirlos $+420\text{ mm}$ hasta $Z = +7.250\text{ mm}$ ($15,18\text{ m}^3$ útiles).
- **Cómo abordarlo:**
  1. Seleccionar `TK-201` → *Edit Nozzle* → seleccionar `N-2` (DN50) y subir su altura $H$ sobre la base del tanque $+420\text{ mm}$ (de $2.800\text{ mm}$ a $3.220\text{ mm}$, quedando en `(18350, 2500, 7250)`).
  2. Borrar las 3 piezas actuales de `L-201-H` (tubo horizontal `3756`, codo 90° `3745` y bajante `3616`) y volver a trazar `L-201-H` (DN50, `16HC01`, capa `TUBERIAS_S2`) desde el puerto de `N-2 (18350, 2500, 7250)` → `(19400, 2500, 7250)` → bajada vertical hasta $Z = 0$.
  3. Verificar 0 gotas de desconexión (*Waterdrop*).

### 3.2. Sacar 3 capturas limpias del modelo 3D y reflejar revisión

- **Origen:** `estado_de_cumplimiento_mio` (§2.7), `Revision_MIO` (§2.7), `Revision_Propia` (§4 Req. 7).
- **Cómo abordarlo:**
  - **No renombrar en bruto** `3D_S2.dwg` desde el Explorador de Windows (rompería su vínculo en `Piping.dcf`); actualizar su campo `Revision = 5` desde *Project Manager → Properties* (y, solo si en la entrega piden el archivo con sufijo en el nombre, exportar una copia adicional `3D_S2_Rev5.dwg` al final).
  - Con estilo *Shaded with Edges* / *Realistic*, exportar 3 capturas `.png` limpias:
    1. Isométrica general del S2.
    2. Detalle planta baja (bombas `P-201A/B`, `AT-207`, `AV-207`, acometidas DN8 PVC-U + `IQ-501`).
    3. Detalle plataforma `+4,00 m` (`E-201`, `TK-201`, escalera, barandilla y los 5 pasos en tramex).
  - *(Además, una planta y alzado acotados servirán para cerrar los croquis pendientes de `Subsistema_2_Tabla_Equipos_y_Justificacion.docx`.)*

---

## 4. Observaciones menores en `Revision_Propia.md` (§2.5) que NO conviene tocar

En `Revision_Propia.md` (§2.5) aparecen tres apuntes adicionales que ni MIO ni S1 exigen:

- **Válvulas de corte en `E-201` y bypass en válvulas de control:** no añadirlas; desincronizarían la Memoria, Lista de Instrumentos y CDPE que ya están cerrados en Rev. 5.
- **Separación de boquillas de `E-201` (1.500 mm en 3D vs. 650 mm de ancho de catálogo):** no moverlas en 3D salvo petición expresa de Estructura, porque obligaría a desplazar los 4 tubos verticales DN150 y rehacer los 4 taladros circulares $\varnothing 260\text{ mm}$ de la rejilla `StructureGrating`. Basta con anotar en la Ficha de Equipos que el bloque 3D es esquemático paramétrico.
- **Símbolos de `CT-201` y `TK-201` en P&ID:** S1 ya dio por bueno el P&ID sin objeción al símbolo de `CT-201`; en `TK-201`, como los Word Rev. 5 ya lo definen como «tanque atmosférico con venteo», opcionalmente se puede añadir un pequeño símbolo de venteo superior en `P&ID_SUBSISTEMA_2_Limpio.dwg` para igualarlo a la boquilla `N-4` del 3D.

---

## 5. Orden recomendado de ejecución y cómo trabajar seguro

1. **Copia de seguridad y apertura limpia:** Con Plant 3D cerrado, respaldar la carpeta `PROYECTO_SUBSISTEMA_2_V1` y abrir el proyecto exclusivamente desde `D:\Vault\...\Project.xml` (nunca desde recientes de OneDrive).

2. **Primero Modelo 3D (`3D_S2.dwg`):**
   1. Subir `TK-201 N-2` + rehacer `L-201-H` a $Z = +7.250\text{ mm}$.
   2. Cambiar `TK-201 N-3` a DN20 + rehacer `L-201-I` y `LV-211` en DN20.
   3. Unificar `L-201-E-Ramal?` y `L-201-E-Ramal` dentro de `L-201-E` y purgar los grupos vacíos.
   4. Actualizar servicios (`CWS`/`RW`/`BD`/`CH`) y quitar `S2-` en los 11 tags 3D.
   5. Comprobar 0 puertos abiertos, guardar y sacar las 3 capturas `.png`.

3. **Después P&ID (`P&ID_SUBSISTEMA_2_Limpio.dwg` + `ProcessPower.dcf`):**
   1. Quitar `S2-` (15 tags + Nota 1), pasar `L-201-I` / `LV-211` a DN20, quitar `-Ramal` de `L-201-E` y aplicar los nuevos códigos de servicio.
   2. Añadir *Spec Break* en `L-101-B`, borrar la nota de «material pendiente» en `L-502-C`, completar el cajetín (Tarragona, Rev. 5 — 01/12/2026, margen autor) y ocultar la ruta vertical derecha.
   3. Limpiar huérfanos/`L-601-A` en `ProcessPower.dcf`, vincular el limpio y exportar `SP-PID-201_Rev5.pdf`.