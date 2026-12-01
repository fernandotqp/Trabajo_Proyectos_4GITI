# Reglas Operativas `dwg-mcp` para Autodesk AutoCAD Plant 3D

Directivas obligatorias para editar modelos 3D (`3D_S2.dwg` / `Piping.dcf`) y P&ID (`P&ID_SUBSISTEMA_2*.dwg` / `ProcessPower.dcf`) mediante `dwg-mcp` sin provocar cuelgues ni corrupción.

---

## 1. Secuencia obligatoria de ejecución

Ejecutar las herramientas **en serie** (nunca en paralelo si mutan enlace, cámara o geometría) en este orden exacto:

1. **Preparación fuera de CAD (antes de conectar):**
   - Verificar que el proyecto está abierto desde la ruta de `Vault` (`Project.xml`), **nunca** desde OneDrive.
   - Comprobar locks activos (`.dwl`, `.dwl2`, `.plck`). No tocar `.pspc` ni `.dcf` por SQLite mientras `acad.exe` tenga el proyecto abierto.
   - Hacer copia de seguridad previa de `3D_S2.dwg`, `P&ID_SUBSISTEMA_2*.dwg`, `Piping.dcf` y `ProcessPower.dcf`.
2. **Handshake MCP obligatorio:**
   1. `dwg_list_available_targets` (`{}`) → obtener `pid` vivo (`target: "pid:<PID>"`).
   2. `dwg_switch_target` (`{"rebind": true, "target": "pid:<PID>", "verify": true}`) → esperar confirmación antes de llamar otra tool.
   3. `dwg_health` (`{"check_updates": false}`) → confirmar `"healthy": true` y `"is_quiescent": true`.
   4. `dwg_list_open_documents` (`{}`) → verificar `document_id` y `path` exacto. Si falta o hay que cambiar entre 3D y P&ID, usar `dwg_open_drawing` / `dwg_activate_document` y **repetir `dwg_switch_target` con `expected_document_id`**.
3. **Lectura previa (`dwg_send_code`, `usage_context: "project"`):**
   - Consultar handles, `RowId` (`if (dlm.HasLinks(id))`), coordenadas exactas de puertos (`PortType.All`) y `P3dLineGroup` en transacciones cortas `OpenMode.ForRead`.
4. **Edición C# respetando fronteras de transacción (`dwg_send_code`):**
   - **Fase A (dentro de `Transaction` `ForRead`):** recoger `ObjectId`/`Pair` existentes, buscar catálogos (`SpecManager.GetSpecManager().SelectParts(...)`) y símbolos (`ContentManager.GetContentManager().GetSymbol(sp, db)`) antes de escribir.
   - **Fase B (FUERA de toda `Transaction`):** enrutar con `PipePart.CreatePipe().Append(...)`, `ElbowPart.CreateElbow().Append(...)`, `BranchWrapper`, `PnP3dTagFormat.findOrCreateNewLineGroup(...)`, `assignLineNumberTag(...)`, `dlm3d.RemoveUnusedLineGroups()`, y operaciones de `LayoutManager.Current`.
   - **Fase C (`Transaction` corta `OpenMode.ForWrite`):** crear e insertar `PipeInlineAsset` mediante `PipingObjectAdder(dlm3d, db).Add(sp, asset)` (y `tr.AddNewlyCreatedDBObject(asset, true)` cuando proceda), fijar `Layer`/`SymbolId`/`Position`/`SetOrientation(xAx, zAx)` y hacer **`tr.Commit()` antes de leer puertos o mover por puerto**.
   - **Fase D (`Transaction` separada `ForWrite`):** alinear al puerto exacto (`asset.Position += targetPos - port.Position`) y ejecutar `ConnectionManager.Connect(pair1, pair2)` solo si `DistanceTo < 0.5 mm`, seguido de `tr.Commit()`.
   - **Fase E (FUERA de `Transaction`):** actualizar metadatos con `dlm.SetProperties(rid, StringCollection, StringCollection)` (preferido) o `pnpDb.GetRow(rid)` (`BeginEdit`/`EndEdit`) y cerrar con `dlm.AcceptChanges()`.
5. **Guardado, verificación visual y cierre:**
   - Llamar `dwg_save_drawing` (`{"confirm": true}`).
   - Para capturar pantalla: ejecutar primero `dwg_zoom_to_entity` / `dwg_zoom_extents` y, en una llamada posterior separada, `dwg_capture_view_image` (`{"pixel_size": 1600}`).
   - Cerrar todo bloque de edición llamando una vez a `dwg_report_task_result` con `call_ids` y enlaces `[etiqueta](dwg:<handle>)`.

