# Revisión cruzada del Subsistema 2 por el Subsistema 1

30/11/2026 · Fernando Falero

Revisores: Fernando Falero y Lorenzo Chini (Subsistema 1). Revisados: Fernando Ramírez y Fernando Torres-Quevedo (Subsistema 2).

## Alcance y resultado

Los cálculos del S2 son correctos y el P&ID coincide con la memoria y la lista de líneas en tags, DN y caudales. La L-101-B es compatible con el S1 en DN, caudal y temperatura. Quedan 4 observaciones importantes y 6 menores, ninguna bloqueante (resumen al final).

| Documento del S2 | Revisión | Fecha |
| --- | --- | --- |
| Memoria P&ID Subsistema 2 | Rev. 4 | 27/11/2026 |
| Lista de líneas del P&ID | Rev. 4 | 27/11/2026 |
| P&ID SP-PID-201 (`P&ID_SUBSISTEMA_2`) | Rev. 4 | 28/11/2026 |
| Interconexiones del Subsistema 2 | Sin número | 27/11/2026 |

Documentos del S1 usados para contrastar la L-101-B: memoria Rev. H, listas de líneas e instrumentos e Interconexiones Rev. B (26/11/2026).

## 1. Coherencia de los cálculos de la memoria

Hemos rehecho las 13 cuentas de la memoria con sus mismos datos y todas salen igual, con diferencias de redondeo menores al 3 %.

| Comprobación | Valor del S2 | Recalculado por el S1 | Resultado |
| --- | --- | --- | --- |
| Calor con $120\text{ m}^3/\text{h}$ y $\Delta T = 8\text{ }^\circ\text{C}$ | $1.110\text{ kW}$ | $996 \cdot (120/3600) \cdot 4,18 \cdot 8 = 1.110\text{ kW}$ | Correcto |
| Caudal para $500\text{ kW}$ | $54\text{ m}^3/\text{h}$ | $54,0\text{ m}^3/\text{h}$ | Correcto |
| Evaporación $E$ | $1,65\text{ m}^3/\text{h}$ | $1.110 / 2.430 = 0,457\text{ kg/s} = 1,65\text{ m}^3/\text{h}$ | Correcto |
| Arrastre $D$ ($0,01\%$ de $R$) | $0,012\text{ m}^3/\text{h}$ | $0,012\text{ m}^3/\text{h}$ | Correcto |
| Purga $B = E/(N - 1) - D$ | $0,54\text{ m}^3/\text{h}$ | $0,550 - 0,012 = 0,538\text{ m}^3/\text{h}$ | Correcto |
| Reposición $M = E + B + D$ (L-101-B) | $2,20\text{ m}^3/\text{h}$ | $2,20\text{ m}^3/\text{h}$; coincide con el S1 | Correcto |
| Caso $500\text{ kW}$: $E$ / $B$ / $M$ | $0,74$ / $0,24$ / $0,99\text{ m}^3/\text{h}$ | $0,74$ / $0,24$ / $0,99\text{ m}^3/\text{h}$ | Correcto |
| Potencia de P-201A/B | $16,7\text{ kW}$, motor $18,5\text{ kW}$ | $0,0333 \cdot 3,5 \cdot 10^5 / 0,70 = 16,7\text{ kW}$ | Correcto |
| NPSH disponible | $9,5\text{ m}$ ($27\text{ }^\circ\text{C}$), $9,3\text{ m}$ ($35\text{ }^\circ\text{C}$) | $10,37 - 0,37 - 0,5 = 9,5\text{ m}$; a $35\text{ }^\circ\text{C}$, $9,3\text{ m}$ | Correcto, ver nota |
| Ventilador CT-201 (ASHRAE 90.1) | $9,8\text{ kW}$ máx.; $5,3\text{ kW}$ típico; motor $7,5\text{ kW}$ | $528\text{ gpm} / 40,2 = 13,1\text{ hp} = 9,8\text{ kW}$; $528 / 75 = 5,3\text{ kW}$ | Correcto |
| Área de E-201 ($U = 4.000\text{ W/m}^2\text{K}$, $\text{LMTD} = 3\text{ K}$) | $92,5\text{ m}^2$; $102\text{ m}^2$ con $+10\%$ | $1.110.000 / (4.000 \cdot 3) = 92,5\text{ m}^2$ | Correcto |
| Velocidad DN150 / DN200 con $120\text{ m}^3/\text{h}$ | $1,67$ / $1,00\text{ m/s}$ | DI $159,3$ / $206,5\text{ mm}$ (EN 10220): $1,67$ / $1,00\text{ m/s}$ | Correcto |
| Velocidad de la purga DN25 | $0,27\text{ m/s}$ | DI $27,3\text{ mm}$: $0,26\text{ m/s}$ | Correcto |

