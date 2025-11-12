# Escenarios de Calidad
## Sistema de Gestión de Proyectos y Tareas

---

## EC01 - Tiempo de Carga del Dashboard
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC01|
|**Atributo de Calidad**|Rendimiento (Performance)|
|**Escenario**|Un administrador inicia sesión en el sistema durante horario laboral para revisar el estado de sus proyectos|
|**Estímulo**|El administrador ingresa credenciales válidas y hace clic en "Iniciar Sesión"|
|**Fuente del Estímulo**|Usuario con rol Administrador desde navegador web|
|**Entorno**|Sistema con carga normal (20 usuarios concurrentes), base de datos con 50 proyectos y 300 tareas|
|**Artefacto**|Módulo de autenticación, dashboard de proyectos y base de datos|
|**Respuesta**|El sistema valida credenciales, carga los proyectos del administrador y muestra el dashboard completo|
|**Medida de Respuesta**|• El dashboard se carga completamente en **menos de 3 segundos**<br>• Todos los proyectos se muestran con sus métricas actualizadas<br>• Los gráficos de progreso se renderizan correctamente<br>• No se presentan errores de carga<br>• La sesión se establece correctamente por 30 minutos|

---

## EC02 - Tiempo de Creación de Tareas
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC02|
|**Atributo de Calidad**|Rendimiento (Performance)|
|**Escenario**|Un administrador necesita crear una nueva tarea urgente dentro de un proyecto existente|
|**Estímulo**|El administrador completa el formulario de creación de tarea (título, descripción, prioridad "Alta", fecha) y hace clic en "Crear Tarea"|
|**Fuente del Estímulo**|Usuario con rol Administrador desde el dashboard de proyecto|
|**Entorno**|Sistema con carga media (15 usuarios activos), proyecto con 25 tareas existentes|
|**Artefacto**|Módulo de gestión de tareas, validación de formularios y base de datos|
|**Respuesta**|El sistema valida los datos, guarda la tarea en la base de datos con estado "PENDIENTE" y actualiza el dashboard|
|**Medida de Respuesta**|• La tarea se crea y aparece en el dashboard en **menos de 2 segundos**<br>• Todos los campos se guardan correctamente<br>• La tarea aparece con estado "PENDIENTE" y "Sin asignar"<br>• El contador de tareas del proyecto se actualiza<br>• Se muestra mensaje de confirmación exitosa|

---

## EC03 - Tiempo de Generación de Reportes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC03|
|**Atributo de Calidad**|Rendimiento (Performance)|
|**Escenario**|Un administrador solicita generar un reporte de productividad mensual para evaluar el desempeño del equipo|
|**Estímulo**|El administrador selecciona "Reporte General", período "Mensual", y hace clic en "Generar Reporte"|
|**Fuente del Estímulo**|Usuario con rol Administrador desde módulo de reportes|
|**Entorno**|Sistema con datos de 3 proyectos activos, 8 empleados y 200 tareas del mes actual|
|**Artefacto**|Módulo de reportes, motor de análisis de datos y base de datos|
|**Respuesta**|El sistema consulta la base de datos, procesa métricas de productividad y genera el reporte visual con gráficos|
|**Medida de Respuesta**|• El reporte se genera y visualiza en **menos de 5 segundos**<br>• Muestra correctamente: total de tareas, completadas, en progreso y pendientes<br>• El porcentaje de cumplimiento se calcula correctamente<br>• Los gráficos de barras y circulares se renderizan sin errores<br>• Las opciones de exportación (PDF/Excel) están disponibles|

---

## EC04 - Autenticación Diferenciada por Rol
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC04|
|**Atributo de Calidad**|Funcionalidad y Seguridad|
|**Escenario**|Un administrador y un empleado inician sesión en el sistema simultáneamente con sus credenciales válidas|
|**Estímulo**|Ambos usuarios ingresan su correo y contraseña correctamente y hacen clic en "Iniciar Sesión"|
|**Fuente del Estímulo**|Dos usuarios desde la página de login en diferentes sesiones|
|**Entorno**|Sistema en operación normal, navegadores web actualizados (Chrome/Firefox)|
|**Artefacto**|Módulo de autenticación, sistema de control de acceso basado en roles|
|**Respuesta**|El sistema valida las credenciales, identifica el rol de cada usuario y redirige al dashboard correspondiente|
|**Medida de Respuesta**|• El **administrador** es redirigido al **Dashboard de Proyectos** con opciones de creación y gestión<br>• El **empleado** es redirigido al **Dashboard de Mis Tareas** con solo sus tareas asignadas<br>• Cada usuario ve únicamente las funcionalidades permitidas para su rol<br>• El proceso completo (login + redirección) toma menos de 2 segundos<br>• No se muestran opciones de administrador al empleado ni viceversa|