---

## 2. Causas de crash y prohibiciones estrictas (DO NOT)

* **DO NOT llamar a `RoutingHelper.Connect(...)` entre diámetros distintos** (causó `plugin read timeout` + `TARGET_LOST` en Step 176, `pid:19968`). `AutoFlange` en `DefaultConnectorsConfig.xml` exige igualdad estricta de `NominalDiameter`; al unir p.ej. `DN200` con boquilla `DN125`, insertar explícitamente un `Reducer` con `PipingObjectAdder` + `PipePart.CreatePipe().Append(...)`.
* **DO NOT invocar `ConnectorWrapper.Connect` dentro de una `Transaction` ni sobre piezas recién creadas sin `Append` confirmado** (causó `plugin closed connection` en Step 202, `pid:31492`). Sustituir siempre por `PipeWrapper.Append(pairA, pairB, lgId)` fuera de transacción o `ConnectionManager.Connect(pair1, pair2)` tras commit.
* **DO NOT usar `BranchWrapper` sobre tubería ya conectada en el nodo, demasiado corta o con `Offset` sin validar** (causó `InvalidOperationException` + `plugin closed connection` en Steps 237 y 244, `pid:18660`). Crear tramo limpio con `Append(new Pair(), farPair, lgId)`, leer su puerto real `S1` tras commit, calcular punto ortogonal exacto en `Update(pt, true, out chg)` y ejecutar `Append(lgId)`.
* **DO NOT instanciar `new PipeInlineAsset()` con `SymbolId` sin `PipingObjectAdder.Add(specPart, asset)` ni intentar escribir `Part.PartSizeProperties`** (error `CS0200` en Step 285; llamar `.GetPorts()` sobre ese objeto huérfano provocó `plugin closed connection` en Step 287, `pid:22148`). Obtener siempre `SpecPart` + `conMgr.GetSymbol(sp, db)`, registrar con `PipingObjectAdder`, y hacer `Commit()` antes de consultar `GetPorts()`.
* **DO NOT editar `Spec Sheets\16HC01.pspc` en caliente mientras AutoCAD Plant 3D esté abierto, ni insertar filas sin sus relaciones `PnPRowRelations` (`PartPort` + `Actuator`), ni forzar `SpecManager.ReleaseSpec`/`LoadSpec` + `conMgr.GetSymbol` en caliente** (causó `plugin read timeout` + `HEALTH_TIMEOUT` en Step 535, `pid:36892`). Si falta una pieza en spec con CAD abierto, construir un `new NonSpecPart(baseSpecPart, true)` en memoria (ver §3, Step 816); si se edita `.pspc`, cerrar AutoCAD antes y validar `PRAGMA integrity_check` + `PnPRowRelations`.
* **DO NOT ejecutar `LayoutManager.Current.RenameLayout(...)` ni `DeleteLayout(...)` dentro de una `Transaction`** (causó `plugin read timeout` + deadlock de UI + `HEALTH_TIMEOUT` en Step 1204, `pid:36408`). Llamar siempre a `LayoutManager.Current` fuera de cualquier `using (var tr = ...)`.
* **DO NOT barrer todo `ModelSpace` leyendo `ent.GeometricExtents` y `dlm.GetAllProperties(...)` sobre todas las entidades en un solo script** (superó 30 s provocando `plugin read timeout` en Steps 963 y 1184). Filtrar antes por `Layer` o tipo concreto, envolver `GeometricExtents` en `try/catch`, o leer `Piping.dcf` / `ProcessPower.dcf` offline con SQLite `?mode=ro`.
* **DO NOT lanzar en paralelo herramientas MCP incompatibles:**
  - Nunca paralelizar `dwg_switch_target` + `dwg_list_open_documents` (`TARGET_VERIFICATION_FAILED` + `TARGET_LOST` en Step 910).
  - Nunca paralelizar `dwg_zoom_*` / `dwg_send_code` con `dwg_capture_view_image` ni pedir `pixel_size: 4096` durante un redibujo (`"drawing, layout, viewport or camera changed during capture"` en Step 1140).
  - Nunca paralelizar `dwg_health` con un `dwg_send_code` pesado que pueda colgar el proceso (Step 255).
