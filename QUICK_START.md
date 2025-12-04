# Inicio Rápido

## Pasos para iniciar el proyecto

### 1. Instalar dependencias
```bash
npm install
```

### 2. Iniciar el servidor de desarrollo
```bash
npm run dev
```

El servidor se iniciará en `http://localhost:3000` (o el puerto que Vite asigne)

### 3. Acceder al sistema

Abre tu navegador en la URL que muestra Vite (generalmente `http://localhost:3000`)

### 4. Iniciar sesión

**Credenciales de desarrollo:**
- **Email:** `admin@canabidofice.com`
- **Contraseña:** `admin123`

## Modo de Desarrollo

El sistema está configurado para funcionar **sin backend** en modo desarrollo:

- ✅ Usa datos mock automáticamente si el backend no está disponible
- ✅ No necesitas configurar variables de entorno para desarrollo
- ✅ Las credenciales de prueba están en `CREDENTIALS.md`

## Si algo no funciona

1. **Verifica que las dependencias estén instaladas:**
   ```bash
   npm install
   ```

2. **Limpia el caché y reinstala:**
   ```bash
   rm -rf node_modules .vite
   npm install
   ```

3. **Revisa la consola del navegador** (F12) para ver errores

4. **Consulta `TROUBLESHOOTING.md`** para más ayuda

## Estructura de archivos importantes

- `src/App.jsx` - Configuración de rutas
- `src/core/config.js` - Configuración global
- `src/core/routes.js` - Definición de rutas
- `src/modules/auth/Login.jsx` - Página de login
- `CREDENTIALS.md` - Credenciales de desarrollo

## Próximos pasos

Una vez que el sistema esté funcionando:
1. Conecta el backend real (si lo tienes)
2. Configura las variables de entorno en `.env`
3. Personaliza los estilos en `src/index.css`
4. Agrega más funcionalidades según necesites

