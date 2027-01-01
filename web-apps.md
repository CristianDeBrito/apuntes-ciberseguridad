# Aplicaciones Web — Fundamentos y ataques

Apuntes del módulo **Introduction to Web Applications** (HTB Academy). Cómo funcionan las webs por dentro y los ataques básicos de front end.

---

## Estructura de una aplicación web

**Front end vs Back end:**
- **Front end** → corre en tu **navegador** (cliente). HTML, CSS, JavaScript. Lo que ves.
- **Back end** → corre en el **servidor**. La lógica, lo que no ves.
- Flujo: haces clic → el navegador manda una **petición HTTP** → el servidor procesa → te devuelve el resultado.

**Arquitectura de 3 capas:**
1. **Presentación** → la interfaz (HTML/JS/CSS), el navegador.
2. **Aplicación** → procesa peticiones, comprueba permisos y autorización.
3. **Datos** → donde se guardan y acceden los datos (base de datos).

**Componentes del back end:**
- **Servidor back-end** → hardware + SO (Linux, Windows, contenedores).
- **Servidor web** → gestiona HTTP: **Apache, NGINX, IIS**.
- **Base de datos** → MySQL, MSSQL, Oracle, PostgreSQL (relacionales); MongoDB/NoSQL (no relacionales).
- **Frameworks** → Laravel (PHP), ASP.NET (C#), Spring (Java), Django (Python), Express (Node).

**Modelos de infraestructura** (de menos a más seguro):
1. Un servidor (todo junto) → arriesgado, "todos los huevos en una cesta".
2. Varios servidores – una BD → segmentación, más seguro.
3. Varios servidores – varias BD → el más seguro, con redundancia.
4. Serverless / microservicios.

---

## Caja blanca vs caja negra

- **Whitebox** → tienes el **código fuente** → revisión de código.
- **Blackbox** → **no** tienes el código, atacas a ciegas (lo normal en el back end).
- Truco: si la app es open source, o explotas un **LFI** (inclusión de archivos), puedes **conseguir el código** → pasar de negra a blanca.

---

## OWASP Top 10 (2021)

La lista de las 10 vulnerabilidades web más críticas:

1. **Pérdida de control de acceso** (Broken Access Control)
2. **Fallos criptográficos** (Cryptographic Failures)
3. **Inyección** (Injection) — SQLi, command injection
4. **Diseño inseguro** (Insecure Design)
5. **Configuración de seguridad incorrecta** (Security Misconfiguration)
6. **Componentes vulnerables y desactualizados**
7. **Fallos de identificación y autenticación**
8. **Fallos de integridad de software y datos**
9. **Fallos de registro y monitoreo**
10. **SSRF** (Server-Side Request Forgery)

---

## Exposición de datos sensibles (Sensitive Data Exposure)

Datos sensibles en **texto plano** en el código fuente del front end (HTML/JS), no en el back end.

**Ver el código fuente:**
- Clic derecho → Ver código fuente, o **Ctrl+U**, o con **Burp Suite**.
- `view-source:http://...`

**Qué buscar:** credenciales/hashes en comentarios, enlaces o directorios ocultos, páginas de test, parámetros de depuración, datos en el JavaScript.

Ejemplo real: un comentario olvidado
```html
<!-- TODO: remove test credentials test:test -->
```

> Una de las **primeras cosas** al evaluar una web: mirar el código fuente (Ctrl+U) buscando "blancos fáciles".

---

## Inyección de HTML (HTML Injection)

Si la web **muestra tu entrada sin limpiarla (sanitizar)**, puedes inyectar HTML y el navegador lo renderiza.

**Vulnerable:** entrada de usuario metida directa con `innerHTML`.

**Usos maliciosos:**
- **Login falso** → robar credenciales (phishing).
- **Defacement** → cambiar el aspecto de la web.

**Temporal vs permanente:**
- Solo en tu navegador → se borra al refrescar (solo te afecta a ti).
- Guardado en la BD (ej. un comentario) → lo ven **todos** los que entren.

---

## Cross-Site Scripting (XSS)

Igual que HTML injection pero inyectando **JavaScript** (hace cosas, no solo cambia el aspecto). Se ejecuta en el navegador de la víctima → robar cuenta/sesión.

**Los 3 tipos:**
- **Reflected** → la entrada se refleja tras procesarla (buscador, error). Afecta a quien abre tu enlace.
- **Stored** → se guarda en la BD y se muestra a otros (comentarios, posts). **Afecta a todos → el más peligroso.**
- **DOM XSS** → la entrada se escribe directa en el DOM por JavaScript.

**Payload clásico (robar la cookie):**
```javascript
#"><img src=/ onerror=alert(document.cookie)>
```

**Por qué importa la cookie:** es tu "pulsera de sesión". Si te la roban, entran en tu cuenta **sin tu contraseña**.

**Ataque típico:** inyectar JS que lee tu cookie → enviártela al atacante → usarla para entrar como tú.

---

## Idea clave

Muchas vulnerabilidades web **no son fallos de código, sino de diseño** (ej. falta de control de acceso / RBAC → un usuario normal llega a funciones de admin). La seguridad debe estar en **todas las fases** del desarrollo.

**La defensa contra inyecciones (HTML/XSS/SQL):** validar y **sanitizar la entrada del usuario** en front end Y back end, y usar consultas parametrizadas.

---

*Apuntes propios — módulo Introduction to Web Applications (HTB Academy).*
