## **Documentación del API para el Registro de Denunciados de Violencia de Género**

### **Información General**
- **Nombre de la API**: DenouncedRegister
- **Versión**: 1.0
- **Descripción**: API para gestionar los registros de denunciados en los casos de violencia de género en la universidad.
- **Requiere autenticación**: Sí

### **Puntos Finales**
| Método | Endpoint                           | Descripción                                             |
|--------|------------------------------------|---------------------------------------------------------|
| POST   | /api/denouncedRegister/saveDenouncedRegister | Crea un nuevo registro de denunciado (solo administradores). |
| GET    | /api/denouncedRegister/getDenouncedRegister/:ticketId | Obtiene el registro de un denunciado por ticket específico. |
| PUT    | /api/denouncedRegister/updateDenouncedRegister | Actualiza un registro de denunciado.                   |
| GET    | /api/denouncedRegister/listDenouncedRegisters | Lista todos los registros de denunciados.              |
| DELETE | /api/denouncedRegister/deleteDenouncedRegister | Elimina un registro de denunciado.                     |

### **Parámetros de Entrada**

#### Crear Registro de Denunciado (POST /api/denouncedRegister/saveDenouncedRegister)
**Body**:
```json
{
  "ticketId": "60e7143f50a2672b8d7f1234",
  "denouncedName": "Juan Pérez",
  "denouncedId": "12345678",
  "denouncedPhone": "555-1234",
  "denouncedEmail": "juan.perez@example.com",
  "relationshipWithVictim": "Expareja",
  "additionalInfo": "Se sospecha de violencia psicológica.",
  "createdBy": "60e7143f50a2672b8d7f8888"
}
```
**Restricciones**:
- Solo los usuarios con rol de **admin** pueden crear registros de denunciados.

**Ejemplo de respuesta**:
```json
{
  "denouncedRegister": {
    "_id": "60e7143f50a2672b8d7f5678",
    "ticketId": "60e7143f50a2672b8d7f1234",
    "denouncedName": "Juan Pérez",
    "denouncedId": "12345678",
    "denouncedPhone": "555-1234",
    "denouncedEmail": "juan.perez@example.com",
    "relationshipWithVictim": "Expareja",
    "additionalInfo": "Se sospecha de violencia psicológica.",
    "createdAt": "2024-10-16T06:00:00.000Z",
    "createdBy": "60e7143f50a2672b8d7f8888"
  }
}
```

#### Obtener Registro de Denunciado por Ticket ID (GET /api/denouncedRegister/getDenouncedRegister/:ticketId)
**Ejemplo de Solicitud**:
```http
GET /api/denouncedRegister/getDenouncedRegister/60e7143f50a2672b8d7f1234
```
**Ejemplo de respuesta**:
```json
{
  "denouncedRegister": {
    "_id": "60e7143f50a2672b8d7f5678",
    "ticketId": "60e7143f50a2672b8d7f1234",
    "denouncedName": "Juan Pérez",
    "denouncedId": "12345678",
    "denouncedPhone": "555-1234",
    "denouncedEmail": "juan.perez@example.com",
    "relationshipWithVictim": "Expareja",
    "additionalInfo": "Se sospecha de violencia psicológica.",
    "createdAt": "2024-10-16T06:00:00.000Z",
    "createdBy": "60e7143f50a2672b8d7f8888"
  }
}
```

#### Actualizar Registro de Denunciado (PUT /api/denouncedRegister/updateDenouncedRegister)
**Body**:
```json
{
  "ticketId": "60e7143f50a2672b8d7f1234",
  "denouncedData": {
    "denouncedPhone": "555-5678",
    "additionalInfo": "Se sospecha de violencia física."
  }
}
```
**Ejemplo de respuesta**:
```json
{
  "denouncedRegister": {
    "_id": "60e7143f50a2672b8d7f5678",
    "ticketId": "60e7143f50a2672b8d7f1234",
    "denouncedName": "Juan Pérez",
    "denouncedId": "12345678",
    "denouncedPhone": "555-5678",
    "denouncedEmail": "juan.perez@example.com",
    "relationshipWithVictim": "Expareja",
    "additionalInfo": "Se sospecha de violencia física.",
    "createdAt": "2024-10-16T06:00:00.000Z",
    "createdBy": "60e7143f50a2672b8d7f8888"
  }
}
```

#### Listar Registros de Denunciados (GET /api/denouncedRegister/listDenouncedRegisters)
**Ejemplo de Solicitud**:
```http
GET /api/denouncedRegister/listDenouncedRegisters?filter={"ticketId":"66f9e5dabedde5696501cd02"}&pagination={"skip":0,"limit":10}
```
**Ejemplo de respuesta**:
```json
{
  "denouncedRegisters": [
    {
      "_id": "60e7143f50a2672b8d7f5678",
      "ticketId": "60e7143f50a2672b8d7f1234",
      "denouncedName": "Juan Pérez",
      "denouncedId": "12345678",
      "denouncedPhone": "555-5678",
      "denouncedEmail": "juan.perez@example.com",
      "relationshipWithVictim": "Expareja",
      "additionalInfo": "Se sospecha de violencia física.",
      "createdAt": "2024-10-16T06:00:00.000Z",
      "createdBy": "60e7143f50a2672b8d7f8888"
    }
  ]
}
```

#### Eliminar Registro de Denunciado (DELETE /api/denouncedRegister/deleteDenouncedRegister)
**Body**:
```json
{
  "ticketId": "60e7143f50a2672b8d7f1234"
}
```
**Ejemplo de respuesta**:
```json
{
  "message": "Registro eliminado",
  "deletedDenouncedRegister": {
    "_id": "60e7143f50a2672b8d7f5678"
  }
}
```

### **Consideraciones Adicionales**
- **Autenticación**: Todos los endpoints requieren un token JWT válido en el header `Authorization`.
- **Restricciones de Modificación**:
  - Solo los usuarios con rol de **admin** pueden crear, actualizar o eliminar registros de denunciados.

### **Errores Comunes**
- **401**: Token inválido o expirado.
- **403**: Solo los administradores pueden crear o modificar registros de denunciados.
- **404**: Registro de denunciado o ticket no encontrado.
- **400**: Faltan campos requeridos.