---

## EC05 - Seguridad de Contraseñas
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC05|
|**Atributo de Calidad**|Seguridad (Security)|
|**Escenario**|Nuevos usuarios intentan registrarse en el sistema con diferentes tipos de contraseñas|
|**Estímulo**|Los usuarios ingresan contraseñas de diferente fortaleza: "123", "abc123", "Pass123!" en el formulario de registro|
|**Fuente del Estímulo**|Usuarios no autenticados desde la página de registro|
|**Entorno**|Conexión HTTPS, navegador web actualizado, primera vez registrándose|
|**Artefacto**|Módulo de registro, sistema de validación de contraseñas y almacenamiento seguro en BD|
|**Respuesta**|El sistema valida la fortaleza de las contraseñas y solo acepta aquellas que cumplan los requisitos mínimos|
|**Medida de Respuesta**|• El sistema **rechaza** contraseñas con menos de 6 caracteres mostrando mensaje claro<br>• Las contraseñas válidas se almacenan **encriptadas** usando bcrypt o SHA-256<br>• **Nunca** se almacena la contraseña en texto plano en la base de datos<br>• La validación ocurre en tiempo real mientras el usuario escribe<br>• Se muestra indicador visual de fortaleza (débil/media/fuerte)|

---

## EC06 - Control de Acceso Basado en Roles
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC06|
|**Atributo de Calidad**|Seguridad (Security)|
|**Escenario**|Un empleado intenta acceder directamente a funcionalidades exclusivas de administrador manipulando la URL|
|**Estímulo**|El empleado autenticado cambia manualmente la URL del navegador a "/admin/crear-proyecto" o "/admin/reportes"|
|**Fuente del Estímulo**|Usuario con rol Empleado intentando acceso no autorizado|
|**Entorno**|Sistema en operación normal, usuario autenticado como Empleado|
|**Artefacto**|Sistema de autorización, middleware de seguridad y control de acceso|
|**Respuesta**|El sistema valida el rol del usuario en el servidor antes de procesar cualquier petición|
|**Medida de Respuesta**|• El sistema **rechaza** el acceso y retorna error 403 (Forbidden)<br>• El empleado es redirigido automáticamente a su dashboard con mensaje de "Acceso Denegado"<br>• El intento se registra en los logs de auditoría con fecha, hora y usuario<br>• La validación ocurre en el **backend/servidor**, no solo en el frontend<br>• **100%** de intentos de acceso no autorizado son bloqueados|

---

## EC07 - Disponibilidad del Sistema
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC07|
|**Atributo de Calidad**|Disponibilidad (Availability)|
|**Escenario**|El sistema debe estar operativo durante un mes completo de uso regular por parte de administradores y empleados|
|**Estímulo**|Múltiples usuarios intentan acceder al sistema en diferentes horarios durante 30 días consecutivos|
|**Fuente del Estímulo**|Usuarios (administradores y empleados) durante horario laboral (8:00 AM - 6:00 PM)|
|**Entorno**|Operación normal, servidor con mantenimiento programado los domingos de 2:00 AM a 4:00 AM|
|**Artefacto**|Infraestructura completa (servidor web, servidor de aplicaciones, base de datos)|
|**Respuesta**|El sistema responde a las solicitudes de acceso y permite a los usuarios realizar sus operaciones|
|**Medida de Respuesta**|• El sistema está disponible **al menos el 95%** del tiempo durante el mes<br>• Las ventanas de mantenimiento no exceden 2 horas semanales<br>• Los usuarios pueden acceder sin interrupciones durante horario laboral<br>• No hay caídas inesperadas mayores a 30 minutos<br>• Las interrupciones planificadas se notifican con 24 horas de anticipación|

---

