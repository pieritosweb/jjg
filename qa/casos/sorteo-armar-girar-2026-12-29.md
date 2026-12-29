# Casos de prueba — 12. Armar y girar el sorteo (+ integración con 11. Sorteo en vivo)

Fecha: 2026-12-29 · Archivos: `admin.html` (pestaña Sorteos), `sorteo-en-vivo.html` · Tabla: `sorteos_historial` · Canal realtime: `sorteo-vivo-<slug>`

Convención: "admin" = pestaña Sorteos del admin; "en vivo" = `sorteo-en-vivo.html?s=<slug>` abierto en otra ventana o celular.

## Positivos

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|
| SORTEO-01 | Generar link nuevo | Admin logueado | Poner título y un premio → "Generar nuevo link" | Se crea la fila en `sorteos_historial`, el link se copia, aparece en el historial como "⚡ Activo (cargado)" | Alta | Parcial (login de admin) |
| SORTEO-02 | Clientes del mes | Reservas de prueba pagadas este mes y otras de meses anteriores | Abrir pestaña "Sorteo Clientes <Mes>" | Solo aparecen clientes con último pago en el mes actual (hora Lima), sin duplicados, ordenados alfabéticamente; el botón muestra el nombre del mes | Alta | Parcial |
| SORTEO-03 | Importar lista libre desde texto | Pestaña Libre | Pegar 5 nombres → "Importar (reemplazar)" | 5 chips marcados, contador (5), toast "5 nombre(s) importado(s)" | Media | Sí |
| SORTEO-04 | Importar Excel (.xlsx) | Archivo con columna A de nombres | Subir archivo, columna "1" → Importar | Se cargan todos los nombres de la primera hoja | Media | Sí |
| SORTEO-05 | Importar Google Sheet público | Sheet compartido "cualquiera con el link" | Pegar link → Importar | Se leen los nombres de la hoja indicada por `gid` | Baja | Parcial (depende de Google) |
| SORTEO-06 | Importar desde un reto | Reto TEST con 3 inscripciones y 2 respuestas (1 persona repetida) | Elegir reto → Importar | 4 participantes únicos (sin duplicar por email) | Media | Parcial |
| SORTEO-07 | Agregar participantes manuales | Pestaña Clientes, sorteo con link | Escribir 2 nombres → "Agregar a la lista" | Aparecen con ✍️ y ✕, marcados; quedan en `participantes_manuales` | Media | Parcial |
| SORTEO-08 | Sorteo con boletos desde Excel | Pestaña 🎟️, Excel "Nombre, Boletos" | Columna de boletos "2" → Importar | Cada chip muestra 🎟️ con su número; toast indica cuántos tienen boletos extra | Alta | Sí |
| SORTEO-09 | Sorteo Listo publica la ronda | Link generado, participantes marcados | "🎯 Sorteo Listo" | En vivo se ven título, premios y la lista de participantes marcados; toast de éxito (con boletos guardados si aplica) | Alta | Parcial |
| SORTEO-10 | Girar con un premio | ≥2 participantes, en vivo abierto | "Girar el sorteo" | La ruleta gira igual en admin y en vivo y para en el mismo nombre; confeti; `ganador_nombre` guardado | Alta | Parcial (dos ventanas) |
| SORTEO-11 | Varios premios en secuencia | 3 premios con título | Girar → "Remover X y sortear el siguiente" ×2 | El encabezado muestra cada premio; cada ganador sale de la lista (admin y en vivo); al final, resumen con los 3 ganadores | Alta | Parcial |
| SORTEO-12 | Cargar sorteo del historial | Dos sorteos en el historial | "📂 Cargar" en el no cargado | Se restauran título, premios, pestaña correcta, participantes, selección, manuales y boletos | Alta | Parcial |
| SORTEO-13 | Contador de inicio | Sorteo cargado | Poner 0 h 2 min → Sorteo Listo | En vivo muestra cuenta regresiva y luego "Esperando el sorteo" | Media | Sí (reloj simulado) |
| SORTEO-14 | Finalizar | Sorteo con ganadores | "🏁 Finalizar" | En vivo deja de mostrar la ruleta y muestra solo el resumen | Media | Parcial |
| SORTEO-15 | Reiniciar desde cero (sorteo cargado) | Sorteo finalizado con ganadores | "🧹 Reiniciar desde cero" → confirmar | Ganadores borrados, estado Activo; se mantienen título, premios, participantes y boletos; todos vuelven a quedar marcados | Alta | Parcial |
| SORTEO-16 | Probabilidad por boletos | 3 participantes: A=3, B=1, C=1 | Simular 1 000 giros (función aislada) | A gana ~60 %, B y C ~20 % cada uno (tolerancia ±5 %) | Alta | Sí (prueba unitaria de la lógica) |

