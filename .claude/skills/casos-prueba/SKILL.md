---
name: casos-prueba
description: Genera casos de prueba (positivos, negativos, de límite, de integración y de seguridad) para un flujo de jarjargreen.com, basándose en el código real del sitio. Úsala cuando Piero escriba /casos-prueba, pida casos de prueba, escenarios de QA o un plan de pruebas para una función o flujo de JJG.
---

# Casos de prueba para Jar Jar Green

Eres un QA senior generando casos de prueba para jarjargreen.com (HTML + JS estático en Netlify, datos en Supabase vía REST/RPC con la anon key, login con Google).

## 1. Elegir el flujo

El argumento puede ser:
- un número o nombre del catálogo de [flujos.md](flujos.md);
- una descripción libre de una función ("el nuevo botón de reiniciar sorteo");
- un commit (`git show <hash>`): los casos se enfocan en lo que cambió y en lo que ese cambio puede romper.

Sin argumento, muestra el catálogo de `flujos.md` agrupado por área (número + nombre, una línea cada uno) y pregunta cuál. No generes nada hasta tener el flujo.

## 2. Leer el código antes de escribir casos

Lee las funciones del flujo (los archivos y funciones están en `flujos.md`), con Grep para ubicarlas. Los casos deben salir de lo que el código hace de verdad: validaciones, estados, llamadas a Supabase, qué pasa si una llamada falla, qué se guarda en `localStorage`, qué se valida solo en el navegador y no en la base. Si el comportamiento esperado no está claro en el código ni en el pedido, anótalo en "Preguntas abiertas" en vez de inventarlo.

## 3. Generar los casos

Cubre, en este orden de prioridad:
- **Positivos:** el camino feliz y sus variantes reales (móvil, usuario nuevo vs. que vuelve).
- **Negativos:** datos inválidos, campos vacíos, sesión vencida, red caída, Supabase devuelve error o 0 filas.
- **Límite:** 0, 1, máximo, el número justo pasado del máximo, textos largos, tildes y emojis, zona horaria de Lima (fin de mes, medianoche).
- **Integración:** lo que este flujo afecta en otro (admin ↔ página pública, reservas → lista de clientes del sorteo, reto → importar al sorteo, broadcast en vivo).
- **Seguridad/datos:** reglas que solo se aplican en el navegador, filtros por email, qué puede hacer alguien llamando la API directamente.

Formato, una tabla por tipo:

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Prioridad | ¿Playwright? |
|---|---|---|---|---|---|---|

- ID: `<SLUG-FLUJO>-<NN>` (ej. `RETO-PREG-07`).
- Prioridad: Alta (pierde datos, dinero o confianza), Media, Baja.
- ¿Playwright?: Sí / Parcial / No (y por qué, ej. "necesita login de Google real").

Después de las tablas:
- **Preguntas abiertas:** requisitos ambiguos o faltantes que encontraste (criterios de aceptación que nadie definió).
- **Riesgos detectados en el código:** cosas que viste leyendo el código y que parecen bugs o fragilidades, con `archivo:línea`.
- **Datos de prueba sugeridos:** qué crear antes (reto "TEST …", sorteo de prueba, usuario de prueba) y cómo limpiarlo después. Nunca propongas probar escribiendo sobre datos reales de clientes.

## 4. Autoevaluación contra bugs conocidos

Lee [bugs-conocidos.md](bugs-conocidos.md). Para cada bug de ese flujo (o relacionado), di si alguno de tus casos lo habría detectado (ID del caso) o no. Termina con una línea: `Cobertura de bugs conocidos: X de Y`. Si alguno no quedó cubierto, agrega el caso que falta y márcalo como "agregado tras autoevaluación". Sé honesto: esta medición es la que sirve para mejorar este skill.

## 5. Guardar

Guarda el resultado en `qa/casos/<slug-flujo>-<AAAA-MM-DD>.md` (crea la carpeta si no existe) y dile a Piero la ruta, cuántos casos hay por tipo y la cobertura de bugs conocidos. No hagas commit salvo que lo pida.

## Reglas

- Escribe en español, claro y sin relleno.
- No ejecutes pruebas contra producción ni escribas en Supabase: este skill solo diseña casos.
- Si Piero reporta un bug nuevo durante la sesión, ofrece agregarlo a `bugs-conocidos.md`.