## EC08 - Usuarios Concurrentes
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC08|
|**Atributo de Calidad**|Rendimiento (Performance)|
|**Escenario**|Durante el inicio de la jornada laboral, múltiples usuarios acceden simultáneamente al sistema|
|**Estímulo**|20 usuarios (5 administradores y 15 empleados) inician sesión entre las 8:00 AM y 8:15 AM y realizan operaciones normales|
|**Fuente del Estímulo**|Múltiples usuarios desde diferentes ubicaciones y dispositivos|
|**Entorno**|Horario pico de acceso, red estable, servidor en operación normal|
|**Artefacto**|Servidor de aplicaciones, pool de conexiones a base de datos y sistema completo|
|**Respuesta**|El sistema procesa todas las solicitudes de login y operaciones de los usuarios concurrentes|
|**Medida de Respuesta**|• El sistema soporta **hasta 20 usuarios concurrentes** sin errores<br>• Todas las operaciones se completan en los tiempos esperados (< 3 segundos)<br>• No hay degradación significativa del rendimiento (< 30%)<br>• No se presentan errores de timeout o conexión<br>• La tasa de error es menor al 2%|

---

## EC09 - Compatibilidad de Navegadores
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC09|
|**Atributo de Calidad**|Compatibilidad (Compatibility)|
|**Escenario**|Usuarios acceden al sistema desde los navegadores web más populares para realizar operaciones cotidianas|
|**Estímulo**|Los usuarios inician sesión, crean tareas, actualizan estados y visualizan reportes desde Chrome, Firefox y Edge|
|**Fuente del Estímulo**|Usuarios en diferentes sistemas operativos (Windows 10/11, macOS)|
|**Entorno**|Navegadores actualizados a versiones recientes, conexión estable a internet|
|**Artefacto**|Interfaz web completa del sistema (HTML, CSS, JavaScript)|
|**Respuesta**|La aplicación se renderiza y ejecuta correctamente en todos los navegadores probados|
|**Medida de Respuesta**|• Todas las funcionalidades operan correctamente en **Chrome, Firefox y Edge**<br>• Los formularios de creación/edición funcionan idénticamente en todos<br>• Las notificaciones en tiempo real se muestran correctamente<br>• Los dashboards se visualizan sin distorsiones de diseño<br>• No se presentan errores de JavaScript específicos de navegador<br>• La experiencia de usuario es consistente en los 3 navegadores|

---

## EC10 - Diseño Responsivo en Dispositivos
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC10|
|**Atributo de Calidad**|Usabilidad (Usability)|
|**Escenario**|Empleados en trabajo remoto o en movimiento acceden al sistema desde dispositivos móviles para consultar y actualizar tareas|
|**Estímulo**|Empleados inician sesión y actualizan el estado de tareas desde smartphone (375px de ancho) y tablet (768px de ancho)|
|**Fuente del Estímulo**|Empleados trabajando remotamente con dispositivos móviles Android/iOS|
|**Entorno**|Conexión móvil estable (WiFi o 4G), dispositivos con pantallas táctiles|
|**Artefacto**|Interfaz web responsiva del sistema (frontend adaptativo)|
|**Respuesta**|La aplicación se adapta automáticamente al tamaño de pantalla del dispositivo|
|**Medida de Respuesta**|• La interfaz se adapta correctamente a resoluciones desde **360px de ancho** (móvil)<br>• Todos los elementos (botones, menús, formularios) son accesibles y funcionales<br>• Los textos son legibles sin necesidad de hacer zoom<br>• Los botones táctiles tienen tamaño mínimo de 44px x 44px<br>• El dashboard se reorganiza en vista vertical para móviles<br>• La navegación es intuitiva en pantallas táctiles|

---

## EC11 - Usabilidad para Usuarios Nuevos
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC11|
|**Atributo de Calidad**|Usabilidad (Usability)|
|**Escenario**|Usuarios nuevos sin capacitación previa usan el sistema por primera vez para realizar tareas básicas|
|**Estímulo**|Un administrador nuevo intenta crear y asignar su primera tarea; un empleado nuevo intenta actualizar el estado de una tarea|
|**Fuente del Estímulo**|Usuarios en su primer acceso al sistema, sin tutorial ni documentación|
|**Entorno**|Primera sesión, sin ayuda externa ni capacitación formal|
|**Artefacto**|Interfaz de usuario completa (dashboards, formularios, navegación, mensajes)|
|**Respuesta**|Los usuarios navegan intuitivamente por el sistema y completan las tareas objetivo|
|**Medida de Respuesta**|• El **administrador** logra crear y asignar una tarea en **menos de 3 minutos**<br>• El **empleado** logra actualizar el estado de una tarea en **menos de 1 minuto**<br>• No requieren consultar documentación ni ayuda externa<br>• La interfaz proporciona retroalimentación visual clara en cada paso<br>• Los mensajes de error son comprensibles y sugieren correcciones<br>• No se requieren más de 3 clics para operaciones comunes|

