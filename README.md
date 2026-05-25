# Microdocs Gateway

## 📌 Rol del proyecto
Spring Cloud Gateway que actúa como **punto de entrada único** del sistema Microdocs.

Su función es:
- Enrutar requests HTTP hacia microservicios
- Desacoplar el frontend de la arquitectura interna
- Centralizar el acceso a los servicios

---

## 🌐 Arquitectura

Frontend → Gateway (8080) → Microservicios

- usuarios-service (8084)
- legajos-service (8083)
- casilleros-service (8082)

---

## ⚙️ Puerto

- Gateway: `http://localhost:8080`

---

## 🚦 Rutas actuales

### Usuarios / Auth
- `/api/auth/**` → usuarios-service
- `/api/usuarios/**` → usuarios-service

### Legajos
- `/api/legajos/**` → legajos-service

### Casilleros
- `/api/casilleros/**` → casilleros-service

---

## 🔐 Seguridad

- JWT permanece en usuarios-service
- Gateway NO valida tokens (solo routing)
- Roles y autenticación siguen centralizados en microservicio usuarios

---

## 📁 Configuración

Archivo principal:
