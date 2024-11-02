### Información General
**Nombre de la API:** Dashboard  
**Versión:** 1.0  
**Descripción:** API para gestionar y obtener estadísticas del dashboard.  
**Requiere autenticación:** Sí  

### Puntos Finales
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET    | /api/dashboard/dashboard-stats | Obtiene estadísticas del dashboard. |

#### Parámetros de Entrada
**Obtener Estadísticas del Dashboard (GET /api/dashboard/dashboard-stats)**
- **Parámetros de consulta:**
  - `startDate` (string, requerido): Fecha de inicio en formato ISO.
  - `endDate` (string, requerido): Fecha de fin en formato ISO.

- **Ejemplo de Solicitud:**
```
GET /api/dashboard/dashboard-stats?startDate=2024-01-01T00:00:00.000Z&endDate=2024-12-31T23:59:59.999Z
```
- **Ejemplo de respuesta:**
```json
{
  "ticketStats": [
    {
      "year": 2024,
      "month": 1,
      "status": "Creado",
      "count": 10
    },
    {
      "year": 2024,
      "month": 1,
      "status": "En proceso",
      "count": 5
    }
  ],
  "userStats": 50
}
```

#### Consideraciones Adicionales
- **Autenticación:** Todos los endpoints requieren un token JWT válido en el header Authorization

.

#### Errores Comunes
- **401:** Token inválido o expirado.
- **400:** Faltan campos requeridos o formato incorrecto.