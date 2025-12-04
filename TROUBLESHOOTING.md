# Solución de Problemas

## El sistema no inicia

### 1. Verificar que las dependencias estén instaladas
```bash
npm install
```

### 2. Verificar que no haya errores de sintaxis
```bash
npm run lint
```

### 3. Limpiar caché y reinstalar
```bash
rm -rf node_modules package-lock.json
npm install
```

## Error: "Cannot find module" o imports no funcionan

1. Verifica que todos los archivos estén en las rutas correctas
2. Asegúrate de que los imports usen rutas relativas correctas
3. Reinicia el servidor de desarrollo

## El login no funciona

### Modo Desarrollo (sin backend)
El sistema está configurado para usar datos mock automáticamente si el backend no está disponible.

**Credenciales de prueba:**
- Email: `admin@canabidofice.com`
- Contraseña: `admin123`

### Si quieres usar el backend real:
1. Crea un archivo `.env` en la raíz del proyecto:
```env
VITE_API_BASE_URL=http://localhost:3000/api
VITE_USE_MOCK_DATA=false
```

2. Asegúrate de que el backend esté corriendo en el puerto configurado

## Error de conexión con el backend

Si ves errores de conexión:
1. Verifica que el backend esté corriendo
2. Verifica la URL en `.env` o `src/core/config.js`
3. El sistema automáticamente usará datos mock en desarrollo si el backend no está disponible

## Problemas con las rutas

Si las rutas no funcionan:
1. Verifica que `App.jsx` tenga todas las rutas configuradas
2. Asegúrate de que `react-router-dom` esté instalado
3. Verifica que las rutas en `src/core/routes.js` coincidan con las usadas en `App.jsx`

## Error en la consola del navegador

1. Abre las herramientas de desarrollador (F12)
2. Revisa la pestaña "Console" para ver errores específicos
3. Revisa la pestaña "Network" para ver si hay problemas con las peticiones

## El sidebar no se muestra

1. Verifica que `AdminLayout.jsx` esté importando correctamente `Sidebar`
2. Revisa los estilos en `src/index.css`
3. Verifica que el estado `sidebarOpen` se esté manejando correctamente

## Los estilos no se aplican

1. Verifica que `src/index.css` esté importado en `main.jsx`
2. Asegúrate de que las clases CSS coincidan con las usadas en los componentes
3. Revisa que no haya conflictos de CSS

## Solución rápida

Si nada funciona, intenta:

```bash
# 1. Limpiar todo
rm -rf node_modules dist .vite

# 2. Reinstalar
npm install

# 3. Iniciar en modo limpio
npm run dev
```

## Contacto

Si el problema persiste, revisa:
- Los logs de la consola del navegador
- Los logs del terminal donde corre `npm run dev`
- El archivo `package.json` para verificar las versiones de las dependencias

