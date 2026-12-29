# Catálogo de flujos de jarjargreen.com

Archivos y funciones son el punto de partida para leer el código; ubícalos con Grep.

## Tienda (index.html)

1. **Login y perfil** — Login con Google, WhatsApp guardado por usuario, perfil y avatar, recordatorio de perfil incompleto. `initAuth`, `loginGoogle`, `pedirWsp`, `guardarWsp`, `abrirModalPerfil`, `guardarPerfil`. Tabla `usuarios`.
2. **Catálogo** — Categorías y su URL, búsqueda (con tildes), orden, stock y "próximamente", carrusel y lightbox, compartir producto. `cargarItems`, `filtrarCategoria`, `buscarProducto`, `normalizarTexto`, `itemsFiltradosYOrdenados`, `stockInfoHTML`. Tabla `items`.
3. **Reserva directa** — Modal de reserva: cantidad, código de descuento, canje de puntos. `iniciarReserva`, `abrirModalReserva`, `validarCodigoDescuentoModal`, `cambiarCanje`, `confirmarReserva`. RPC `crear_reserva`, `validar_codigo_descuento`, `aplicar_codigo_descuento_reserva`, `aplicar_canje_reserva`.
4. **Carrito** — Agregar/quitar, tope por línea, nota del cliente, descuento y canje en el total, coordinar por WhatsApp. `agregarAlCarrito`, `incrementarCarrito`, `decrementarCarrito`, `carritoCapPorLinea`, `aplicarCodigoDescuentoCarrito`, `aplicarCanjeCarritoTotal`, `revertirCanjeCarrito`.
5. **Mis reservas** — Ver reservas activas, ajustar cantidad, cancelar. `cargarMisReservasActivas`, `renderHistorial`. RPC `ajustar_cantidad_reserva`, `decrementar_reserva`, `cancelar_reserva`.
6. **Modo mantenimiento** — Sitio bloqueado según `site_config.mantenimiento` (se activa desde el admin).

## Flash sale (flash-sale-en-vivo.html)

7. **Flash sale en vivo** — Cuenta regresiva, stock en vivo, carrito propio, reserva, expiración y cierre. `iniciarCountdown`, `cambiarCantidad`, `reservarCarrito`, `suscribirseAFlashVivo`. RPC `crear_reserva_flash`, `finalizar_flash_sale_si_expiro`. Vista previa: `netlify/edge-functions/flash-og.js`.

## Retos (reto.html)

8. **Reto simple (inscripción)** — Reto sin preguntas: login, nombre y WhatsApp autocompletados, una inscripción por persona. `init`, `confirmarInscripcion`. Tabla `retos_inscripciones`.
9. **Reto con preguntas (entradas)** — Tipos de pregunta, preguntas requeridas, bloqueos entre preguntas, subida de imágenes (máx. 2), historial, editar y eliminar entradas, opción "una sola entrada por persona". `renderFormularioPersonalizado`, `enviarRespuestaPersonalizada`, `calcularBloqueadas`, `subirImagenReto`, `guardarEdicionRespuestaUsuario`, `eliminarRespuestaUsuario`, `yaTieneEntrada`. Tabla `retos_respuestas`, storage `retos-fotos`.

## Feedback (feedback.html)

10. **Formulario de feedback** — Preguntas configurables y envío. `renderFormularioFeedback`, `enviarFeedback`. Tablas `feedbacks`, `feedback_respuestas`.

## Sorteos

11. **Sorteo en vivo (público)** — Link único, contador de inicio, premios con fotos, lista de participantes en vivo, giro de la ruleta, varios premios, resumen final. `sorteo-en-vivo.html`: `actualizarListaParticipantesVivo`, `girarReelEnVivo`, `mostrarVistaResumen`. Canal realtime `sorteo-vivo-<slug>`.
12. **Armar y girar el sorteo (admin)** — Pestañas Clientes del mes (según el mes del último pago), Libre (Excel/CSV/Google Sheet/texto/reto) y Sorteo con Boletos; participantes manuales; marcar y desmarcar; Sorteo Listo; girar; remover ganador y sortear el siguiente premio; historial (cargar, finalizar, reiniciar desde cero, ocultar, eliminar). `admin.html`: `cargarParticipantesClientesWeb`, `extraerMesUltimoPago`, `importarListaLibre`, `extraerParticipantesDeTexto`, `importarDesdeReto`, `agregarParticipantesManualesClientes`, `cambiarBoletosParticipante`, `sorteoListo`, `girarSorteo`, `confirmarGanadorActual`, `cargarSorteoDesdeHistorial`, `reiniciarSorteo`. Tabla `sorteos_historial`.

## Wrapped (wrapped.html)

13. **Wrapped anual** — Resumen del año del cliente: login, cálculo desde sus reservas, slides, compartir imagen, cliente sin compras. `cargarDatos`, `calcular`, `construirSlides`, `compartirImagen`, `pantallaSinCompras`.

## Admin (admin.html)

14. **Productos y stock** — Crear, editar y ocultar items, stock, categorías. Tabla `items`.
15. **Gestión de reservas** — Estados (pendiente → pagado → archivado), nota del admin con historial de cambios, desarchivar, cambio de producto. Afecta los ingresos del panel y la lista "Clientes del mes" del sorteo (`fechaDePagoReserva`, `extraerMesUltimoPago`). Tabla `reservas`.
16. **Cupones** — Códigos de descuento. Tabla `codigos_descuento`.
17. **Blacklist** — Bloqueo por WhatsApp. Tabla `blacklist_wsp`.
18. **Flash sales (admin)** — Crear la venta, asignar items y precios, activar. Tablas `flash_sales`, `flash_sale_items`.
19. **Retos (admin)** — Crear, editar, clonar, preguntas y bloqueos, una entrada por persona, ocultar, finalizar, reactivar, reiniciar desde cero, inscritos, dashboard, editar o eliminar respuestas, exportar. `guardarReto`, `clonarReto`, `borrarRespuestasReto`, `verInscritosReto`, `verDashboardReto`.
20. **Clientes** — Lista de clientes, editar nombre de clientes manuales, migrar un email antiguo. Tablas `usuarios`, `reservas`.

## Transversales

21. **Vistas previas al compartir** — Imagen y texto al compartir links en WhatsApp. `netlify/edge-functions/*-og.js`.
22. **Seguridad y permisos** — Qué se puede hacer con la anon key llamando la API directamente: reglas que solo valida el navegador, filtros por email al editar o eliminar, acciones del admin.
23. **Móvil y navegadores** — Diseño responsive, incógnito, sesión vencida, conexión lenta.