* **DO NOT llamar `dlm.FindAcPpRowId(id)` sin comprobar `dlm.HasLinks(id)`** (lanza `DLException: ObjectDoesNotHaveLink` en Steps 564 y 1106).
* **DO NOT llamar `dwg_run_lisp`** (bloqueada por política del gateway), **DO NOT usar `async`/`await`, `#load`, ni devolver objetos AutoCAD/COM en `dwg_send_code`** (solo DTOs/tipos primitivos serializables a JSON), y **DO NOT abrir el proyecto desde OneDrive** (Step 899: OneDrive movió `3D_S2.dwg` a `D:\$RECYCLE.BIN` y generó duplicados `*-DESKTOP-52LLEO9.*`).

---

## 3. Parámetros y payloads que SÍ funcionan

Payloads reales extraídos literalmente de llamadas exitosas del historial:

### A. Selección de instancia, apertura, guardado, zoom, captura e informe

```json
// dwg_list_available_targets (Step 907)
{}

// dwg_switch_target con verificación de PID y documento abierto (Step 1362)
{
  "expected_document_id": "d26ece906a2141cf815251f44289fd68",
  "rebind": true,
  "target": "pid:20560",
  "verify": true
}

// dwg_health sin comprobación de actualizaciones (Step 255)
{"check_updates": false}

// dwg_open_drawing (Step 1357 — adaptar ruta actual de Vault)
{
  "activate": true,
  "path": "D:\\OneDrive_UPM\\Trabajo_Proyectos\\PROYECTO_SUBSISTEMA_2_V2\\PROYECTO_SUBSISTEMA_2_V1\\PLANT 3D Models\\3D_S2.dwg"
}

// dwg_zoom_to_entity / dwg_zoom_extents / dwg_capture_view_image (Steps 925, 932, 307)
{"handle": "DC6"}
{}
{"pixel_size": 1600}

// dwg_save_drawing (Step 1366)
{"confirm": true}

// dwg_report_task_result (Step 311)
{
  "body": "Completados los apartados **5.1 (Preparación)** y **5.3 (`L-201-E` + `L-201-E-Ramal`, DN200, Spec `16HC01`)**:\n\n- **T colectora en `(4500, 1750, 200)`:** [Tee 90° DN200](dwg:80A)\n- **Tramo `CT-201 N-1` → colector:** [Tramo principal salida torre](dwg:817)\n- **Rama sur hacia `P-201A N-1` (`L-201-E`):** [Codos y tramos a P-201A](dwg:81C,821,826,829,82C)\n- **Rama norte hacia `P-201B N-1` (`L-201-E-Ramal`):** [Codos y tramos a P-201B](dwg:82F,834,839,83C,83F)\n\nVerificación: `0` puertos abiertos, `CT-201 N-1`, `P-201A N-1` y `P-201B N-1` conectadas, y dibujo guardado.",
  "call_ids": ["f9ffc996555c4a39b946cf20576259b8", "f25dbe23d2b9464984d16379963305b1", "6ec6f7b2572944d885c39d27dacc7001"],
  "outcome": "completed",
  "summary": "Apartados 5.1 y 5.3 completados: L-201-E y L-201-E-Ramal (DN200, 16HC01) trazadas y conectadas",
  "task_id": "s2-piping-5-1-5-3"
}
```

### B. Trazado 3D: codos, tubería y derivación dinámica (`dwg_send_code`, `usage_context: "project"`)

Patrón probado en `Step 583` (`connectWithPipe`) y `Step 600` (`mountInlineTapInstrument`):