**Notas para el S2:**

* El NPSH disponible no incluye la altura del agua de la balsa sobre el eje de la bomba. Es conservador si la bomba está por debajo de la balsa, pero conviene decirlo.
* Con $35\text{ }^\circ\text{C}$ de ambiente seco, la memoria no justifica que la torre pueda dar $27\text{ }^\circ\text{C}$. Eso depende de la temperatura de bulbo húmedo, que habría que indicar como hipótesis.
* Con $\text{LMTD} = 3\text{ K}$, el E-201 queda muy ajustado: si la torre entrega más de $27\text{ }^\circ\text{C}$, no se alcanzan los $30\text{ }^\circ\text{C}$ hacia la planta. Recomendamos citarlo como limitación.

## 2. P&ID frente a memoria y lista de líneas

Las 13 líneas, los 6 equipos, los 12 instrumentos y las 3 válvulas de control coinciden en tag y DN entre el P&ID, la lista y la memoria. Los fallos son de rotulación y de notas, no de diseño.

| Línea | Etiqueta en el P&ID | DN en la lista y la memoria | Caudal en la lista | Resultado |
| --- | --- | --- | --- | --- |
| L-201-A | 150-16HC01-CWR-L-201-A | DN150 | $120\text{ m}^3/\text{h}$ | Coincide |
| L-201-K | 150-16HC01-CWR-L-201-K | DN150 | $120\text{ m}^3/\text{h}$ | Coincide |
| L-201-B | 150-16HC01-CWR-L-201-B | DN150 | $120\text{ m}^3/\text{h}$ | Coincide |
| L-201-C | 150-16HC01-CWR-L-201-C | DN150 | $120\text{ m}^3/\text{h}$ | Coincide |
| L-201-D | 150-16HC01-CWR-L-201-D | DN150 | $120\text{ m}^3/\text{h}$ | Coincide |
| L-201-E | 200-16HC01-CWR-L-201-E y «-L-201-E-Ramal» | DN200 | $120\text{ m}^3/\text{h}$ | Sobra el sufijo «-Ramal» |
| L-201-F | 25-16HC01-CWR-L-201-F | DN25 | $0,54\text{ m}^3/\text{h}$ | Coincide |
| L-201-G | 50-16HC01-CWR-L-201-G | DN50 | Sin flujo | Coincide |
| L-201-H | 50-16HC01-CWR-L-201-H | DN50 | Emergencia | Coincide |
| L-201-I | 25-16HC01-CWR-L-201-I | DN25 | Intermitente | Coincide, pero ver apartado 3 |
| L-101-B | 20-SCH40-CWR-L-101-B | DN20 | $2,2\text{ m}^3/\text{h}$ | Coincide (ver apartado 3) |
| L-501-C | 8-PVC-U-CWR-L-501-C | DN8 | $5\text{–}50\text{ L/h}$ | Coincide |
| L-502-C | 8-PVC-U-CWR-L-502-C | DN8 | $5\text{–}50\text{ L/h}$ | Coincide |

**Equipos e instrumentos:** CT-201, P-201A/B, E-201, TK-201 y MX-501 (del S5), más PI-201-A/B, TI-201-A/B, LT/LIC-201, TT/TIC-202, AT/AIC-207 y LT/LIC-211 con sus válvulas LV-201, AV-207 y LV-211. Están todos en el P&ID con el mismo tag que en la memoria. Las válvulas manuales HV-201 a HV-204, las retenciones HA-201/202 y los filtros ST-201A/B también coinciden con el apartado 3D de la memoria.

