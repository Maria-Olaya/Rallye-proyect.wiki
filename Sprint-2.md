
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


### 1.2.1 Inventario de Riesgos

| Código | Riesgo | Descripción |
|--------|--------|------------|
| R1 | Baja disponibilidad del Product Owner | Alexandra Caro, como representante de Rallye Motor's, puede tener limitaciones de tiempo para participar en revisiones, validaciones o ceremonias del sprint, lo que podría retrasar decisiones funcionales clave |
| R2 | Error en cálculo de disponibilidad de citas | Fallo en la lógica de generación de slots (citas_por_dia / generar_citas) que permita sobreasignación de citas o bloqueo de horarios válidos |
| R3 | Condiciones de carrera en agendamiento | Múltiples usuarios reservando el mismo slot simultáneamente pueden generar duplicación de citas o inconsistencias |
| R4 | Fallo en el servicio de correo SMTP | El sistema depende del envío automático de correos para confirmaciones de citas, radicados y notificaciones de cancelación. Una falla en la configuración SMTP o en el proveedor puede interrumpir estos flujos críticos |
| R5 | Pérdida de integridad de datos en la base de datos | Durante el desarrollo iterativo con SQLite en entorno local, cambios en los modelos de Django (migraciones) pueden generar inconsistencias o pérdida de datos si no se gestionan correctamente entre ramas del repositorio |
| R6 | Deuda técnica acumulada por incumplimiento del estándar PEP 8 | Si los integrantes no aplican consistentemente el estándar de nombramiento ni ejecutan Ruff antes de hacer merge, el código acumulará inconsistencias que dificultarán la revisión y el mantenimiento en sprints posteriores |
| R7 | Baja adopción del sistema por parte del personal | Los administradores de local están habituados a gestionar citas y diagnósticos a través de WhatsApp y atención presencial. La resistencia al cambio puede limitar el uso real del sistema incluso después de su entrega |
| R8 | Alcance subestimado en las historias de usuario del Sprint 2 | El equipo puede comprometer más funcionalidades de las que es posible implementar en el tiempo disponible del sprint, generando entregas incompletas o con calidad insuficiente |
| R9 | Fallo o indisponibilidad de la API de mapas | El módulo de visualización de sedes depende de una API externa (Google Maps o Leaflet). Cambios en los términos de uso, cuotas de consumo o interrupciones del servicio pueden afectar esta funcionalidad |
| R10 | Conflictos de merge en el repositorio | Con cinco desarrolladores trabajando en paralelo sobre distintas ramas del repositorio, pueden generarse conflictos de merge complejos, especialmente en archivos compartidos como modelos, URLs y configuraciones de Django |
| R11 | Fallo en autenticación con JWT | Configuración incorrecta de tokens que permita accesos no autorizados o expiración incorrecta de sesiones |
| R12 | Exposición de datos sensibles | Manejo inadecuado de datos personales (clientes) que puede generar vulnerabilidades de seguridad |
| R13 | Desincronización entre frontend y backend | Cambios en endpoints o contratos que rompan la comunicación entre cliente web y API |
| R14 | Bajo rendimiento en consultas | Consultas no optimizadas (agenda, catálogo, estadísticas) que generen tiempos de respuesta altos |
| R15 | Manejo inadecuado de errores | Excepciones no controladas en backend que generen caídas o respuestas incorrectas al usuario |
| R16 | Error en cancelación de citas | Validación incorrecta de la restricción de tiempo (1 día antes) que permita cancelaciones inválidas |
| R17 | Fallo en integridad de datos | Problemas en la base de datos que afecten relaciones entre citas, clientes y diagnósticos |
| R18 | Saturación del sistema | Incremento de usuarios concurrentes que degrade el rendimiento del sistema |
| R19 | Configuración incorrecta de entornos | Diferencias entre desarrollo y producción que generen errores inesperados |
| R20 | Baja trazabilidad de eventos | Falta de logs estructurados que dificulten detectar errores en producción |

---

### 1.2.2 Matriz Probabilidad vs Impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|------------------------|-------------|---------|----------|--------|---------------|
| Muy probable           |             |         | R6, R8   | R2, R3 | R1, R4, R5   |
| Posible                | R10, R16    | R7      | R9, R14  | R11, R13 | R12, R17     |
| Poco probable          |             |         | R15, R19 | R18     | R20          |
| Raro                   |             |         |          |        |               |

---

### 1.2.3 Matriz RACI

| Actividad           | PO | SM | TL | Stakeholders |
|--------------------|----|----|----|--------------|
| Identificar riesgos | R  | A  | C  | I            |
| Analizar riesgos    | C  | R  | A  | I            |
| Mitigar riesgos     | C  | A  | R  | I            |

*R = Responsable, A = Accountable, C = Consulted, I = Informed*

---

### 1.2.4 Estrategias de Mitigación

| Riesgo | Estrategia | Responsable |
|--------|-----------|-------------|
| R1 | Coordinar agendas y confirmar disponibilidad antes de ceremonias importantes | PO |
| R2 | Validar lógica con pruebas unitarias exhaustivas sobre generación de slots | Backend |
| R3 | Implementar bloqueo transaccional o control de concurrencia en base de datos | Backend |
| R4 | Implementar reintentos y logs en envío de correos | Backend |
| R5 | Controlar migraciones y backups frecuentes de la base de datos | Backend |
| R6 | Revisar y aplicar PEP8 en cada merge, usar Ruff | Todo el equipo |
| R7 | Capacitación al personal y acompañamiento durante adopción | PO + Stakeholders |
| R8 | Ajustar alcance de historias a la capacidad del sprint | SM + PO |
| R9 | Monitorear estado de la API y usar manejo de errores | Backend |
| R10 | Revisiones frecuentes y coordinación de merges | Todo el equipo |
| R11 | Configurar expiración segura de JWT y validaciones | Tech Lead |
| R12 | Aplicar cifrado y buenas prácticas de seguridad | Backend |
| R13 | Contratos API y pruebas de integración continuas | Backend + Frontend |
| R14 | Optimización de consultas e índices en base de datos | Backend |
| R15 | Manejo de excepciones centralizado y logging | Backend |
| R16 | Validar reglas de cancelación con pruebas unitarias | Backend |
| R17 | Integridad referencial y revisiones de migraciones | Backend |
| R18 | Pruebas de carga y escalamiento progresivo | Backend |
| R19 | Documentar entornos y estandarizar configuración | Todo el equipo |
| R20 | Implementar logging estructurado y monitoreo básico | Todo el equipo |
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


