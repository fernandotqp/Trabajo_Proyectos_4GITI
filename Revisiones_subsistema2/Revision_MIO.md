# Plan de Cambios y Acciones Pendientes — Subsistema 2 (Agua de Enfriamiento)

**Fuente:** Auditoría de Documentación, Faltantes, Erratas y Cálculos Pendientes (Control MIO, Punto 4)  
**Fecha de corte de la auditoría:** 26/11/2026 (17:00 h)  
**Responsables S2:** Fernando Ramírez Alonso y Fernando Torres-Quevedo Paz  

---

## 1. Estado actual frente a los 8 requisitos de MIO

| Requisito MIO | Estado en auditoría | Prioridad |
| :--- | :--- | :--- |
| 1. P&ID vigente | Parcial | Alta |
| 2. Memoria de cálculo | Parcial | Alta |
| 3. Lista de líneas e instrumentos | Parcial | Alta |
| 4. Listado eléctrico (CDPE) | Parcial | Media |
| 5. Ficha para Estructura | **Falta** | **Bloqueante (3D)** |
| 6. Datos de interfaces | **Falta** | **Bloqueante (P&ID)** |
| 7. Modelo 3D individual | **Incompleto** | **Bloqueante (3D)** |
| 8. Revisión técnica | Parcial | Media |

---

## 2. Cambios y acciones por documento / requisito

### 2.1. P&ID (`P&ID_SUBSISTEMA_2.dwg` / `.pdf`) — Req. 1
* [ ] **Corregir especificación de material en líneas químicas de S5:** cambiar la spec de `L-501-C` y `L-502-C` de `16HC01-CWR` (acero al carbono, incompatible con hipoclorito sódico) a `PVC-U`/plástico (acorde con S5).
* [ ] **Unificar especificaciones de tubería:** resolver la mezcla entre `SCH40` (usada en `L-101-B`) y `16HC01`.
* [ ] **Corregir dibujo y solapamientos:**
  * Resolver el solapamiento gráfico en `HV-204` / `HA-202`.
  * Corregir la etiqueta cortada en `L-501-C`.
* [ ] **Normalizar el cajetín y tags:**
  * Sustituir `Drawing Number: 1` por el código normalizado del proyecto.
  * Unificar el criterio del prefijo `S2-` en los instrumentos (actualmente aparece en el P&ID pero está ausente en la memoria de S2 y en el resto de subsistemas).

### 2.2. Memoria de cálculo (`Memoria Subsistema2.pdf`) — Req. 2
* [ ] **Añadir cálculo de pérdidas de carga:** incluir el cálculo justificativo de pérdidas de carga del circuito de impulsión para verificar los $3,5\text{ bar}$ de las bombas `P-201A/B`.
* [ ] **Añadir tabla de diseño mecánico:** incorporar una tabla con las presiones y temperaturas ($P/T$) de diseño mecánico.
* [ ] **Resolver contradicción interna en `L-502-C`:** alinear el caudal de la Memoria (pág. 2, que mantiene $5\text{–}50\text{ L/h}$) con la Lista de Líneas ($0,2\text{ L/h}$, pendiente de confirmación por el PO).
* [ ] **Corregir maquetación:**
  * Eliminar la página 7 en blanco.
  * Corregir la numeración inconsistente de los capítulos.

### 2.3. Lista de líneas e instrumentos (`Subsistema_2_Lista_de_Lineas.pdf`, `Lista_instrumentos_S2.pdf`) — Req. 3
* [ ] **Completar Lista de Líneas:** añadir columnas de $P/T$ de operación, $P/T$ de diseño, material/spec y cotas.
* [ ] **Limpiar notas obsoletas en Lista de Líneas:** eliminar o corregir la nota de la página 2 que sigue mencionando líneas procedentes de S6.
* [ ] **Completar Lista de Instrumentos:** añadir columnas de tipo de señal, rangos, consignas/alarmas y cotas.
* [ ] **Corregir maquetación en Lista de Instrumentos:** eliminar la página 2 en blanco.