**Discrepancias encontradas:**

1. **Material de la L-502-C.** La nota 4 y la nota de dibujo del P&ID dicen «PVC-U pendiente de confirmar», pero la nota (2) del documento de interconexiones dice «se confirma que L-501-C y L-502-C son PVC-U». Hay que dejar una sola versión.
2. **Ruta del archivo impresa.** En el borde derecho del PDF sale en vertical `D:\OneDrive_UPM\Trabajo_Proyectos\...`. Los integradores nos pidieron quitar lo mismo en el S1.
3. **Fechas de la Rev. 4.** El P&ID pone 28/11/2026 y la memoria y la lista ponen 27/11/2026.
4. **Texto de la Rev. 4.** La lista de líneas dice «Últimos ajustes como caudal de líneas provenientes del S5», pero la memoria describe otros cambios (actuadores eléctricos, 3D). Conviene que las tres tablas de revisiones digan lo mismo.
5. **Cajetín.** En «Project Name and Address» no aparece la ubicación (Tarragona), que sí piden en el S1.

## 3. Interconexiones y L-101-B

La L-101-B coincide entre S1 y S2 en DN, caudal, temperatura y especificación. Hay que corregir la presión de llegada y la derivación L-201-I.

| Dato de la L-101-B | S1 (Interconexiones Rev. B y memoria Rev. H) | S2 (lista Rev. 4 e interconexiones) | Resultado |
| --- | --- | --- | --- |
| Tag completo | 20-SCH40-L-101-B | 20-SCH40-CWR-L-101-B | El S2 añade el código de servicio CWR; hay que unificarlo |
| Origen | Colector de distribución, aguas abajo de FL-101 | FL-101 (S1) | Equivalente |
| Destino | S2, reposición de CT-201 | Balsa de CT-201 por LV-201, con derivación L-201-I a TK-201 | Coincide; la derivación es del S2 |
| DN y material | DN20, acero al carbono Sch 40, PN10 | DN20, SCH40 | Coincide |
| Caudal normal y de diseño | $2,2$ / $2,2\text{ m}^3/\text{h}$ | $2,2\text{ m}^3/\text{h}$, más el llenado intermitente de TK-201 | Coincide en reposición; el llenado no tiene caudal |
| Velocidad | $1,78\text{ m/s}$ (DI $20,9\text{ mm}$, Sch 40) | $1,69\text{ m/s}$ | Diferencia por el diámetro interior usado; debe ser $1,78\text{ m/s}$ |
| Presión de operación | $3,3\text{–}3,7\text{ bar(g)}$ en el colector del S1, menos la pérdida hasta el S2 | $\approx 3,5\text{ bar(g)}$ ($4,0 - 0,5$ del filtro) | El S2 no cuenta las pérdidas de tubería |
| Presión y temperatura de diseño | $6\text{ bar(g)}$ / $50\text{ }^\circ\text{C}$ | No se indican | Falta en el S2 |
| Temperatura de operación | $5\text{–}35\text{ }^\circ\text{C}$ | $5\text{–}35\text{ }^\circ\text{C}$ | Coincide |
| Medida de caudal | FT-109 en el S1, con señal al FY-502 del S5 | No se menciona | Ver punto 4 |
| Brida en el límite de batería | PN10 | DIN 2633 (PN16) en $Y = -1.000$ | Compatible en DN20 (mismas dimensiones según EN 1092-1), pero conviene anotarlo |

**Observaciones sobre la L-101-B:**