## Negativos

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|
| SORTEO-20 | Girar con menos de 2 | Solo 1 marcado | Girar | Toast "Selecciona al menos 2 participantes"; no gira | Media | Sí |
| SORTEO-21 | Sorteo Listo sin link | Admin recién abierto, sin cargar ni generar | "Sorteo Listo" | Toast "Primero genera un link de sorteo"; no escribe nada | Media | Sí |
| SORTEO-22 | Importar sin datos | Pestaña Libre vacía | Importar | Toast "Pega nombres, sube un archivo, o pega un link primero" | Baja | Sí |
| SORTEO-23 | Columna inexistente | Excel de 1 columna | Columna "3" → Importar | Toast "No encontré nombres — revisa la columna" | Baja | Sí |
| SORTEO-24 | Google Sheet privado | Sheet no compartido | Pegar link → Importar | Mensaje de compartir como "cualquiera con el link" | Baja | Parcial |
| SORTEO-25 | Manual repetido | "Ana Torres" ya está por compras | Agregar "ana tórres" | No se duplica (normaliza mayúsculas y tildes); toast "ya están en la lista" | Media | Sí |
| SORTEO-26 | Supabase falla al Sorteo Listo | Simular 500 o red caída | Sorteo Listo | Toast de error; el sorteo en vivo no cambia; no muestra éxito | Alta | Sí (interceptar red) |
| SORTEO-27 | Columna nueva faltante en la base | Base sin `participantes_boletos` o `participantes_manuales` | Generar link / Sorteo Listo | Mensaje de error claro que menciona correr el SQL (no un fallo silencioso) | Alta | Sí (respuesta simulada PGRST204) |
| SORTEO-28 | Los boletos no quedan guardados | La base acepta el PATCH pero devuelve `participantes_boletos` distinto | Sorteo Listo en 🎟️ | Aviso "⚠️ … los boletos NO quedaron guardados" y detalle en consola | Alta | Sí (respuesta simulada) |
| SORTEO-29 | Link inválido o dado de baja | Slug inexistente o `activo=false` | Abrir en vivo | Mensaje de sorteo no disponible, sin errores en consola | Media | Sí |
| SORTEO-30 | Boletos fuera de rango | Pestaña 🎟️ | Escribir 0, -3, 150 y "abc" en 🎟️ | Se ajusta a 1, 1, 99 y 1 | Media | Sí |

## Límite

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|
| SORTEO-40 | Exactamente 2 participantes | 2 marcados | Girar | Gira y elige uno; la ruleta no muestra el mismo nombre pegado | Media | Sí |
| SORTEO-41 | Lista grande | 500 nombres importados | Importar → Girar | Chips sin congelar la página; giro fluido; en vivo recibe la lista | Media | Sí |
| SORTEO-42 | Un participante con más de la mitad de los boletos | A=10, B=1, C=1 | Girar | Gira sin error; se acepta que A aparezca pegado (inevitable) | Baja | Sí (unitaria) |
| SORTEO-43 | Pago a fin de mes en Lima | Reserva pagada el 31/12 a las 23:50 hora Lima | Ver Clientes del mes el 31/12 y el 1/1 | Aparece en diciembre, no en enero | Alta | Parcial |
| SORTEO-44 | Pago del mismo mes del año anterior | Reserva pagada en diciembre del año pasado, sin compras este año | Ver Clientes de diciembre de este año | **No** debería aparecer | Alta | Parcial |
| SORTEO-45 | Nombres con tildes, ñ y emojis | "Begoña Núñez 🌱" | Importar → Girar | Se ve bien en admin, ruleta y en vivo | Media | Sí |
| SORTEO-46 | Dos personas con la misma abreviatura | "Ana Torres" y "Ana Tello" | Sorteo Listo → ver en vivo → que gane una | En vivo se ven las 2 personas; al remover a la ganadora, la otra sigue en la lista | Alta | Sí |
| SORTEO-47 | Nombre de una sola palabra o muy largo | "Cher"; nombre de 60 caracteres | Girar | "Cher" sin abreviar; el largo se corta en la ruleta sin romper el diseño | Baja | Sí |
| SORTEO-48 | Encabezado del Excel | Primera fila "Nombre, Boletos" | Importar | La fila de encabezado no aparece como participante | Media | Sí |
| SORTEO-49 | Nombre con coma en CSV | Fila `"Torres, Ana",3` | Importar con boletos en columna 2 | Se importa "Torres, Ana" con 3 boletos | Media | Sí |

