# Pendientes: Migración a Cookies

## Actualizaciones del Backend
- [x] Instalar cookie-parser en el backend
- [x] Actualizar server.js: agregar middleware cookie-parser y configurar CORS con credentials
- [x] Actualizar routes/auth.js: establecer cookies httpOnly en registro y login, agregar endpoint de logout, actualizar authenticateToken para leer desde cookies, mover middleware a auth.js

## Actualizaciones del Frontend
- [x] Actualizar authService.js: eliminar uso de localStorage, agregar credentials: 'include' a las llamadas fetch, implementar logout del lado del servidor
- [x] Actualizar AuthContext.jsx: verificar autenticación vía servidor al cargar, hacer logout asíncrono
- [x] Actualizar Navbar.jsx: hacer handleLogout asíncrono

## Documentación
- [x] Crear respuestas.md con las respuestas a las 12 preguntas con mis propias palabras

## Pruebas
- [ ] Probar flujo completo de autenticación: registro, login, logout, recargar página
- [ ] Verificar que las cookies se establecen correctamente en las DevTools del navegador