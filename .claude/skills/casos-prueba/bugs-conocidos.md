# Bugs conocidos (para medir los casos generados)

Bugs reales que ya aparecieron en jarjargreen.com. Sirven para medir si los casos que genera el skill los habrían detectado antes de llegar a producción. Agrega cada bug nuevo aquí.

| # | Flujo | Bug | Cómo apareció | Corregido en |
|---|---|---|---|---|
| B1 | 8. Reto simple | Con una sesión nueva (incógnito), el primer paso pedía solo el WhatsApp y no mostraba el nombre autocompletado de Google; después volvía a pedir el WhatsApp vacío. | Prueba manual en incógnito | `596d6be` |
| B2 | 12. Sorteo (boletos) | Los boletos de participantes importados desde un reto se guardaban con el email como clave, pero al recargar el sorteo solo quedan los nombres; volvían a 1. | Reporte del dueño: "no se guardan los boletos" | `5e437de` |
| B3 | 12. Sorteo (boletos) | Al importar un Excel en "Sorteo Libre" y pasar a "Sorteo con Boletos", todos quedaban con 1 boleto porque en Libre no se leía la columna de boletos. | Revisión de código | `5e437de` |
| B4 | 12. Sorteo (boletos) | "Sorteo Listo" no verificaba que los boletos quedaran guardados en la base; un fallo silencioso no se notaba. | Revisión de código | `5e437de` |
| B5 | 9. Reto con preguntas | La regla "una sola entrada por persona" se valida solo en el navegador; llamando la API directamente se pueden crear más entradas. | Revisión de código (abierto) | — |
| B6 | 12. Sorteo (participantes manuales) | Si la columna `participantes_manuales` o `participantes_boletos` no existe en la base, "Generar link" y "Sorteo Listo" fallan. | Cambio de esquema sin migración | Requiere correr el SQL |
| B7 | 11 y 12. Sorteo | Los nombres de participantes y ganadores se insertaban con `innerHTML` sin escapar: un nombre con HTML (desde un Excel o un reto) ejecutaba código en el admin y en el sorteo en vivo público. | Skill `/casos-prueba` (riesgo R2, caso SORTEO-80) | `a4f3fa5` |
| B8 | 12. Sorteo y 15. Reservas | La nota del admin guarda la fecha del pago sin año: "Clientes del mes" incluía pagos del mismo mes del año anterior, y la tarjeta de ingresos "este mes" podía sumarlos. | Skill `/casos-prueba` (riesgo R1, caso SORTEO-44) | `a4f3fa5` |
| B9 | 12. Sorteo y 15. Reservas | Un "Pagado" real se ignora si está a menos de 3 líneas de un "Desarchivada" o "Producto cambiado" en la nota, aunque sea un pago anterior. La regla debía ignorar solo la re-confirmación que viene después de la corrección. | Prueba unitaria al corregir B8 | `b80c456` |
| B10 | 3. Reserva directa y 15. Reservas | La nota, el nombre y el WhatsApp del cliente se insertaban sin escapar en el admin (también dentro de los `onclick`): un cliente podía ejecutar código en la sesión del admin. Pasaba también en Clientes, Catálogo, respuestas de retos y feedback. Misma familia que B7. | Skill `/casos-prueba` (riesgo R1, caso RESERVA-80) | `ed111dd` |
| B11 | 2. Catálogo y 3. Reserva directa | Un producto en packs con stock menor que un pack mostraba "✅ 0 packs disponibles" junto al botón "Sin stock". | Skill `/casos-prueba` (riesgo R3, caso RESERVA-43) | `ed111dd` |
| B12 | 3. Reserva directa | Al reservar la última unidad y luego filtrar o buscar, la tarjeta pasaba a agotados o desaparecía, y el cliente perdía el botón "−". | Skill `/casos-prueba` (riesgo R4, caso RESERVA-42) | `ed111dd` |
| B13 | 4. Carrito | "Nota guardada" aparecía aunque la base rechazara el guardado o no modificara ninguna fila. | Skill `/casos-prueba` (riesgo R5, caso RESERVA-29) | `ed111dd` |
