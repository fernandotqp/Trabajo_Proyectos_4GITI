# Problemas detectados en el P&ID SP-PID-201 (Rev. 5)

Subsistema 2 – Agua de enfriamiento · Auditoría de coherencia documental · 02/12/2026

El P&ID Rev. 5 tiene tres discrepancias con el resto de documentos del paquete (Memoria, Lista de líneas, Interconexiones y Tabla de equipos).

## M1 – Número de línea de L-101-B distinto al del resto de documentos

- **Dónde:** P&ID frente a Lista de líneas, Memoria e Interconexiones.
- **Evidencia:** el P&ID rotula la línea como `20-16HC01-RW-L-101-B`. Los otros tres documentos la identifican como `20-SCH40-L-101-B` (número del S1), sin código de servicio.
- **Corrección propuesta:** rotular en el P&ID `20-SCH40-L-101-B` aguas arriba del spec break y mantener la nota 4 para el cambio de SCH40 PN10 (S1) a 16HC01 PN16 (S2).

## M2 – TK-201 sin venteo

- **Dónde:** P&ID frente a Memoria (apartado TK-201) e Interconexiones (nota 1).
- **Evidencia:** ambos documentos describen TK-201 como «tanque atmosférico con venteo», pero en el P&ID solo aparecen L-201-I, L-201-G, L-201-H y LT-211. El tanque fija la presión estática del circuito cerrado precisamente porque está abierto a la atmósfera.
- **Corrección propuesta:** dibujar la boquilla de venteo (con cuello de cisne o filtro) en el techo de TK-201.

## M3 – Faltan válvulas de aislamiento y drenajes que otros documentos dan por hechos

- **Dónde:** P&ID frente a Memoria y Tabla de equipos.
- **Evidencia:**
  - La Memoria exige que E-201 sea desmontable para su limpieza, y la Tabla de equipos (§3.5) incluye «válvulas de aislamiento» en los ramales de E-201. En el P&ID solo hay válvulas manuales HV-201 a HV-204, en las bombas.
  - E-201 no puede aislarse por ninguno de sus dos lados.
  - LV-201, AV-207 y LV-211 no tienen válvulas de aislamiento ni bypass.
  - Los límites de batería de L-201-C y L-201-D no tienen válvula.
  - No aparece el vaciado de la balsa de CT-201 que cita la Tabla de equipos (§3.3).
- **Corrección propuesta:** añadir aislamiento en las 4 bocas de E-201, en los límites de batería de L-201-C/D y alrededor de cada válvula de control (con bypass manual al menos en LV-201), además del drenaje de la balsa de CT-201. Si se decide no ponerlas, eliminar la mención en la Tabla de equipos.

## Acciones

- [x] Corregir el número de L-101-B (M1)
- [x] Añadir el venteo de TK-201 (M2)
- [ ] Añadir válvulas de aislamiento, bypass y drenaje de la balsa (M3)
