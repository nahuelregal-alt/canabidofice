# Credenciales de Desarrollo

## Usuarios de Prueba

### Administrador
- **Email:** admin@canabidofice.com
- **Contraseña:** admin123
- **Rol:** Administrador
- **Permisos:** Todos los permisos del sistema

### RRHH
- **Email:** rrhh@canabidofice.com
- **Contraseña:** rrhh123
- **Rol:** RRHH
- **Permisos:** 
  - Gestión de empleados
  - Licencias y fichadas
  - Consultas Renaper
  - Reportes

### Contador
- **Email:** contador@canabidofice.com
- **Contraseña:** contador123
- **Rol:** Contador
- **Permisos:**
  - Visualización de empleados
  - Liquidación de sueldos
  - Reportes financieros

### Usuario Básico
- **Email:** usuario@canabidofice.com
- **Contraseña:** usuario123
- **Rol:** Usuario
- **Permisos:**
  - Visualización de empleados
  - Visualización de sueldos
  - Reportes básicos

## Notas Importantes

⚠️ **Estas credenciales son solo para desarrollo. NO usar en producción.**

Para producción, asegúrate de:
1. Cambiar todas las contraseñas por defecto
2. Implementar políticas de contraseñas seguras
3. Configurar autenticación de dos factores (2FA)
4. Usar variables de entorno para credenciales sensibles

## Configuración de Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# API Base URL
VITE_API_BASE_URL=http://localhost:3000/api

# Opcional: Configuración de autenticación
VITE_AUTH_TIMEOUT=3600
VITE_REFRESH_TOKEN_ENABLED=true
```

## Primer Acceso

1. Ejecuta el servidor de desarrollo: `npm run dev`
2. Navega a `http://localhost:3000`
3. Usa cualquiera de las credenciales de arriba para iniciar sesión
4. El sistema redirigirá automáticamente al módulo de empleados

## Reseteo de Contraseña

Si necesitas resetear una contraseña en desarrollo, puedes usar la funcionalidad de "Recuperar Contraseña" o contactar al administrador del sistema.

