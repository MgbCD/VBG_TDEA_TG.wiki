### Información General
**Nombre de la API:** TicketAction  
**Versión:** 1.0  
**Descripción:** API para gestionar las acciones sobre los tickets.  
**Requiere autenticación:** Sí  

### Puntos Finales
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST   | /api/ticket-action/saveTicketAction | Crea una nueva acción de ticket. |
| GET    | /api/ticket-action/getTicketActions | Lista todas las acciones de tickets. |

#### Parámetros de Entrada
**Crear Acción de Ticket (POST /api/ticket-action/saveTicketAction)**
```json
{
  "action": "Sanciones",
  "description": "Fase #10 Administrativas - Disciplinarias - Penales"
}
```
- **Ejemplo de respuesta:**
```json
{
  "ticketAction": {
    "_id": "60e7143f50a2672b8d7f5678",
    "action": "Sanciones",
    "description": "Fase #10 Administrativas - Disciplinarias - Penales",
    "createdAt": "2024-10-16T06:00:00.000Z"
  }
}
```

**Listar Acciones de Tickets (GET /api/ticket-action/getTicketActions)**
- **Ejemplo de Solicitud:**
```
GET /api/ticket-action/getTicketActions
```
- **Ejemplo de respuesta:**
```json
[
  {
    "_id": "60e7143f50a2672b8d7f5678",
    "action": "Sanciones",
    "description": "Fase #10 Administrativas - Disciplinarias - Penales"
  }
]
```

#### Consideraciones Adicionales
- **Autenticación:** Todos los endpoints requieren un token JWT válido en el header Authorization.
- **Restricciones de Modificación:** Solo los usuarios con rol adecuado pueden crear acciones de tickets.

#### Errores Comunes
- **401:** Token inválido o expirado.
- **400:** Faltan campos requeridos.