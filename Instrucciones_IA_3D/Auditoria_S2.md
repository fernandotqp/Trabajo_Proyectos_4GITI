# Auditoría de coherencia documental · Subsistema 2 (Rev. 5)

Fecha: 02/12/2026

## Alcance y veredicto

En general la documentación del Subsistema 2 cuadra: tags, DN, caudales, specs y cotas coinciden, y todos los cálculos se han rehecho sin encontrar errores. Quedan 4 discrepancias de prioridad media, 7 de prioridad baja y 2 observaciones técnicas. Este extracto llega hasta la discrepancia M2.

| Documento | Rev. / fecha |
| --- | --- |
| Memoria_Subsistema2.docx | Rev. 5 · 01/12/2026 |
| Subsistema_2_Lista_de_Lineas.docx | Rev. 5 · 01/12/2026 |
| Lista_instrumentos_S2.docx | Rev. 5 · 01/12/2026 |
| LISTA_ELEMENTOS_ELECTRICOS_SUBSISTEMA_2.docx | Rev. 5 · 01/12/2026 |
| Interconexiones_Subsistema2.docx | Rev. 5 · 01/12/2026 |
| Comparacion_alternativas_S2.docx | Rev. 5 · 01/12/2026 |
| Subsistema_2_Tabla_Equipos_y_Justificacion.docx | Rev. 5 · 02/12/2026 |
| Mediciones_S2.xlsx | Rev. 5 · 02/12/2026 |
| SP-PID-201_Rev5.pdf | Rev. 5 · 01/12/2026 |

Método: se han cruzado los datos de cada documento contra los demás y contra el P&ID, y se han recalculado los balances, las velocidades, la hidráulica, las masas y las sumas de las Mediciones.

## Lo que cuadra

Todos los cálculos y recuentos de esta tabla coinciden entre documentos y al recalcularlos.

| Bloque | Comprobación | Documentos |
| --- | --- | --- |
| Balance térmico | 1.110 kW con 120 m³/h y ΔT 8 °C; 54 m³/h con 500 kW | Memoria, Comparación, Tabla de Equipos |
| Balance de agua | E 1,65 · B 0,54 · D 0,012 · M 2,20 m³/h (caso 500 kW: 0,74 · 0,24 · 0,99) | Memoria, Comparación, Lista de Líneas, Interconexiones |
| Velocidades | DN150 1,67 m/s (DI 159,3); DN200 1,00; DN25 0,26; L-101-B 1,78 (DI 20,9) | Memoria, Lista de Líneas |
| Bombas | 16,7 kW en eje, motor 18,5 kW; altura necesaria 19,6 m c.a.; NPSHa 9,6 m (9,4 m a 35 °C) | Memoria, Lista Eléctrica, Tabla de Equipos |
| Ventilador CT-201 | 528 gpm / 75 gpm/hp = 5,3 kW, motor 7,5 kW con variador | Memoria, Lista Eléctrica, Comparación |
| E-201 | A = 92,5 m², de diseño ≈ 102 m², 136 placas, 170 L | Memoria, Tabla de Equipos |
| Alternativas A/B/C | Potencias, ≈ 24 kW, ≈ 31 k€/año y ≈ 18.500 m³/año del caso C | Comparación |
| Masas y cargas | Tablas 2.1 y 2.2 (16.900 / 18.870 kg en plataforma; 29.970 / 34.040 kg en total), volúmenes de TK-201, alerta IPE-200 y peso de la estructura (≈ 3.670 kg) | Tabla de Equipos |
| Longitudes | Suma 82,96 m; A+K+B = 22,73 m, igual que la Memoria | Mediciones, Memoria |
| Recuentos | 46 bridas, 11 válvulas, 8 instrumentos de campo | Mediciones, P&ID, Lista de Instrumentos |
| Instrumentación y lazos | Mismos tags, rangos, señales y 4 lazos; actuadores eléctricos de 230 V y 20 W | Memoria, Lista de Instrumentos, Lista Eléctrica, Mediciones, P&ID |
| Orden en L-201-A | AT-207, luego la purga L-201-F, luego L-502-C, luego L-501-C (IQ-501) y después MX-501 | P&ID, Interconexiones, Memoria (X = 7.800 / 9.000) |
| Cotas de instrumentos | LT-201 a +0,40 (CT-201 N-4), LT-211 a +4,33 (TK-201 N-5), TI-201-A/B a +3,00 / +2,70 | Lista de Instrumentos, Tabla de Equipos, Lista de Líneas |
| Condiciones de diseño | 6 bar(g) / 50 °C en spec 16HC01; límite de batería de L-101-B en Y = −1.000 | Memoria, Lista de Líneas, Interconexiones |

## Discrepancias de prioridad media (M1–M2)

| Nº | Discrepancia | Dónde | Acción propuesta |
| --- | --- | --- | --- |
| M1 | **Número de línea de L-101-B.** La Memoria y la Lista de Líneas dicen que conserva el número del S1 (`20-SCH40-L-101-B`) sin código de servicio. El P&ID rotula el tramo del S2 como `20-16HC01-RW-L-101-B`, y las Mediciones también. | Memoria, Lista de Líneas, Interconexiones (nota 5), P&ID, Mediciones | Elegir un criterio. Lo más limpio: `20-SCH40-L-101-B` hasta el spec break y `20-16HC01-RW-L-101-B` aguas abajo, y explicarlo igual en todos los documentos. |
| M2 | **El perfil de presiones no cierra.** L-201-A ≈ 3,5, L-201-K ≈ 3,3 y L-201-B ≈ 0,8 bar(g) suponen una caída de unos 2,5 bar en E-201, pero la Memoria le da 0,7 bar. La bomba está elegida para 3,5 bar (≈ 36 m) y el circuito pide ≈ 19,6 m. No hay válvula de regulación (HV-202/204 son de compuerta), así que la bomba trabajará con más de 120 m³/h. | Lista de Líneas (tabla 2), Interconexiones, Memoria | Explicar en la Memoria dónde se pierde el exceso: recortar el rodete o elegir la bomba para unos 20–22 m c.a., o añadir una válvula de regulación. Corregir las presiones de L-201-K y L-201-B con el perfil real. |
