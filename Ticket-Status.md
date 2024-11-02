### Información General
**Nombre de la API:** TicketStatus  
**Versión:** 1.0  
**Descripción:** API para gestionar los estados de los tickets.  
**Requiere autenticación:** Sí  

### Puntos Finales
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /api/ticket-status/saveTicketStatus | Crea un nuevo estado de ticket. |
| GET    | /api/ticket-status/getTicketStatus | Lista todos los estados de tickets. |

#### Parámetros de Entrada
**Crear Estado de Ticket (POST /api/ticket-status/saveTicketStatus)**
```json
{
  "status": "Archivado",
  "description": "El ticket ha sido archivado"
}
```
- **Ejemplo de respuesta:**
```json
{
  "ticketStatus": {
    "_id": "60e7143f50a2672b8d7f5678",
    "status": "Archivado",
    "description": "El ticket ha sido archivado",
    "createdAt": "2024-10-16T06:00:00.000Z"
  }
}
```

**Listar Estados de Tickets (GET /api/ticket-status/getTicketStatus)**
- **Ejemplo de Solicitud:**
```
GET /api/ticket-status/getTicketStatus
```
- **Ejemplo de respuesta:**
```json
[
  {
    "_id": "60e7143f50a2672b8d7f5678",
    "status": "Archivado",
    "description": "El ticket ha sido archivado"
  }
]
```

#### Consideraciones Adicionales
- **Autenticación:** Todos los endpoints requieren un token JWT válido en el header Authorization.
- **Restricciones de Modificación:** Solo los usuarios con rol adecuado pueden crear estados de tickets.

#### Errores Comunes
- **401:** Token inválido o expirado.
- **400:** Faltan campos requeridos.