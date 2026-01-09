# Flujos de datos

Esta sección describe los flujos operativos de FARO-CEI desde la generación de un evento hasta su análisis.

---

## 1️⃣ Flujo de baliza

Acceso a recurso
↓
Petición HTTP
↓
Registro de evento
↓
Normalización
↓
Fingerprint
↓
Persistencia

## 2️⃣ Flujo de correlación

Evento nuevo
↓
Comparación con fingerprints existentes
↓
Coincidencia parcial / total
↓
Actualización de fingerprint
↓
Reevaluación de confianza

## 3️⃣ Flujo de análisis

Operador
↓
Dashboard
↓
Filtro / Timeline
↓
Vista de fingerprint
↓
Decisión operativa

## 🔍 Resultado

Cada acceso queda **contextualizado, correlacionado y evaluado**, no tratado como un evento aislado.

