## **Documentación del API para la Gestión de Tickets de Violencia de Género**

### **Información General**
- **Nombre de la API**: Tickets
- **Versión**: 1.0
- **Descripción**: API para realizar operaciones CRUD sobre tickets relacionados con casos de violencia de género en la universidad.
- **Requiere autenticación**: Sí

### **Puntos Finales**
| Método | Endpoint                      | Descripción                                           |
|--------|-------------------------------|-------------------------------------------------------|
| POST   | /api/ticket/saveTicket        | Crea un nuevo ticket de violencia de género.          |
| PUT    | /api/ticket/updateTicket      | Actualiza un ticket existente (solo si el estado es "Creado"). |
| PUT    | /api/ticket/updateTicketStatus | Cambia el estado de un ticket (solo administradores). |
| GET    | /api/ticket/my-tickets        | Obtiene todos los tickets creados por el usuario.    |
| DELETE | /api/ticket/deleteTicket | Elimina un ticket por su ID. |

### **Parámetros de Entrada**

#### Crear Ticket (POST /api/ticket/saveTicket)
**Body**:
```json
{
  "title": "Acoso en la universidad",
  "description": "He recibido mensajes amenazantes de un compañero en redes sociales."
}
```
**Ejemplo de respuesta**:
```json
{
  "ticket": {
    "_id": "123456789abcdef0123456789",
    "title": "Acoso en la universidad",
    "description": "He recibido mensajes amenazantes de un compañero en redes sociales.",
    "createdBy": "60e7143f50a2672b8d7f1234",
    "statusId": "60e7143f50a2672b8d7f5678",
    "createdAt": "2024-10-16T05:41:53.333Z",
    "updatedAt": "2024-10-16T05:41:53.333Z",
    "adminId": null,
    "filePath": null
  }
}
```

#### Actualizar Ticket (PUT /api/ticket/updateTicket)
**Body**:
```json
{
  "ticketId": "123456789abcdef0123456789",
  "title": "Acoso en la universidad - Actualizado",
  "description": "He recibido mensajes amenazantes de un compañero en redes sociales. Además, me siguió hasta la biblioteca."
}
```
**Restricciones**:
- Solo se puede actualizar si el estado del ticket es "Creado".

**Ejemplo de respuesta**:
```json
{
  "ticket": {
    "_id": "123456789abcdef0123456789",
    "title": "Acoso en la universidad - Actualizado",
    "description": "He recibido mensajes amenazantes de un compañero en redes sociales. Además, me siguió hasta la biblioteca.",
    "createdBy": "60e7143f50a2672b8d7f1234",
    "statusId": "60e7143f50a2672b8d7f5678",
    "createdAt": "2024-10-16T05:41:53.333Z",
    "updatedAt": "2024-10-16T06:00:00.000Z",
    "adminId": null,
    "filePath": null
  }
}
```

#### Cambiar Estado de Ticket (PUT /api/ticket/updateTicketStatus)
**Body**:
```json
{
  "ticketId": "123456789abcdef0123456789",
  "statusId": "60e7143f50a2672b8d7f9999"
}
```
**Restricciones**:
- Solo los usuarios con rol de admin pueden cambiar el estado del ticket.

**Ejemplo de respuesta**:
```json
{
  "ticket": {
    "_id": "123456789abcdef0123456789",
    "title": "Acoso en la universidad",
    "description": "He recibido mensajes amenazantes de un compañero en redes sociales.",
    "createdBy": "60e7143f50a2672b8d7f1234",
    "statusId": {
      "_id": "60e7143f50a2672b8d7f9999",
      "status": "Investigación en curso"
    },
    "createdAt": "2024-10-16T05:41:53.333Z",
    "updatedAt": "2024-10-16T06:00:00.000Z",
    "adminId": "60e7143f50a2672b8d7f8888",
    "filePath": null
  }
}
```

#### Obtener Tickets por Usuario (GET /api/ticket/my-tickets)
**Ejemplo de Solicitud**:
```http
GET /api/ticket/my-tickets
```
**Ejemplo de respuesta**:
```json
{
  "tickets": [
    {
      "_id": "123456789abcdef0123456789",
      "title": "Acoso en la universidad",
      "description": "He recibido mensajes amenazantes de un compañero en redes sociales.",
      "createdBy": {
        "username": "Ana López"
      },
      "statusId": {
        "status": "Creado"
      },
      "createdAt": "2024-10-16T05:41:53.333Z",
      "updatedAt": "2024-10-16T05:41:53.333Z"
    }
  ]
}
```
#### Eliminar Ticket (DELETE /api/ticket/deleteTicket)**
**Body**:
```json
{
  "ticketId": "66f9e5dabedde5696501cd02"
}
```
- **Ejemplo de respuesta:**
```json
{
  "message": "Ticket eliminado",
  "deletedTicketId": "66f9e5dabedde5696501cd02"
}
```

### **Consideraciones Adicionales**
- **Autenticación**: Todos los endpoints requieren un token JWT válido en el header `Authorization`.
- **Notificaciones**: Al crear un ticket o cambiar su estado, se envían notificaciones a los administradores y al usuario mediante Kafka.
- **Restricciones de Modificación**:
  - Solo los usuarios con rol de **admin** pueden modificar el estado de los tickets.
  - Los usuarios solo pueden actualizar un ticket si su estado es **"Creado"**; si el estado es diferente, no se permitirá la actualización ni eliminación.

### **Errores Comunes**
- **401**: Token inválido o expirado.
- **403**: 
  - Solo los administradores pueden cambiar el estado del ticket.
  - No se puede actualizar un ticket que no esté en estado "Creado".
- **404**: Usuario o ticket no encontrado.
- **400**: Faltan campos requeridos.


