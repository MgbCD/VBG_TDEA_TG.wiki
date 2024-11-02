## **Documentación del API para el Histórico de Tickets de Violencia de Género**

### **Información General**
- **Nombre de la API**: Historico
- **Versión**: 1.0
- **Descripción**: API para gestionar el historial de acciones realizadas sobre los tickets relacionados con casos de violencia de género en la universidad.
- **Requiere autenticación**: Sí

### **Puntos Finales**
| Método | Endpoint                      | Descripción                                              |
|--------|-------------------------------|----------------------------------------------------------|
| POST   | /api/historico/saveHistorico  | Crea un nuevo seguimiento para un ticket (solo administradores). |
| GET    | /api/historico/getHistorico/:ticketId | Obtiene el historial de un ticket específico.          |
| DELETE | /api/historico/deleteHistoricoEntry | Elimina una entrada del histórico.                     |

### **Parámetros de Entrada**

#### Crear Histórico (POST /api/historico/saveHistorico)
**Body**:
```json
{
  "ticketId": "60e7143f50a2672b8d7f1234",
  "actionTaken": "Notificación a la víctima sobre el seguimiento del caso",
  "notes": "Se informó a la víctima sobre los próximos pasos a seguir.",
  "actionBy": "60e7143f50a2672b8d7f8888"
}
```
**Restricciones**:
- Solo los usuarios con rol de **admin** pueden crear seguimientos para un ticket.

**Ejemplo de respuesta**:
```json
{
  "historico": {
    "_id": "60e7143f50a2672b8d7f5678",
    "ticketId": "60e7143f50a2672b8d7f1234",
    "actionTaken": "Notificación a la víctima sobre el seguimiento del caso",
    "notes": "Se informó a la víctima sobre los próximos pasos a seguir.",
    "actionBy": "60e7143f50a2672b8d7f8888",
    "actionDate": "2024-10-16T06:00:00.000Z"
  }
}
```

#### Obtener Histórico por Ticket ID (GET /api/historico/getHistorico/:ticketId)
**Ejemplo de Solicitud**:
```http
GET /api/historico/getHistorico/60e7143f50a2672b8d7f1234
```
**Ejemplo de respuesta**:
```json
{
  "historico": [
    {
      "_id": "60e7143f50a2672b8d7f5678",
      "ticketId": "60e7143f50a2672b8d7f1234",
      "actionTaken": "Notificación a la víctima sobre el seguimiento del caso",
      "notes": "Se informó a la víctima sobre los próximos pasos a seguir.",
      "actionBy": "60e7143f50a2672b8d7f8888",
      "actionDate": "2024-10-16T06:00:00.000Z"
    }
  ]
}
```

#### Eliminar Entrada del Histórico (DELETE /api/historico/deleteHistoricoEntry)
**Body**:
```json
{
  "historicoId": "60e7143f50a2672b8d7f5678"
}
```
**Ejemplo de respuesta**:
```json
{
  "message": "Entrada de histórico eliminada",
  "deletedHistoricoEntry": {
    "_id": "60e7143f50a2672b8d7f5678"
  }
}
```

### **Consideraciones Adicionales**
- **Autenticación**: Todos los endpoints requieren un token JWT válido en el header `Authorization`.
- **Restricciones de Modificación**:
  - Solo los usuarios con rol de **admin** pueden crear seguimientos para un ticket.
  
### **Errores Comunes**
- **401**: Token inválido o expirado.
- **403**: Solo los administradores pueden crear entradas en el histórico.
- **404**: Entrada histórica o ticket no encontrado.
- **400**: Faltan campos requeridos.