### 2.4. Listado eléctrico CDPE (`S2_LISTADO_CDPE_rev3.docx`) — Req. 4
* [ ] **Añadir fecha** al documento.
* [ ] **Desglosar la instrumentación:** separar la fila única actual ($< 0,5\text{ kW}$ a $230\text{ V}$) diferenciando:
  * Transmisores a $24\text{ Vdc}$ (alimentados por SAI).
  * Analizador y actuadores a $230\text{ V}$.
* [ ] **Confirmar consumo de actuadores:** validar el consumo de $20\text{ W}$ con el fabricante.

### 2.5. Ficha y croquis para Estructura — Req. 5 (Falta)
* [ ] **Crear y subir la ficha de Estructura en la carpeta S2** junto con los croquis de apoyo/posicionamiento, indicando dimensiones y masas (en vacío, en funcionamiento y en prueba hidrostática) de todos los equipos:
  * `CT-201` (torre de enfriamiento)
  * `E-201` (intercambiador de placas)
  * `TK-201` (tanque de compensación de $15\text{ m}^3$ a $+4,00\text{ m}$)
  * `P-201A/B` (bombas de recirculación)

### 2.6. Datos de interfaces / interconexiones — Req. 6 (Falta)
* [ ] **Crear y subir el documento de interfaces vigente en la carpeta S2** (actualmente solo existe una versión obsoleta en `S1/Antiguo/Interconexiones_Subsistema2.docx`).
* [ ] **Cerrar la interfaz con S5:**
  * Fijar el caudal nominal de `L-501-C` en $8\text{ L/h}$.
  * Cerrar el caudal definitivo de `L-502-C` tras la aprobación del PO.
  * Verificar la compatibilidad química del acero al carbono en la zona de inyección de `L-201-A`.

### 2.7. Modelo 3D individual (`3D_S2.dwg`) — Req. 7 (Incompleto — Bloqueo inmediato)
* [ ] **Completar la ubicación de equipos en `3D_S2.dwg`:** ubicar los equipos pendientes según la hoja de Estructura (`TK-201`, `E-201` y `P-201A/B`).
* [ ] **Subir paquete editable completo de Plant 3D:** incluir el proyecto completo (no solo el `.dwg` suelto de $422\text{ KB}$).
* [ ] **Añadir trazabilidad y soporte visual:** incluir número de revisión en el nombre del archivo y aportar capturas de apoyo del modelo 3D.

### 2.8. Revisión técnica independiente — Req. 8
* [ ] **Registrar control de pendientes y validación:** incluir un registro formal de pendientes e identificar al revisor técnico independiente con fecha de validación.

---

## 3. Dependencias externas y bloqueos con otros subsistemas

Acciones que dependen de terceros pero que afectan directamente al cierre de S2 y conviene seguir de cerca:

* **Subsistema 5 (Dosificación química):**
  * Debe corregir el choque de tags en su documentación (`L-101-B` pertenece a S2; S5 debe usar `L-101-D`, DN15, $1,0\text{ m}^3/\text{h}$).
  * Debe corregir el origen de la señal de `FY-502` en su P&ID (indica erróneamente *«DESDE S2»*, cuando `FT-109` pertenece a S1).
  * Debe corregir el destino de `L-502-C` en su Excel (figura `L-502-A` en lugar de `L-201-A`).
  * Debe coordinar con S2 la compatibilidad química del antiincrustante con el acero al carbono de `L-201-A`.
* **Project Owner (Joaquín) y MIO:**
  * Aprobación pendiente del cambio de rango de las bombas de antiincrustante `P-502`/`P-504` en S5 ($0,05\text{–}1\text{ L/h}$, candidata Grundfos DDC 6-10 AR), necesaria para desbloquear el cierre de `L-502-C` en S2.
  * Limpieza de versiones obsoletas o duplicadas en la carpeta común `LISTAS ELEMENTOS`.
* **Subsistema 6 (PCI):**
  * Coordinación en el modelo 3D de la ubicación exacta de los 5 hidrantes/BIE en las zonas S1–S5.