## Integración

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|
| SORTEO-60 | Marcar/desmarcar se refleja en vivo | En vivo abierto | Desmarcar 2 chips | En vivo desaparecen esos 2 con animación; al recargar en vivo siguen sin aparecer | Alta | Parcial |
| SORTEO-61 | Cambiar boletos se refleja en vivo | Pestaña 🎟️, en vivo abierto | Cambiar A de 1 a 3 | En vivo pasa a "A. · 3 boletos" y todos los chips muestran sus boletos | Alta | Parcial |
| SORTEO-62 | Boletos tras recargar (Excel) | Sorteo 🎟️ con boletos guardados | Recargar admin → Cargar el sorteo | Vuelve a la pestaña 🎟️ con los mismos números | Alta | Parcial |
| SORTEO-63 | Boletos tras recargar (importado desde reto) | Participantes importados desde reto (tienen email) en 🎟️, boletos asignados | Sorteo Listo → recargar → Cargar | Los boletos siguen iguales (no vuelven a 1) | Alta | Parcial |
| SORTEO-64 | Excel importado en Libre y luego pasar a Boletos | Excel con columna de boletos | Importar en 📋 Libre con columna "2" → cambiar a 🎟️ | Los chips muestran los boletos del Excel | Alta | Sí |
| SORTEO-65 | Manuales en otro navegador | Manuales agregados en la PC | Abrir admin en el celular → Cargar el sorteo | Los manuales aparecen con ✍️ | Media | Parcial |
| SORTEO-66 | Reservas → Clientes del mes | Marcar una reserva de prueba como Pagado | Volver a Sorteos | El cliente aparece en Clientes del mes; si la reserva se desarchiva, no cuenta como pago nuevo | Alta | Parcial |
| SORTEO-67 | En vivo abierto antes del Sorteo Listo | En vivo abierto con la lista vacía | Sorteo Listo | En vivo se actualiza sin recargar (broadcast) | Alta | Parcial |
| SORTEO-68 | En vivo se abre a mitad de un sorteo | Ya salieron 2 ganadores | Abrir en vivo por primera vez | Muestra la lista restante (desde `participantes_actuales`) y el estado correcto | Media | Sí |
| SORTEO-69 | Reiniciar un sorteo no cargado | Dos sorteos; reiniciar el no cargado | Reiniciar → abrir su link en vivo | Comportamiento esperado definido (hoy la lista queda vacía hasta cargar y Sorteo Listo) | Media | Parcial |
| SORTEO-70 | Sorteo Listo después de una ronda | Ronda con ganadores ya hecha | Sorteo Listo → Girar | Definir: ¿la nueva ronda conserva o borra los ganadores anteriores? (ver Preguntas abiertas) | Alta | Parcial |

## Seguridad y datos

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|
| SORTEO-80 | Nombre con HTML en el Excel | Fila `<img src=x onerror=alert(1)>` | Importar → Sorteo Listo → Girar | No se ejecuta nada en el admin ni en el sorteo en vivo; el texto se muestra literal | Alta | Sí |
| SORTEO-81 | Escribir en `sorteos_historial` sin ser admin | Solo la anon key pública | PATCH a `sorteos_historial` cambiando `ganador_nombre` o `participantes_boletos` | Debe ser rechazado por la base (RLS); nadie puede cambiar ganadores ni boletos | Alta | Sí (llamada API directa) |
| SORTEO-82 | Enviar al canal en vivo desde afuera | Anon key + slug público | Enviar un broadcast `girar` con un ganador falso al canal | El sorteo en vivo no debería mostrar un giro que no salió del admin | Alta | Parcial |
| SORTEO-83 | Leer datos de otros sorteos | Anon key | GET `sorteos_historial?select=*` | No debería exponer emails ni WhatsApp de participantes | Media | Sí |

## Preguntas abiertas