1. **Presión de llegada.** Los $3,5\text{ bar(g)}$ del S2 son la presión a la salida del filtro, no la de llegada. En el S1 quedan $3,3\text{–}3,7\text{ bar(g)}$ en el colector y la L-101-B pierde unos $21,5\text{ m c.a.}$ cada $100\text{ m}$. Con $30\text{ m}$ de trazado llegarían unos $2,7\text{–}3,1\text{ bar(g)}$. Proponemos poner en ambos documentos «$3,3\text{–}3,7\text{ bar(g)}$ en el límite del S1, menos la pérdida del trazado».
2. **Derivación L-201-I.** Sale en DN25 de una línea DN20, es decir, el ramal es mayor que la línea de la que sale, y además cambia de spec (SCH40 a 16HC01). Recomendamos hacerla DN20, o justificar el DN25 en la memoria.
3. **Caudal de llenado de TK-201.** La L-101-B está dimensionada para $2,2\text{ m}^3/\text{h}$. Si LV-211 llena TK-201 mientras LV-201 repone la torre, el caudal sube y la velocidad sale del rango. El S2 debe dar el caudal máximo de llenado o decir que solo se llena en la puesta en marcha.
4. **Dosificación del S5.** El FT-109 del S1 mide todo el caudal de la L-101-B, y el FY-502 del S5 dosifica el antiincrustante con esa señal. Cuando se llena TK-201, ese agua no va a la torre y se sobredosifica. No es grave por ser intermitente, pero hay que avisar al S5 o mover la derivación.

**Resto de interconexiones del S2:**

* L-201-A y L-201-K con MX-501 (S5), L-501-C y L-502-C (S5), L-201-C y L-201-D (planta principal), y L-201-F y L-201-H a efluentes y drenaje: coinciden en DN y caudal con la lista y el P&ID.
* El documento de interconexiones cita el `P&ID_SUBSISTEMA_2` (Rev. 3) y dice que el material PVC de las inyecciones está «pendiente de recoger en la Rev. 4». Eso ya está hecho y hay que actualizarlo a la Rev. 4.
* El documento de interconexiones no tiene número de revisión. Recomendamos numerarlo igual que el resto.

## 4. Resumen de observaciones y conclusión

El S2 puede seguir adelante. Antes de la entrega final debe corregir las 4 observaciones importantes. Las menores son de forma.

| Nº | Observación | Dónde | Importancia | Estado |
| --- | --- | --- | --- | --- |
| 1 | Presión de la L-101-B: usar $3,3\text{–}3,7\text{ bar(g)}$ en el límite del S1, menos las pérdidas del trazado, no $3,5\text{ bar(g)}$ a la salida del filtro | Interconexiones S2 | Importante | Pendiente |
| 2 | L-201-I: ramal DN25 que sale de la L-101-B DN20 y sin caudal de llenado de TK-201; pasarla a DN20 o justificarla, y dar el caudal máximo o limitar el llenado a la puesta en marcha | P&ID, lista, memoria | Importante | Pendiente |
| 3 | Material de la L-502-C: «pendiente» en el P&ID y «confirmado» en interconexiones | P&ID e interconexiones | Importante | Pendiente |
| 4 | Ruta del archivo impresa en vertical en el borde del PDF | P&ID | Importante | Pendiente |
| 5 | Datos de la L-101-B: tag sin «CWR», como en el S1 (o lo cambiamos los dos), velocidad $1,78\text{ m/s}$ y diseño $6\text{ bar(g)}$ / $50\text{ }^\circ\text{C}$ | Lista e interconexiones | Menor | Pendiente |
| 6 | Avisar al S5 de que el FT-109 incluye el llenado de TK-201 en la señal al FY-502 | Interconexiones | Menor | Pendiente |
| 7 | Quitar el sufijo «-Ramal» de la etiqueta de la L-201-E | P&ID | Menor | Pendiente |
| 8 | Unificar la fecha y el texto de la Rev. 4, citar el P&ID Rev. 4 (no la Rev. 3) y numerar el documento de interconexiones | Todos | Menor | Pendiente |
| 9 | Añadir la ubicación (Tarragona) en el cajetín | P&ID | Menor | Pendiente |
| 10 | Dejar escritas tres hipótesis: altura de la balsa sobre las bombas en el NPSH, bulbo húmedo de diseño para los $27\text{ }^\circ\text{C}$ y margen de E-201 con $\text{LMTD}$ de $3\text{ K}$ | Memoria | Menor | Pendiente |

La L-101-B queda acordada así: DN20, Sch 40, $2,2\text{ m}^3/\text{h}$ normal y de diseño, $5\text{–}35\text{ }^\circ\text{C}$, origen en el colector del S1 aguas abajo de FL-101 y destino en la balsa de CT-201. Falta cerrar la presión de llegada y la derivación L-201-I. Los dos subsistemas deben recoger los mismos valores.