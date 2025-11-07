## 🔒 Requerimientos No Funcionales (RN)

### RN01 - Tiempo de Respuesta
El sistema debe responder a las solicitudes del usuario en menos de 3 segundos para operaciones normales (crear proyecto, crear tarea, asignar tarea, actualizar estado) y menos de 8 segundos para la generación de reportes y dashboards de proyecto.

### RN02 - Disponibilidad
El sistema debe estar disponible al menos el 95% del tiempo durante horarios de uso (8:00 AM - 10:00 PM).

### RN03 - Seguridad de Contraseñas
El sistema debe almacenar las contraseñas encriptadas usando algoritmos seguros (bcrypt) y requerir contraseñas de mínimo 6 caracteres.

### RN04 - Seguridad de Control de Acceso por Roles
El sistema debe validar el rol del usuario en cada petición del lado del servidor para prevenir accesos no autorizados a funcionalidades restringidas (creación de proyectos, asignación de tareas, etc.).

### RN05 - Capacidad de Usuarios, Proyectos y Tareas
El sistema debe soportar al menos 50 usuarios concurrentes (10 administradores y 40 empleados), 20 proyectos activos simultáneos y 500 tareas distribuidas entre proyectos sin degradación del rendimiento.

### RN06 - Compatibilidad de Navegadores
El sistema debe funcionar correctamente en Chrome, Firefox y Edge en sus versiones más recientes.

### RN07 - Diseño Responsivo
La interfaz debe ser visualizable y funcional en dispositivos móviles, tablets y computadoras de escritorio con resoluciones desde 360px de ancho.

### RN08 - Usabilidad
La interfaz debe ser intuitiva: los administradores deben poder crear un proyecto con su primera tarea y asignarla en menos de 5 minutos; los empleados deben poder actualizar el estado de una tarea en menos de 1 minuto.

### RN09 - Notificaciones en Tiempo Real
Las notificaciones deben entregarse a los usuarios en menos de 5 segundos desde que ocurre el evento (asignación, cambio de estado, bloqueo), sin necesidad de recargar la página.

### RN10 - Respaldo de Datos
El sistema debe contar con un mecanismo de respaldo automático de la base de datos al menos una vez por semana, manteniendo copias de los últimos 7 días.

### RN11 - Escalabilidad
El sistema debe poder gestionar hasta 50 proyectos con un promedio de 10 tareas cada uno (500 tareas totales) y 100 usuarios sin problemas de rendimiento significativos.

### RN12 - Auditoría de Acciones Críticas
El sistema debe registrar todas las acciones críticas (creación de proyectos, creación de tareas, asignaciones, reasignaciones, cambios de estado, modificaciones de fecha) con timestamp, usuario, rol y proyecto asociado para trazabilidad completa.