---

## EC12 - Notificaciones en Tiempo Real
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC12|
|**Atributo de Calidad**|Rendimiento y Funcionalidad|
|**Escenario**|Un administrador asigna una tarea a un empleado que está conectado; luego el empleado marca la tarea como "Bloqueada"|
|**Estímulo**|Administrador asigna tarea; después, empleado cambia estado a "Bloqueada" con comentario obligatorio|
|**Fuente del Estímulo**|Usuarios autenticados realizando operaciones de forma secuencial|
|**Entorno**|Ambos usuarios conectados simultáneamente al sistema, red estable|
|**Artefacto**|Sistema de notificaciones en tiempo real (WebSockets, polling o similar)|
|**Respuesta**|El sistema envía notificaciones instantáneas a los usuarios correspondientes sin recargar página|
|**Medida de Respuesta**|• El **empleado** recibe la notificación de asignación en **menos de 5 segundos**<br>• El **administrador** recibe la notificación de bloqueo en **menos de 5 segundos**<br>• Las notificaciones aparecen sin necesidad de refrescar el navegador<br>• El contador de notificaciones (campana 🔔) se actualiza automáticamente<br>• Las notificaciones incluyen enlace directo a la tarea correspondiente<br>• Se pueden marcar como leídas|

---

## EC13 - Manejo de Errores y Validaciones
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC13|
|**Atributo de Calidad**|Usabilidad y Confiabilidad|
|**Escenario**|Usuarios intentan realizar operaciones con datos inválidos o incompletos|
|**Estímulo**|Administrador intenta crear tarea con fecha de entrega anterior a hoy; empleado intenta actualizar estado sin comentario obligatorio|
|**Fuente del Estímulo**|Usuarios cometiendo errores comunes de entrada de datos|
|**Entorno**|Uso normal del sistema, formularios de creación/edición|
|**Artefacto**|Sistema de validación frontend y backend, mensajes de error|
|**Respuesta**|El sistema detecta los errores, previene la operación inválida y muestra mensajes claros|
|**Medida de Respuesta**|• **100%** de validaciones muestran mensaje de error claro y específico<br>• Los mensajes indican exactamente qué campo tiene el error<br>• Se sugieren correcciones al usuario (ej: "La fecha debe ser posterior a hoy")<br>• Las validaciones ocurren en tiempo real mientras el usuario escribe<br>• Los campos con error se resaltan visualmente<br>• No se permite enviar formularios con datos inválidos|

---

## EC14 - Auditoría y Trazabilidad
|Atributo|Descripción|
|--------|-----------|
|**Identificador**|EC14|
|**Atributo de Calidad**|Seguridad y Trazabilidad|
|**Escenario**|Durante una jornada laboral, múltiples usuarios realizan operaciones críticas que deben quedar registradas|
|**Estímulo**|Un administrador crea 3 tareas, asigna 5 tareas y reasigna 2; tres empleados actualizan el estado de 8 tareas|
|**Fuente del Estímulo**|Múltiples usuarios con roles Administrador y Empleado|
|**Entorno**|Operación normal del sistema, múltiples usuarios activos simultáneamente|
|**Artefacto**|Sistema de logs, auditoría de base de datos e historial de cambios|
|**Respuesta**|El sistema registra automáticamente todas las acciones críticas en un log estructurado|
|**Medida de Respuesta**|• Se registra **cada acción crítica** con: usuario, rol, fecha/hora, tipo de acción y detalles<br>• Los logs incluyen: creación de tareas, asignaciones, reasignaciones, cambios de estado, modificaciones de fecha<br>• Los registros son **inmutables** (no se pueden modificar o borrar)<br>• Un administrador puede consultar el historial completo de cualquier tarea<br>• Los logs se almacenan de forma estructurada en la base de datos<br>• Se mantiene el historial por al menos **3 meses**|

---
