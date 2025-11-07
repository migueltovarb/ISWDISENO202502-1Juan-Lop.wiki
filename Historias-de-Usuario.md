# Historias de Usuario

## 4.1 Autenticación 

### 4.1.1 Registro de Usuario
|Identificador|HU001|
|------|------|
|Nombre|Registro de Usuario|
|Descripción|Como usuario nuevo, quiero registrarme en el sistema seleccionando mi rol (administrador o empleado), para poder acceder a la plataforma.|
|Wireframe|<img width="786" height="928" alt="image" src="https://github.com/user-attachments/assets/199ae9ce-29a2-495d-8a12-19d4c93a6bf5" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El correo electrónico debe tener un formato válido|
||4. La contraseña debe tener un mínimo de 6 caracteres|
||5. Debo seleccionar obligatoriamente mi rol: Administrador o Empleado|
||6. El sistema debe verificar que el correo no esté registrado previamente|
||7. Tras un registro exitoso, se redirige al login|

---

### 4.1.2 Inicio de Sesión
|Identificador|HU002|
|------|------|
|Nombre|Iniciar Sesión|
|Descripción|Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder al sistema según mi rol.|
|Wireframe|<img width="782" height="835" alt="image" src="https://github.com/user-attachments/assets/9ed377fd-0ee2-40ae-90e1-19ea87add802" />|
|Criterios de Aceptación|1. El campo de Correo Electrónico no puede estar vacío|
||2. El campo de Contraseña no puede estar vacío|
||3. El sistema debe validar que las credenciales sean correctas|
||4. Si soy Administrador, me redirige al dashboard de proyectos|
||5. Si soy Empleado, me redirige al dashboard de tareas|
||6. Si las credenciales son incorrectas, muestra mensaje de error|
||7. La sesión se mantiene activa por 30 minutos de inactividad|

---

## 4.2 Gestión de Proyectos - Administrador 

### 4.2.1 Crear Proyecto
|Identificador|HU003|
|------|------|
|Nombre|Crear Proyecto|
|Descripción|Como administrador, quiero crear proyectos especificando nombre, descripción y fechas, para organizar las tareas.|
|Wireframe|<img width="891" height="761" alt="image" src="https://github.com/user-attachments/assets/ce9bd580-2d85-40e5-bff4-40a44444c251" />|
|Criterios de Aceptación|1. Solo usuarios con rol Administrador pueden crear proyectos|
||2. El campo Nombre del Proyecto no puede estar vacío|
||3. El campo Fecha de Inicio no puede estar vacío|
||4. El campo Fecha Estimada de Finalización no puede estar vacío|
||5. La fecha de finalización debe ser posterior a la fecha de inicio|
||6. El campo Descripción es opcional|
||7. El proyecto se crea con estado "ACTIVO"|
||8. Tras crear, aparece en mi lista de proyectos|

---

### 4.2.2 Ver Lista de Proyectos
|Identificador|HU004|
|------|------|
|Nombre|Ver Lista de Proyectos|
|Descripción|Como administrador, quiero ver todos mis proyectos con su información básica, para gestionarlos.|
|Wireframe|<img width="649" height="810" alt="image" src="https://github.com/user-attachments/assets/22facf43-ce3b-41a1-8afd-9bfed77dc5fc" />|
|Criterios de Aceptación|1. Veo lista de todos los proyectos creados|
||2. Por cada proyecto veo: nombre, fechas, estado, número de tareas|
||3. Puedo buscar proyectos por nombre|
||4. Al hacer clic en un proyecto, veo sus detalles y tareas|

---

