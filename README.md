# ProyectoSistemaBarber-a
Sistema para una Barbería
Descripción del problema
Las peluquerías y barberías suelen llevar el control de clientes, citas, servicios y pagos de manera manual o con herramientas poco integradas (agenda en papel, hojas de cálculo, etc.). Esto genera dificultades como:
- Doble reserva de horarios.
- Pérdida de datos de clientes o servicios realizados.
- Falta de control de ingresos y gastos.
- Dificultad para generar reportes financieros y de gestión.
Un sistema web permitiría centralizar la información, automatizar reservas y gestionar la facturación de forma más eficiente.
Objetivo del sistema
Desarrollar un sistema web para la gestión integral de una peluquería, con dos roles principales (barbero y cliente). El sistema permitirá registrar clientes, administrar agendas, gestionar servicios y reservas, controlar caja y facturación, y generar reportes de ingresos, facilitando la organización y mejorando la atención al cliente.
Funcionalidades clave
Rol Cliente
Registrarse y gestionar su perfil.
Consultar catálogo de servicios y precios.
Reservar turnos en base a la disponibilidad de barberos.
Recibir confirmaciones y recordatorios de citas.
Consultar su historial de servicios.
Acceder a comprobantes de pago.
Rol Barbero
Gestionar su agenda de citas.
Confirmar o rechazar reservas.
Visualizar la información del cliente y el servicio solicitado.
Registrar servicios realizados.
Consultar su historial de atenciones.
Ver notificaciones de clientes que quieran reservar un turno
Ver reportes de ingresos diarios, semanales y mensuales
División de trabajo con módulos y cabecera-detalle
Módulo de Agenda / Reserva/ clientes
Cabecera: datos del barbero/estilista (nombre, especialidad), datos del cliente (nombre, teléfono, correo).
Detalle: citas asignadas (cliente, servicio, fecha y hora).
Módulo de Servicios/productos
Cabecera: categoría de servicio y producto
Detalle: lista de servicios y productos con precios 
Módulo de Caja y Facturación
Cabecera: datos de la factura (número, cliente, fecha).
Detalle: lista de servicios facturados con su precio y forma de pago.
Módulo de Reportes
Cabecera: tipo de reporte (ingresos, servicios, personal).
Detalle: datos filtrados según rango de fechas o categoría.
