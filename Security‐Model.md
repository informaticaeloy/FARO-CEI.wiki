# Modelo de seguridad

FARO-CEI está diseñado con un enfoque defensivo y de mínima superficie de ataque.

---

## 🔑 Autenticación

- Usuario administrador único
- Contraseñas almacenadas con:
  - PBKDF2 (werkzeug.security)
- Cambio obligatorio si se detectan credenciales por defecto

---

## 🛡️ Protección contra ataques

- Detección de fuerza bruta
- Bloqueo temporal
- Registro de intentos fallidos
- Auditoría de accesos

---

## 📋 Auditoría

- Login exitoso
- Login fallido
- Bloqueos
- Eventos críticos

Persistencia ligera y revisable.
