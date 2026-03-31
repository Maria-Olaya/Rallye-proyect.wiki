
## 1. Caso de Negocio

### 1.1 Finanzas

#### Presupuesto Pre-Operación

| Rubro | Unidad | Costo Unitario | Cantidad | Subtotal |
|------|--------|---------------|----------|----------|
| Personal | | | | |
| Equipos | | | | |
| Licencias | | | | |
| Activos Digitales | | | | |
| Transporte | | | | |
| Propiedad Intelectual | | | | |
| Publicidad | | | | |
| TOTAL | | | | |

---

#### Presupuesto de Operación

##### Costos Fijos

| Rubro | Valor mensual |
|------|--------------|
| | |
| | |

##### Costos Variables

| Rubro | Valor por unidad |
|------|-----------------|
| | |
| | |

---

## 1.2 Riesgos

### Inventario de Riesgos

| Código | Riesgo | Descripción |
|-------|--------|------------|
| R1 | Error en cálculo de disponibilidad de citas | Fallo en la lógica de generación de slots (citas_por_dia / generar_citas) que permita sobreasignación de citas o bloqueo de horarios válidos |
| R2 | Condiciones de carrera en agendamiento | Múltiples usuarios reservando el mismo slot simultáneamente pueden generar duplicación de citas o inconsistencias |
| R3 | Fallo en envío de correos | Problemas en SMTP o API de correo que impiden enviar confirmaciones o radicados, afectando la trazabilidad del servicio |
| R4 | Inconsistencia en generación de radicados | Errores en la generación de identificadores únicos que causen duplicados o pérdida de trazabilidad |
| R5 | Fallo en autenticación con JWT | Configuración incorrecta de tokens que permita accesos no autorizados o expiración incorrecta de sesiones |
| R6 | Exposición de datos sensibles | Manejo inadecuado de datos personales (clientes) que puede generar vulnerabilidades de seguridad |
| R7 | Desincronización entre frontend y backend | Cambios en endpoints o contratos que rompan la comunicación entre cliente web y API |
| R8 | Dependencia de servicios externos | Fallas en servicios como Google Maps o proveedor de correo que afecten funcionalidades clave |
| R9 | Bajo rendimiento en consultas | Consultas no optimizadas (agenda, catálogo, estadísticas) que generen tiempos de respuesta altos |
| R10 | Manejo inadecuado de errores | Excepciones no controladas en backend que generen caídas o respuestas incorrectas al usuario |
| R11 | Error en cancelación de citas | Validación incorrecta de la restricción de tiempo (1 día antes) que permita cancelaciones inválidas |
| R12 | Fallo en integridad de datos | Problemas en la base de datos que afecten relaciones entre citas, clientes y diagnósticos |
| R13 | Saturación del sistema | Incremento de usuarios concurrentes que degrade el rendimiento del sistema |
| R14 | Configuración incorrecta de entornos | Diferencias entre desarrollo y producción que generen errores inesperados |
| R15 | Baja trazabilidad de eventos | Falta de logs estructurados que dificulten detectar errores en producción |

### Matriz Probabilidad vs Impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|------------------------|-------------|---------|----------|--------|---------------|
| Muy probable           |             |         |          | R2, R3 | R1, R5        |
| Posible                |             |         | R9       | R4, R12| R6            |
| Poco probable          |             | R10     | R11      | R13    | R8, R14       |
| Raro                   |             |         | R15      |        |               |

### Matriz RACI

| Actividad           | PO | SM | TL | Stakeholders |
|--------------------|----|----|----|--------------|
| Identificar riesgos | R  | A  | C  | I            |
| Analizar riesgos    | C  | R  | A  | I            |
| Mitigar riesgos     | C  | A  | R  | I            |

*R = Responsable, A = Accountable, C = Consulted, I = Informed*

### Estrategias de Mitigación

| Riesgo | Estrategia | Responsable |
|--------|-----------|-------------|
| R1 | Validar lógica con pruebas unitarias exhaustivas sobre generación de slots | Backend |
| R2 | Implementar bloqueo transaccional o control de concurrencia en base de datos | Backend |
| R3 | Implementar reintentos y logs en envío de correos | Backend |
| R4 | Uso de UUID para generación de radicados | Backend |
| R5 | Configurar expiración segura de JWT y validaciones en cada request | Tech Lead |
| R9 | Optimización de consultas e índices en base de datos | Backend |
| R15 | Implementar logging estructurado y monitoreo básico | Todo el equipo |

---

## 2. Pruebas de Usabilidad

### Tareas
- Verificar claridad de las tareas
- Validar que representen objetivos reales

### Hipótesis y Preguntas
- Definir hipótesis
- Formular preguntas de investigación
- Definir métricas (tiempo, éxito, errores, satisfacción)

---

## 3. Pruebas Automáticas

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| | | |
| | | |

### Reglas
- Cada funcionalidad debe tener:
  - 1 prueba happy path
  - 1 prueba alternativa

---


