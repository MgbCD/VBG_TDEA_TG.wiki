# Documentación de la API para la Gestión de Usuarios

## Información General
- **Nombre de la API**: Users
- **Versión**: 1.0
- **Descripción**: API para realizar operaciones CRUD sobre usuarios, utilizando autenticación a través de OAuth y Azure AD. Permite la verificación de inicio de sesión y la gestión de roles y programas de los usuarios.
- **Requiere autenticación**: Sí

## Puntos Finales

### 1. Usuarios
| **Método** | **Endpoint**            | **Descripción**                                   |
|------------|-------------------------|---------------------------------------------------|
| POST       | /api/user/saveUser      | Crea un nuevo usuario o actualiza uno existente.  |
| GET        | /api/user/checkFirstLogin | Verifica si es el primer inicio de sesión de un usuario. |
| POST       | /api/user/updateProgram  | Actualiza el programa asignado a un usuario.     |
| GET        | /api/user/getUser       | Obtiene información de un usuario por su correo electrónico. |
| GET        | /api/user/getRole       | Obtiene el rol de un usuario por su correo electrónico. |

---

## Flujo de Autenticación

La autenticación se realiza a través de OAuth utilizando Azure AD. Al iniciar sesión, el usuario obtiene un token JWT que se debe enviar en las solicitudes a los endpoints protegidos.

### Proceso de Inicio de Sesión
1. El usuario inicia sesión mediante Azure AD, obteniendo un `idToken`.
2. Se verifica si el usuario ya existe en la base de datos:
   - Si existe, se obtiene su rol.
   - Si no existe, se crea un nuevo usuario.
3. Se verifica si es el primer inicio de sesión del usuario y se gestiona la selección de rol o programa si es necesario.

---

## Parámetros de Entrada

### **Crear o Actualizar Usuario** (POST /api/user/saveUser)

**Body**:
- **Parámetros**:
  - `identityId` (string) - ID de identidad del usuario.
  - `email` (string) - Correo electrónico del usuario.
  - `username` (string) - Nombre de usuario.
  - `roleId` (string) - ID del rol asignado al usuario.
  - `program` (string, opcional) - Programa asignado al usuario (si es un estudiante).

**Ejemplo de Body**:
```json
{
    "identityId": "12345",
    "email": "usuario@example.com",
    "username": "UsuarioEjemplo",
    "roleId": "student",
    "program": "Programa de Ejemplo"
}
```

**Ejemplo de Respuesta** (Creación):
```json
{
    "message": "Usuario creado correctamente",
    "user": {
        "identityId": "12345",
        "email": "usuario@example.com",
        "username": "UsuarioEjemplo",
        "roleId": "student",
        "program": "Programa de Ejemplo",
        "lastLogin": "2024-10-16T12:00:00Z"
    }
}
```

**Ejemplo de Respuesta** (Actualización):
```json
{
    "message": "Usuario actualizado correctamente",
    "user": {
        "identityId": "12345",
        "email": "usuario@example.com",
        "username": "UsuarioEjemplo",
        "roleId": "student",
        "program": "Programa de Ejemplo",
        "lastLogin": "2024-10-16T12:00:00Z"
    }
}
```

---

### **Verificar Primer Inicio de Sesión** (GET /api/user/checkFirstLogin)

**Parámetro**:
- `email` (string) - Correo electrónico del usuario.

**Ejemplo de Solicitud**:
```http
GET /api/user/checkFirstLogin?email=usuario@example.com
```

**Ejemplo de Respuesta**:
```json
{
    "firstLogin": true
}
```

---

### **Actualizar Programa del Usuario** (POST /api/user/updateProgram)

**Body**:
- **Parámetros**:
  - `email` (string) - Correo electrónico del usuario.
  - `program` (string) - Nuevo programa asignado al usuario.

**Ejemplo de Body**:
```json
{
    "email": "usuario@example.com",
    "program": "Nuevo Programa"
}
```

**Ejemplo de Respuesta**:
```json
{
    "message": "Programa actualizado correctamente",
    "user": {
        "email": "usuario@example.com",
        "program": "Nuevo Programa"
    }
}
```

---

### **Obtener Usuario por Correo Electrónico** (GET /api/user/getUser)

**Parámetro**:
- `email` (string) - Correo electrónico del usuario.

**Ejemplo de Solicitud**:
```http
GET /api/user/getUser?email=usuario@example.com
```

**Ejemplo de Respuesta**:
```json
{
  "_id": "670f52219d26f4935655e0a1",
  "identityId": "bd618967-4ec1-4dc6-9ca4-b22edee242ed",
  "email": "usuario@example.com",
  "username": "UsuarioEjemplo",
  "roleId": "student",
  "program": "Ingeniería en Sistemas",
  "lastLogin": "2024-10-16T05:41:53.333Z",
  "createdAt": "2024-10-16T05:41:53.354Z",
  "updatedAt": "2024-10-16T05:42:01.405Z",
  "__v": 0
}

```

---

### **Obtener Rol del Usuario por Correo Electrónico** (GET /api/user/getRole)

**Parámetro**:
- `email` (string) - Correo electrónico del usuario.

**Ejemplo de Solicitud**:
```http
GET /api/user/getRole?email=usuario@example.com
```

**Ejemplo de Respuesta**:
```json
{
    "roleId": "student"
}
```

---

## Consideraciones Adicionales
- **Autenticación**: Todos los endpoints requieren un token JWT válido en el header `Authorization`. El token debe ser obtenido a través de Azure AD durante el proceso de inicio de sesión.

## Errores Comunes
- **400**: Faltan campos requeridos en la solicitud.
- **404**: Usuario no encontrado.
- **500**: Error interno del servidor.