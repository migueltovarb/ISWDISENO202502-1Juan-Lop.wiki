##  Requerimientos Funcionales (RF)

### RF01 - Registro de Usuarios con Roles
El sistema debe permitir que los nuevos usuarios se registren especificando su rol (Administrador o Empleado) mediante correo electrónico y contraseña.

### RF02 - Autenticación Diferenciada por Rol
El sistema debe autenticar usuarios y redirigirlos a dashboards diferentes según su rol: dashboard de proyectos para administradores y dashboard de tareas para empleados.

### RF03 - Creación de Proyectos por Administrador
El sistema debe permitir exclusivamente a los administradores crear proyectos especificando nombre, descripción, fecha de inicio y fecha estimada de finalización.

### RF04 - Visualización de Proyectos
El sistema debe permitir a los administradores visualizar la lista completa de proyectos creados con información básica (nombre, fechas, estado, número de tareas) y búsqueda por nombre.

### RF05 - Dashboard de Proyecto
El sistema debe mostrar a los administradores un dashboard por proyecto con todas las tareas agrupadas por estado, lista de empleados involucrados, métricas de progreso y tareas próximas a vencer.

### RF06 - Creación de Tareas dentro de Proyectos
El sistema debe permitir a los administradores crear tareas dentro de un proyecto específico, especificando título, descripción, prioridad (alta, media, baja) y fecha de entrega.

### RF07 - Asignación de Tareas a Empleados
El sistema debe permitir a los administradores asignar tareas a cualquier empleado del sistema, notificándoles automáticamente.

### RF08 - Reasignación de Tareas
El sistema debe permitir a los administradores reasignar tareas de un empleado a otro, registrando el historial y notificando a ambos empleados.

### RF09 - Modificación de Fechas de Entrega
El sistema debe permitir a los administradores modificar las fechas de entrega de las tareas y notificar automáticamente a los empleados asignados.

### RF10 - Visualización de Tareas por Empleado
El sistema debe mostrar a cada empleado sus tareas asignadas organizadas por proyecto, con filtros por proyecto y estado.

### RF11 - Actualización de Estado de Tareas por Empleado
El sistema debe permitir que los empleados actualicen el estado de sus tareas asignadas (pendiente, en progreso, completada, bloqueada), requiriendo comentario obligatorio para estado bloqueada.

### RF12 - Sistema de Notificaciones Diferenciadas
El sistema debe enviar notificaciones en tiempo real diferenciadas por rol: administradores reciben notificaciones de cambios de estado y bloqueos; empleados reciben notificaciones de asignaciones, reasignaciones y vencimientos.

### RF13 - Generación de Reportes de Productividad
El sistema debe permitir a los administradores generar reportes de productividad por proyecto, por empleado o generales, mostrando métricas de tareas completadas, en progreso, pendientes y porcentaje de cumplimiento.

### RF14 - Exportación de Reportes
El sistema debe permitir a los administradores exportar los reportes generados en formatos PDF y Excel.

### RF15 - Control de Acceso Basado en Roles
El sistema debe restringir las funcionalidades según el rol: solo administradores pueden crear proyectos, crear tareas, asignar y reasignar; solo empleados pueden actualizar el estado de sus tareas asignadas.