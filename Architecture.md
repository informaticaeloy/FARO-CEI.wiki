# Arquitectura de FARO-CEI

FARO-CEI adopta una arquitectura **ligera, auditable y autocontenida**, sin dependencias externas críticas.

---

## 🧱 Componentes principales

- **Frontend web**
  - Dashboard
  - Centro de actividad
  - Visualización de fingerprints
  - Configuración de umbrales

- **Backend (Flask)**
  - Gestión de balizas
  - Correlación de eventos
  - Fingerprinting
  - Autenticación y control de acceso

- **Persistencia**
  - CSV (eventos, logs)
  - JSON (configuración, fingerprints)
  - Sin base de datos externa

---

## 🗺️ Diagrama lógico
[ Usuario ]
|
v
[ Baliza / Recurso ]
|
v
[ Recolección de Evento ]
|
v
[ Fingerprinting ]
|
v
[ Correlación ]
|
v
[ Evaluación de Confianza ]
|
v
[ Dashboard / Análisis ]

## 🎯 Principios de diseño

- Bajo impacto
- Fácil despliegue
- Máxima trazabilidad
- Dependencias mínimas
- Control defensivo