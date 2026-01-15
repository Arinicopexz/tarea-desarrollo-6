# Respuestas: Migración de LocalStorage a Cookies

## Conceptuales

### 1. ¿Qué vulnerabilidades previenen las cookies HTTP-only? (Analogía)
Las cookies configuradas como `HttpOnly` previenen el robo de sesiones mediante ataques **XSS (Cross-Site Scripting)**. A diferencia del `localStorage`, que permite a cualquier script leer los datos almacenados, una cookie `HttpOnly` es invisible para el JavaScript del navegador.

**Analogía:**
* **LocalStorage:** Es como dejar la llave de tu casa pegada con cinta en la ventana. Cualquiera que pase (o un ladrón) puede verla, hacer una copia y entrar cuando quiera.
* **Cookie HTTP-only:** Es como guardar la llave en una caja fuerte blindada y dársela a un guardia de seguridad. Cuando quieres entrar, le pides al guardia que abra la puerta. Tú nunca tocas ni ves la llave directamente, por lo que nadie te la puede quitar de las manos.

### 2. Importancia de `sameSite: 'strict'` y ataques CSRF
Este atributo es fundamental para prevenir el **CSRF (Cross-Site Request Forgery)**.
* **¿Qué es CSRF? (Analogía):** Imagina que un estafador te envía una carta con un sobre pre-pagado dirigido a tu banco solicitando una transferencia a su cuenta. Tú, distraído, la envías al correo. Como el banco ve que la carta viene de tu buzón (tu navegador con sesión activa), procesa la transferencia.
* **Prevención:** Con `SameSite: 'strict'`, el navegador verifica el origen. Si la petición (la carta) no se origina estrictamente desde tu propia página web, el navegador se niega a incluir la cookie, bloqueando el intento de estafa.

### 3. Escenarios donde NO usar cookies
No se recomienda usar cookies en **Apps móviles nativas** o en comunicaciones **Servidor a Servidor (Microservicios)**.
* **Por qué:** Las cookies son un mecanismo nativo de los navegadores web. En entornos móviles o de backend puro, gestionar cookies es complejo y poco natural; es más estándar y sencillo enviar el token explícitamente en los encabezados (`Authorization: Bearer...`).

---

## Técnicas

### 4. Olvidar `credentials: 'include'` en el fetch
Si olvidas esta configuración, el navegador **no enviará la cookie** en la petición al servidor, aunque la cookie exista.
* **Comportamiento:** Al intentar acceder a una ruta privada, recibirás un error `401 Unauthorized`, ya que el servidor recibirá la petición "desnuda", sin la credencial de sesión.

### 5. Configuración de CORS con `credentials: true`
Es necesario debido a la **Política del Mismo Origen (Same-Origin Policy)**. Por seguridad, los navegadores bloquean el intercambio de credenciales (cookies) entre dominios diferentes (ej: de `localhost:3000` a `localhost:4000`) a menos que el backend autorice explícitamente recibir credenciales de ese origen específico.

### 6. Separación de Frontend y Backend en dominios diferentes
Si el front está en un dominio (ej: `miweb.com`) y el back en otro (ej: `api.com`), las cookies se consideran **de terceros**.
* **Problema:** Navegadores modernos (como Chrome o Safari) bloquean las cookies de terceros por privacidad.
* **Solución:** Usar subdominios (front: `app.miweb.com`, back: `api.miweb.com`) para que la cookie sea considerada "First-party" (propia) y sea aceptada.

---

## Casos Prácticos

### 7. Implementando "Recordarme"
* **MaxAge:** Aumentaría el tiempo de vida de la cookie drásticamente, por ejemplo a 30 días (`30 días * 24h * 60m * 60s * 1000ms`).
* **Seguridad:** No usaría el token de acceso principal para esto. Usaría un **Refresh Token** específico guardado en la cookie segura. Si el usuario intenta acceder a datos críticos (como cambiar contraseña), solicitaría credenciales nuevamente para confirmar identidad.

### 8. Manejo de expiración de token (UX)
* **Experiencia de Usuario:** Evitar errores genéricos. Mostrar un mensaje amigable o un modal: *"Tu sesión ha expirado, por favor ingresa nuevamente"*.
* **Redirección:** Al redirigir al login, guardaría la URL actual en los parámetros (ej: `/login?returnUrl=/perfil/ventas`). Una vez que el usuario se loguea, el sistema lee ese parámetro y lo devuelve exactamente a donde estaba trabajando.

---

## Debugging

### 9. Error: "Cannot set headers after they are sent"
* **Causa:** Estás intentando establecer la cookie (`res.cookie`) cuando el servidor ya ha enviado una respuesta al cliente (probablemente un `res.json` o `res.send` anterior).
* **Orden correcto:** Primero debes configurar la cookie y, al final, enviar la respuesta.
    ```javascript
    res.cookie('jwt', token, { ... }); // 1. Configurar cookie
    res.json({ mensaje: 'Exito' });    // 2. Enviar respuesta
    ```

### 10. Las cookies no se guardan en el navegador
Posibles causas y verificaciones:
1.  **Falta `credentials: 'include'`:** Revisar el código del frontend (`fetch`).
2.  **Flag `secure: true` en localhost:** Si `secure` está en `true`, el navegador exige HTTPS. En desarrollo (`http://localhost`), la cookie será rechazada.
3.  **Desajuste de Dominios:** El backend está intentando fijar la cookie en un dominio que no coincide con el del navegador. Revisar la propiedad `domain` en las opciones de la cookie.

---

## Arquitectura

### 11. Comparación: LocalStorage vs Cookies

| Criterio | LocalStorage | Cookies (HttpOnly) |
| :--- | :--- | :--- |
| **Capacidad** | ~5MB (Grande) | ~4KB (Muy limitado) |
| **Seguridad (XSS)** | Vulnerable (Accesible por JS) | Seguro (Inaccesible por JS) |
| **Mecanismo de Envío** | Manual (Header Authorization) | Automático en cada petición |
| **Vulnerabilidad Principal** | XSS (Robo de token) | CSRF (Falsificación de petición) |
| **Expiración** | Manual (Persiste hasta borrar) | Automática (Configurable) |

* **Caso para LocalStorage:** Guardar preferencias de interfaz (ej: Tema Oscuro/Claro). *Razón:* No es información sensible y necesitamos acceso inmediato con JS para renderizar la UI.
* **Caso para Cookies:** Guardar el JWT de sesión. *Razón:* Es información crítica de seguridad que debe estar oculta para evitar robos de identidad.

### 12. Estrategia de Migración (Producción)
**Estrategia:** Soporte Dual (Transición gradual).

1.  **Backend (Híbrido):** Actualizar el middleware de autenticación para que busque el token en dos lugares: primero en la `Cookie`, y si no existe, en el `Header Authorization`.
2.  **Frontend (Despliegue):** Lanzar la nueva versión que usa cookies. Durante un tiempo, el backend aceptará a los usuarios que aún tengan la versión antigua en caché (que usa headers) sin interrumpir su servicio.
3.  **Limpieza:** Una vez estabilizado el cambio, eliminar la lógica de lectura de Headers en el backend.

**Rollback:**
Si las cookies fallan masivamente en producción (ej: incompatibilidad detectada en Safari), revertimos el cambio solo en el **Frontend** para que vuelva a enviar el token en el Header. Como el backend (paso 1) sigue aceptando Headers, el servicio se restaura inmediatamente sin caída del sistema.