```csharp
Func<Autodesk.ProcessPower.PnP3dPipeRouting.PipePart, int, ObjectId, string, ObjectId, string, ObjectId> connectWithPipe =
    (ppart, lgId, id1, pName1, id2, pName2) =>
{
    Autodesk.ProcessPower.PnP3dObjects.Pair pr1, pr2;
    using (var tr = db.TransactionManager.StartTransaction())
    {
        var pt1 = (Autodesk.ProcessPower.PnP3dObjects.Part)tr.GetObject(id1, OpenMode.ForRead);
        var pt2 = (Autodesk.ProcessPower.PnP3dObjects.Part)tr.GetObject(id2, OpenMode.ForRead);
        pr1 = new Autodesk.ProcessPower.PnP3dObjects.Pair { ObjectId = id1, Port = pt1.FindPort(pName1, Autodesk.ProcessPower.PnP3dObjects.PortType.All) };
        pr2 = new Autodesk.ProcessPower.PnP3dObjects.Pair { ObjectId = id2, Port = pt2.FindPort(pName2, Autodesk.ProcessPower.PnP3dObjects.PortType.All) };
        tr.Commit();
    }
    ObjectId pid;
    using (var pw = ppart.CreatePipe())
    {
        pw.StartPoint = pr1.Port.Position;
        pw.EndPoint = pr2.Port.Position;
        pw.Append(pr1, pr2, lgId);
        pid = pw.CreatedIds[0];
    }
    using (var tr = db.TransactionManager.StartTransaction())
    {
        var lt = (LayerTable)tr.GetObject(db.LayerTableId, OpenMode.ForRead);
        ((Entity)tr.GetObject(pid, OpenMode.ForWrite)).LayerId = lt["TUBERIAS_S2"];
        tr.Commit();
    }
    return pid;
};

// Puerto dinámico en pared de tubería para olet / derivación (Step 600):
string dName;
using (var tr = db.TransactionManager.StartTransaction())
{
    var hp = (Autodesk.ProcessPower.PnP3dObjects.Pipe)tr.GetObject(hostPipeId, OpenMode.ForWrite);
    dName = hp.GenerateDynamicPortName(false);
    var dp = new Autodesk.ProcessPower.PnP3dObjects.Port();
    dp.Name = dName;
    dp.IsDynamic = true;
    dp.IsSymbolic = false;
    dp.Position = wallPos;
    dp.Direction = outDir;
    dp.NominalDiameter = nd15;
    dp.EndType = "BV";
    hp.AddPort(dp);
    tr.Commit();
}
```

### C. Inserción de válvulas/bridas/instrumentos (`NonSpecPart` + `PipingObjectAdder`, Step 816)

```csharp
var ep20 = new Autodesk.ProcessPower.PnP3dObjects.NonSpecPart(sp20, true);
ep20.Name = "CPVI004064";
ep20.Definition = "A=0,B1=16,B2=16,D1=26.9,D2=26.9,D3=0,EX=0,EY=0,H1=105,H2=105,HA=110,L=150,L1A=130,LA=260,LS=0,OF=0,W1=0,W2=0,WA=130";
ep20.Spec = "16HC01";
ep20.PartGuid = g20;
ep20.SetPropValue("PartFamilyId", famGuid);
ep20.SetPropValue("SizeRecordId", g20);
ep20.SetPropValue("PartFamilyLongDesc", "Regulating valve PN 16, C, Electric");
ep20.SetPropValue("PartSizeLongDesc", "Regulating valve ND 20-PN 16, C, L=150.0, Electric, H=260.0, W=130.0");
ep20.SetPropValue("ActuatorFamilyName", "Electric");
ep20.SetPropValue("ActuatorType", "Electric");
ep20.SetPropValue("ActuatorHeight", 260.0);
ep20.SetPropValue("ActuatorWidth", 130.0);

ObjectId sym20 = contentMgr.GetSymbol(ep20, db);
ObjectId sym25 = contentMgr.GetSymbol(ep25, db);

// Para cada elemento j del array jobs (s1, s2, xAx, zAx, layer, dn20, ...):
ObjectId newOid = ObjectId.Null;

using (var trAdd = db.TransactionManager.StartTransaction())
{
    var adder = new Autodesk.ProcessPower.PnP3dObjects.PipingObjectAdder(dlm3d, db);
    var newAsset = new Autodesk.ProcessPower.PnP3dObjects.PipeInlineAsset();
    newAsset.SymbolId = j.dn20 ? sym20 : sym25;
    newAsset.Position = j.s1;
    newAsset.SetOrientation(j.xAx, j.zAx);
    newAsset.Layer = j.layer;

    var partSpec = j.dn20 ? ep20 : ep25;
    adder.Add(partSpec, newAsset);
    newOid = newAsset.ObjectId;
    trAdd.Commit();
}
```

### D. Edición segura de propiedades DLM en 3D y P&ID (`Steps 1108, 1364`)

```csharp
var plantProj = Autodesk.ProcessPower.PlantInstance.PlantApplication.CurrentProject;
var pipDlm = plantProj.ProjectParts["Piping"].DataLinksManager;

void SetProps(Autodesk.ProcessPower.DataLinks.DataLinksManager dlm, int rowId, Dictionary<string, string> kv)
{
    var sc = new System.Collections.Specialized.StringCollection();
    var sv = new System.Collections.Specialized.StringCollection();
    foreach (var p in kv) { sc.Add(p.Key); sv.Add(p.Value); }
    dlm.SetProperties(rowId, sc, sv);
}

SetProps(pipDlm, 3698, new Dictionary<string, string> {
    { "NominalSize", "8" }, { "NominalSpec", "PVC-U" }
});

int rowId = -1;
try { if (dlm.HasLinks(id)) rowId = dlm.FindAcPpRowId(id); } catch {}
```