### 4.2.3 Ver Dashboard de Proyecto
|Identificador|HU005|
|------|------|
|Nombre|Dashboard de Proyecto|
|Descripción|Como administrador, quiero ver el estado de un proyecto con sus tareas y métricas, para evaluar el progreso.|
|Wireframe|<img width="645" height="622" alt="image" src="https://github.com/user-attachments/assets/e15b2363-3514-47ed-b001-032e5be3156e" />|
|Criterios de Aceptación|1. Veo todas las tareas del proyecto agrupadas por estado|
||2. Veo lista de empleados con tareas asignadas en este proyecto|
||3. Veo métricas: % completado, tareas por estado|
||4. Veo tareas próximas a vencer (48 horas)|
||5. Puedo filtrar tareas por empleado|
||6. Puedo crear tareas desde este dashboard|

---

## 4.3 Gestión de Tareas - Administrador 

### 4.3.1 Crear Tarea en Proyecto
|Identificador|HU006|
|------|------|
|Nombre|Crear Tarea|
|Descripción|Como administrador, quiero crear tareas dentro de un proyecto, para organizar el trabajo.|
|Wireframe|<img width="587" height="585" alt="image" src="https://github.com/user-attachments/assets/18c9e0a3-d18d-4cbf-8197-d9c0f7ded373" />|
|Criterios de Aceptación|1. Solo administradores pueden crear tareas|
||2. Debo seleccionar el proyecto al que pertenecerá|
||3. El campo Título no puede estar vacío|
||4. El campo Fecha de Entrega no puede estar vacío|
||5. La prioridad debe ser: Alta, Media o Baja|
||6. La tarea se crea con estado "PENDIENTE" y sin asignar|
||7. La tarea aparece en la lista del proyecto|

---

### 4.3.2 Asignar Tarea a Empleado
|Identificador|HU007|
|------|------|
|Nombre|Asignar Tarea|
|Descripción|Como administrador, quiero asignar tareas a empleados, para distribuir el trabajo.|
|Wireframe|<img width="517" height="653" alt="image" src="https://github.com/user-attachments/assets/3b67ffca-59f9-4652-95ec-8472b92e87d9" />|
|Criterios de Aceptación|1. Solo administradores pueden asignar tareas|
||2. Veo la lista completa de empleados del sistema|
||3. Puedo asignar a cualquier empleado|
||4. El sistema notifica al empleado asignado|
||5. La tarea aparece en el dashboard del empleado|
||6. Se registra la asignación con fecha y hora|
||7. La tarea pasa de "Sin asignar" a "Asignada"|

---

### 4.3.3 Reasignar Tarea
|Identificador|HU008|
|------|------|
|Nombre|Reasignar Tarea|
|Descripción|Como administrador, quiero reasignar tareas a otros empleados, para redistribuir la carga de trabajo.|
|Wireframe|<img width="520" height="717" alt="image" src="https://github.com/user-attachments/assets/21631e62-62cf-4778-8d6e-fc24e8d11470" />|
|Criterios de Aceptación|1. Solo administradores pueden reasignar|
||2. Veo el empleado actualmente asignado|
||3. Veo lista de empleados disponibles|
||4. Puedo agregar un motivo opcional|
||5. Ambos empleados son notificados|
||6. Se registra el historial|
||7. La tarea se mueve entre dashboards|

---

### 4.3.4 Modificar Fecha de Entrega
|Identificador|HU009|
|------|------|
|Nombre|Modificar Fecha de Entrega|
|Descripción|Como administrador, quiero modificar la fecha de entrega de una tarea, para ajustar plazos.|
|Wireframe|<img width="513" height="634" alt="image" src="https://github.com/user-attachments/assets/f9d59350-c1a4-478d-be54-717b9d74c571" />|
|Criterios de Aceptación|1. Solo administradores pueden modificar fechas|
||2. La nueva fecha no puede estar vacía|
||3. La nueva fecha no puede ser anterior a hoy|
||4. Debe solicitar confirmación|
||5. Se notifica al empleado asignado|
||6. Se registra el cambio|

---

## 4.4 Gestión de Tareas - Empleado 

