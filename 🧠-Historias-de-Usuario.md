## 🧠 Historias de Usuario 

A continuación se presentan las principales **historias de usuario** del sistema de espacios compartidos, describiendo qué necesitan los usuarios y cómo se espera que funcione cada funcionalidad.

---

### 1. Registro e Inicio de Sesión
**Como** usuario  
**Quiero** poder registrarme y acceder con mi cuenta  
**Para** poder reservar espacios y gestionar mis reservas de forma segura.

**Criterios de aceptación:**
- El sistema permite registrarse con correo electrónico y contraseña.  
- Se envía un correo de confirmación para validar la cuenta.  
- El usuario puede iniciar sesión con credenciales válidas.  
- Se implementa recuperación de contraseña.  

---

### 2. Visualización de Disponibilidad
**Como** usuario  
**Quiero** ver la disponibilidad de los espacios en un calendario  
**Para** poder elegir un horario libre y evitar conflictos.

**Criterios de aceptación:**
- El calendario muestra todos los espacios disponibles por día y hora.  
- Los horarios ocupados aparecen claramente marcados.  
- Se actualiza en tiempo real al realizar nuevas reservas.  

---

### 3. Reserva de Espacios
**Como** usuario  
**Quiero** poder reservar un espacio fácilmente  
**Para** asegurar mi turno sin conflictos con otros usuarios.

**Criterios de aceptación:**
- El usuario puede seleccionar fecha, hora y espacio disponible.  
- El sistema confirma la reserva inmediatamente.  
- Se permite modificar o cancelar reservas antes del inicio del turno.  
- El sistema previene reservas duplicadas o sobrecupo.  

---

### 4. Roles y Permisos
**Como** administrador o supervisor  
**Quiero** tener permisos especiales para gestionar los espacios y usuarios  
**Para** garantizar el buen uso de los recursos compartidos.

**Criterios de aceptación:**
- Los administradores pueden agregar, modificar o eliminar espacios.  
- Los supervisores pueden aprobar o rechazar reservas si aplica.  
- Los usuarios comunes solo pueden crear, modificar o cancelar sus propias reservas.  

---

### 5. Notificaciones y Alertas
**Como** usuario  
**Quiero** recibir notificaciones sobre mis reservas  
**Para** no olvidar mis turnos o cambios realizados por el sistema.

**Criterios de aceptación:**
- El sistema envía notificaciones al confirmar, modificar o cancelar reservas.  
- Las alertas se muestran en tiempo real dentro de la plataforma o por correo electrónico.  
- Se puede configurar recibir recordatorios antes del turno.  

---

### 6. Reportes y Estadísticas
**Como** administrador  
**Quiero** obtener reportes de uso de los espacios  
**Para** analizar la ocupación y optimizar la disponibilidad.

**Criterios de aceptación:**
- Se generan reportes semanales/mensuales de ocupación por espacio.  
- Se visualizan estadísticas de usuarios más activos y turnos más solicitados.  
- Los reportes pueden exportarse en formato PDF o CSV.  

---

> 📄 Esta sección sigue el estándar **IEEE 830** de requerimientos funcionales, y se actualizará conforme se avance en el desarrollo del proyecto.