---

## 4. Protocolo de verificación y recuperación

### Checklist previo a cualquier edición
1. Confirmar en shell/Python que `git status` no tiene rutas de OneDrive activas y que `3D_S2.dwl`/`.plck` corresponden solo a la sesión viva actual en `Vault`.
2. Ejecutar handshake MCP en serie (`list_available_targets` → `switch_target` → `health` → `list_open_documents`) comprobando `document_title` dentro de `D:\Vault\02_Universidad\01_GITI\4_GITI\Proyectos\Trabajo_Proyectos\Trabajo_Proyectos_4GITI\...`.
3. Inspeccionar handles, `RowId` (`HasLinks(id)`) y puertos abiertos **antes** de borrar o desconectar nada.

### Validación obligatoria tras cada edición
1. **Propiedades:** releer `dlm.GetAllProperties(rid, true)` de los `RowId` editados y confirmar valores exactos.
2. **Conectividad (`0` fugas):** recorrer `Part` en `ModelSpace` con `ConnectionManager.IsConnected(new Pair { ObjectId = oid, Port = pt })` sobre `PortType.Static`; exigir `openPorts.Count == 0` salvo límites de batería previstos (que llevan brida ciega/conexión final).
3. **Persistencia:** si se editó `PnPDatabase`, llamar `dlm.AcceptChanges()`; después llamar `dwg_save_drawing` (`{"confirm": true}`), validar salida `"ok": true` y consultar `Piping.dcf` (`?mode=ro`) si hace falta contrastar conteos (`EngineeringItems`, `P3dLineGroup`).

### Recuperación ante crash, timeout o corrupción
1. Ante `plugin closed connection`, `TARGET_LOST` o `HEALTH_TIMEOUT`: **no reintentar el script mutante**; verificar si `acad.exe` sigue vivo. Si está colgado tras 2 `dwg_health` fallidos, finalizar ese `PID` (`Stop-Process -Id <PID>`).
2. Limpiar `.dwl`, `.dwl2` y `.plck` residuales **solo** cuando no quede ningún proceso `acad.exe` abierto.
3. Verificar integridad de `.dwg` (cabecera `AC1032`) y `.dcf` (`PRAGMA integrity_check` en SQLite). Si un archivo desaparece o se corrompe, restaurarlo desde backup/Git (o `D:\$RECYCLE.BIN` `$I*`/`$R*` si hubiera borrado accidental).
4. Reabrir Plant 3D desde `Vault\...\Project.xml`, volver a enlazar el nuevo PID con `dwg_list_available_targets` → `dwg_switch_target` y auditar el estado real antes de continuar.

---

## 5. Estado actual del modelo

- **Completado en CAD (`3D_S2.dwg` / `Piping.dcf`, 161 `EngineeringItems`, 48 `Pipe`, 11 `Valve`, 8 `Instrument`, 5 `Equipment`, 15 `P3dLineGroup`):** redes completas (`CT-201`, `P-201A/B`, `E-201`, `TK-201`), válvulas reguladoras eléctricas `S2-LV-201`/`S2-AV-207`/`S2-LV-211`, 8 instrumentos, plataforma `+4,00 m` y metadatos `DN8 PVC-U`/`PVDF` (`L-501-C`, `L-502-C`, `IQ-501`); `P&ID_SUBSISTEMA_2_Limpio.dwg` está en `Rev. 4`.
- **Pendiente inmediato en `3D_S2.dwg`:** elevar la boquilla/línea de rebose `N-2` (`L-201-H`) de `TK-201` para asegurar `15,0 m³` útiles, purgar el grupo duplicado `3747` (`L-201-E-Ramal?`), corregir códigos de servicio (`CWR`/`CWS`/`RW`/químicos en `Piping.dcf`) y decidir prefijo `S2-`.
- **Pendiente inmediato en `P&ID_SUBSISTEMA_2_Limpio.dwg`:** añadir corte de especificación `SCH40 → 16HC01`, resolver `L-201-I` (`DN25` desde `L-101-B` `DN20`), corregir códigos de servicio, ubicación `Tarragona` en cajetín, quitar `-Ramal` y ruta lateral del plot, exportar `SP-PID-201_Rev4.pdf` y generar 3 capturas 3D limpias.