### 4.4.1 Ver Mis Tareas por Proyecto
|Identificador|HU010|
|------|------|
|Nombre|Dashboard de Empleado|
|Descripción|Como empleado, quiero ver mis tareas organizadas por proyecto, para tener claridad sobre mi trabajo.|
|Wireframe|<img width="644" height="867" alt="image" src="https://github.com/user-attachments/assets/07eb52bc-7abc-4221-b266-bcb05d8830b5" />|
|Criterios de Aceptación|1. Veo mis tareas agrupadas por proyecto|
||2. Por cada proyecto veo su nombre y descripción|
||3. Veo solo tareas asignadas a mí|
||4. Puedo filtrar por proyecto|
||5. Puedo filtrar por estado|
||6. Tareas próximas a vencer se resaltan|
||7. Veo contador de tareas por estado|

---

### 4.4.2 Actualizar Estado de Tarea
|Identificador|HU011|
|------|------|
|Nombre|Actualizar Estado|
|Descripción|Como empleado, quiero actualizar el estado de mis tareas, para reflejar mi avance.|
|Wireframe|<img width="513" height="671" alt="image" src="https://github.com/user-attachments/assets/31e43f43-c1fd-4c5d-84a5-3558cf5411e1" />|
|Criterios de Aceptación|1. Solo puedo actualizar mis tareas|
||2. Estados: Pendiente, En Progreso, Completada, Bloqueada|
||3. Si marco "Bloqueada", debo agregar comentario obligatorio|
||4. El cambio se registra con fecha y hora|
||5. Se notifica al administrador|
||6. El cambio se refleja inmediatamente|

---

## 4.5 Notificaciones (2 HU)

### 4.5.1 Notificaciones para Administrador
|Identificador|HU012|
|------|------|
|Nombre|Notificaciones Admin|
|Descripción|Como administrador, quiero recibir notificaciones sobre cambios en tareas, para monitorear el progreso.|
|Wireframe|<img width="575" height="662" alt="image" src="https://github.com/user-attachments/assets/f7b9a052-5329-489b-8a0f-ca3681cf0e97" />|
|Criterios de Aceptación|1. Recibo notificación cuando cambie el estado de una tarea|
||2. Recibo notificación cuando una tarea sea bloqueada|
||3. Recibo notificación cuando se complete una tarea|
||4. Las notificaciones muestran: proyecto, tarea y empleado|
||5. Se muestran en tiempo real|
||6. Puedo marcarlas como leídas|
||7. Incluyen enlace a la tarea|

---

### 4.5.2 Notificaciones para Empleado
|Identificador|HU013|
|------|------|
|Nombre|Notificaciones Empleado|
|Descripción|Como empleado, quiero recibir notificaciones sobre mis tareas, para estar informado.|
|Wireframe|<img width="580" height="622" alt="image" src="https://github.com/user-attachments/assets/0bed2009-f3b7-41b9-a414-6cfd77a81ff3" />|
|Criterios de Aceptación|1. Recibo notificación cuando me asignen una tarea|
||2. Recibo notificación cuando me reasignen una tarea|
||3. Recibo notificación 24 horas antes del vencimiento|
||4. Recibo notificación cuando modifiquen la fecha|
||5. Las notificaciones muestran proyecto y tarea|
||6. Se muestran en tiempo real|
||7. Incluyen enlace directo a la tarea|

---

## 4.6 Reportes 

### 4.6.1 Generar Reportes de Productividad
|Identificador|HU014|
|------|------|
|Nombre|Generar Reportes|
|Descripción|Como administrador, quiero generar reportes de productividad, para evaluar el desempeño.|
|Wireframe|<img width="578" height="889" alt="image" src="https://github.com/user-attachments/assets/8e6ad718-bc50-45c7-b4ec-d69674923de7" />|
|Criterios de Aceptación|1. Solo administradores pueden generar reportes|
||2. Puedo elegir: Por Proyecto, Por Empleado, o General|
||3. Puedo seleccionar período: Semanal, Mensual, Personalizado|
||4. Muestra: tareas completadas, en progreso, pendientes|
||5. Muestra % de cumplimiento|
||6. Incluye gráficos visuales|
||7. Puedo exportar en PDF y Excel|