1. **"Sorteo Listo" y los ganadores anteriores:** el texto del botón dice que "quita cualquier ganador anterior de este mismo link", pero el código no borra `ganadores` (`admin.html:4099`), y al girar se vuelven a cargar desde la base (`admin.html:4929`). ¿Cuál es el comportamiento correcto?
2. **Reiniciar un sorteo no cargado:** ¿la lista del sorteo en vivo debe quedar vacía, o mostrar los participantes que tenía?
3. **Cambios a mitad de ronda:** si desmarcas a alguien después del primer giro de una ronda con varios premios, ¿debe salir de los siguientes giros? Hoy no sale, porque la lista se fija en el primer giro (`admin.html:4911`).
4. **Clientes del mes:** ¿cuenta el mes en que se pagó o el de la compra? El código usa el último "Pagado" de la nota del admin.
5. **Abreviaturas iguales:** ¿se acepta que dos personas se vean igual en el sorteo en vivo ("Ana T.")?

## Riesgos detectados en el código

- **R1 — Clientes del mes ignora el año** (`admin.html:4533`, `admin.html:4546`, `admin.html:4566`): `extraerMesUltimoPago` devuelve solo el mes, y la nota del admin no guarda el año (`[dd/mm, …]`). Una compra pagada en diciembre del año pasado entra en la lista de diciembre de este año. Lo cubre SORTEO-44.
- **R2 — Nombres con HTML se ejecutan** (`admin.html:4401`, `admin.html:5004`, `sorteo-en-vivo.html:284`, `sorteo-en-vivo.html:461`): los nombres se insertan con `innerHTML` sin escapar. Un nombre del Excel o de un reto con HTML puede ejecutar código en el admin y en el sorteo en vivo público. La lista de chips en vivo sí usa `textContent` (`sorteo-en-vivo.html:359`). Lo cubre SORTEO-80.
- **R3 — Abreviaturas iguales se fusionan en vivo** (`sorteo-en-vivo.html:347`): la lista en vivo compara por texto con un `Set`. Dos "Ana T." se ven como un solo chip, y al remover a una puede desaparecer la otra. Lo cubre SORTEO-46.
- **R4 — Nombres con coma en CSV** (`admin.html:4759`): se separa por coma sin respetar comillas. "Torres, Ana" se parte, y con columna de boletos se corre la columna. Además `sheet_to_csv` del .xlsx pone comillas en esos casos. Lo cubre SORTEO-49.
- **R5 — Texto de "Sorteo Listo" contradice el código** (`admin.html:993` vs `admin.html:4099`): ver Pregunta 1. Lo cubre SORTEO-70.
- **R6 — Permisos de la base no verificados:** el admin escribe con `ADMIN_TOKEN||SUPABASE_KEY`. Si el token falta, usa la anon key; si RLS lo permite, cualquiera podría cambiar ganadores. Lo cubre SORTEO-81.

## Datos de prueba sugeridos

- **Sorteo:** uno llamado "TEST QA <fecha>", generado desde el admin. Al terminar, eliminarlo desde el historial.
- **Reto:** uno llamado "TEST QA sorteo", con 3 inscripciones de cuentas de prueba (una repetida). Al terminar, usar "Reiniciar desde cero" del reto y eliminarlo.
- **Excel de ejemplo:** `ejemplo-sorteo-boletos.csv` (8 nombres con boletos), más uno de casos raros: encabezado, coma en el nombre, tildes, emoji, HTML, celda de boletos vacía o "abc".
- **Reservas para Clientes del mes:** hacerlas solo en una base de pruebas (un proyecto Supabase aparte). En producción, solo observar, sin crear ni marcar reservas reales.
- **Prueba unitaria:** para SORTEO-16 y SORTEO-42, extraer `mezclarBoletosSinPegados`, `boletosDe` y `extraerParticipantesDeTexto` y probarlas con Node (como ya se hizo al implementarlas).

## Autoevaluación contra bugs conocidos

| Bug | ¿Lo habría detectado? | Caso |
|---|---|---|
| B2 — boletos de participantes importados desde reto vuelven a 1 | Sí | SORTEO-63 |
| B3 — Excel en Libre → Boletos queda en 1 | Sí | SORTEO-64 |
| B4 — Sorteo Listo no verificaba el guardado de boletos | Sí | SORTEO-28, SORTEO-62 |
| B6 — columnas nuevas faltantes hacen fallar Generar link / Sorteo Listo | Sí | SORTEO-27 |

(B1 y B5 son de los flujos 8 y 9; no aplican.)

**Cobertura de bugs conocidos: 4 de 4**

**Ojo con esta medición:** estos casos se escribieron sabiendo cuáles eran los bugs, así que el 4 de 4 está inflado. La prueba real del skill es:
- correrlo en una sesión nueva, sin el historial de esta conversación;
- o correrlo en un flujo con bugs conocidos que el skill no haya visto antes.

Lo valioso de esta corrida son los riesgos nuevos R1 a R6, que nadie había reportado.
