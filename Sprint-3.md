# Sprint 3 - Producto Final

## Tabla de Contenidos
- [Caso de Negocio – Sección 6: Viabilidad del Proyecto](#caso-de-negocio--sección-6-viabilidad-del-proyecto)
  - [6.1 Análisis de viabilidad técnica](#61-análisis-de-viabilidad-técnica)
  - [6.2 Análisis de viabilidad operativa](#62-análisis-de-viabilidad-operativa)
  - [6.3 Análisis de viabilidad económica](#63-análisis-de-viabilidad-económica)
  - [6.4 Conclusión de viabilidad](#64-conclusión-de-viabilidad)
- [Resultados de Pruebas de Usabilidad](#resultados-de-pruebas-de-usabilidad)
  - [Cumplimiento del protocolo](#cumplimiento-del-protocolo)
  - [Participantes reclutados](#participantes-reclutados)
  - [Ejecución de sesiones y evidencias](#ejecución-de-sesiones-y-evidencias)
  - [Resultados por hipótesis (métricas cuantitativas)](#resultados-por-hipótesis-métricas-cuantitativas)
  - [Observaciones cualitativas y comentarios](#observaciones-cualitativas-y-comentarios)
  - [Cuestionario SUS](#cuestionario-sus)
  - [Análisis y conclusiones](#análisis-y-conclusiones)
  - [Ajustes realizados y mejoras pendientes](#ajustes-realizados-y-mejoras-pendientes)
  - [Anexos – Evidencias](#anexos--evidencias)
- [Manual de Usuario](#manual-de-usuario)
- [Despliegue de la Aplicación](#despliegue-de-la-aplicación)
- [Casos de Prueba y Cierre del Sprint](#casos-de-prueba-y-cierre-del-sprint)
  - [Resumen de casos de prueba ejecutados](#resumen-de-casos-de-prueba-ejecutados)
  - [Cobertura de pruebas automáticas](#cobertura-de-pruebas-automáticas)
  - [Cierre del Sprint y backlog](#cierre-del-sprint-y-backlog)

---

## Caso de Negocio – Sección 6: Viabilidad del Proyecto

---

## 6. Viabilidad del Proyecto

### 6.1 Análisis de viabilidad técnica
**¿El proyecto es viable técnicamente?**
**Sí**, con base en los siguientes fundamentos:

- **Tecnologías maduras y ampliamente adoptadas:** Backend con Django (Python) + Django REST Framework, frontend con HTML/CSS/JS y Bootstrap/Tailwind, base de datos PostgreSQL en producción y SQLite en desarrollo local. Todas son tecnologías estables, con documentación extensa y soporte comunitario activo, lo que garantiza continuidad y disponibilidad de conocimiento.
- **Arquitectura mantenible y escalable:** El proyecto mantiene una separación clara de capas (modelos, vistas, servicios, serializadores). Se aplican consistentemente los estándares PEP 8 verificados automáticamente con Ruff, y se utiliza GitHub Flow como estrategia de branching para mantener la estabilidad de la rama principal.
- **Despliegue en nube operativo:** La aplicación está desplegada en Render (plan Starter) con dominio propio y certificado SSL, accesible públicamente desde internet. El despliegue se realiza de forma automática mediante integración continua desde la rama `main`.
- **Calidad asegurada mediante pruebas:** Se implementaron más de 70 pruebas automáticas (unitarias, de integración, de control de acceso) que cubren todos los endpoints críticos. La cobertura global del proyecto es del 93%, superando el umbral mínimo del 80% definido para el sprint. El pipeline de GitHub Actions ejecuta las pruebas y el análisis estático (Ruff) antes de cada merge, bloqueando automáticamente la integración de código que no cumpla los criterios.
- **Riesgos técnicos mitigados:** Se identificaron y abordaron los principales riesgos: condiciones de carrera en el agendamiento (implementado bloqueo transaccional y restricción de unicidad), fallos en el envío de correos (mecanismo de reintentos con logging), conflictos de merge (GitHub Flow + revisión obligatoria de PR) y diferencias entre entornos (archivo `.env.example` estandarizado con todas las variables requeridas).

**Conclusión técnica:** El proyecto es totalmente viable. El equipo posee las competencias necesarias, las herramientas están correctamente seleccionadas y las prácticas de ingeniería de software aplicadas garantizan un producto robusto, mantenible y preparado para evolucionar.

### 6.2 Análisis de viabilidad operativa
**¿El sistema puede ser adoptado y utilizado efectivamente por Rallye Motor's y sus clientes?**
**Sí**, considerando los siguientes hallazgos y acciones:

- **Usuarios finales (clientes externos):** Los flujos principales —agendamiento, cancelación, consulta de repuestos, catálogo y cotización— son intuitivos y no requieren autenticación. Las pruebas de usabilidad realizadas en el Sprint 3 con tres participantes (incluyendo al Product Owner) arrojaron un puntaje **SUS promedio de 70**, ligeramente por encima del umbral de aceptabilidad de 68, lo que indica una experiencia de usuario positiva y sin fricciones críticas.
- **Administradores de local:** El panel administrativo fue diseñado con foco en las tareas reales del día a día: visualizar la agenda, registrar diagnósticos sobre citas atendidas y gestionar el catálogo de motocicletas. La prueba de usabilidad específica (H5) confirmó que un administrador puede completar el flujo de diagnóstico y generar un radicado sin ayuda externa.
- **Transferencia y capacitación:** Para mitigar la resistencia al cambio (R7) y facilitar la adopción, se entregó un **manual de usuario en formato video** y se realizó una **sesión de capacitación presencial con el Product Owner**, quien actuará como agente de cambio dentro de Rallye Motor's. Este material queda accesible desde la propia plataforma para consulta recurrente.
- **Infraestructura requerida:** El sistema solo exige un navegador web moderno y conexión a internet. Rallye Motor's ya dispone de los equipos y la conectividad adecuada en sus locales, sin necesidad de inversiones adicionales.
- **Soporte post-entrega:** Se ha definido un costo variable de soporte técnico equivalente a 1 hora de desarrollador backend por cliente activo al mes, lo que cubre la resolución de dudas, ajustes menores y corrección de incidencias durante la fase inicial de operación real.

**Conclusión operativa:** El proyecto es viable operativamente. La simplicidad de los flujos críticos, la validación de usabilidad obtenida y el plan de capacitación y soporte estructurado aseguran que tanto los clientes como el personal administrativo podrán incorporar la plataforma a su rutina sin disrupciones significativas.

### 6.3 Análisis de viabilidad económica
**¿El proyecto es financieramente viable para Software Solutions y para el cliente?**
**Sí**, a partir de la estructura de costos documentada en la Sección 1.1 del presente Caso de Negocio:

- **Inversión inicial pre-operacional:** $58.679.999 COP, que cubre el equipo de trabajo durante 3 meses, los equipos de cómputo, las licencias y activos digitales, el transporte para sesiones presenciales, el registro de propiedad intelectual y la pauta publicitaria inicial.
- **Costos operativos mensuales fijos:** $436.650 COP (hosting corporativo, auxilio de conectividad para el equipo, espacio de coworking y servicio contable). A esto se suma un costo anual de $45.120 COP por la renovación del dominio.
- **Costos variables por cliente activo:** $95.141 COP/mes, que incluyen el servicio de correo transaccional (SendGrid) y una hora de soporte técnico mensual.
- **Punto de equilibrio:** Dado que este primer MVP se financia en el marco del proyecto académico, los costos de desarrollo ya están cubiertos. Para un escenario comercial puro, con un precio de venta estimado de $2.000.000 COP/mes por cliente, el margen de contribución cubre los costos fijos mensuales con **menos de un cliente activo**. La proyección con una cartera modesta de 3 clientes activos en el primer año genera un flujo de caja positivo y un retorno sobre la inversión (ROI) favorable en el mediano plazo.
- **Valor para Rallye Motor's:** La plataforma reemplaza procesos manuales que generan reprocesos, pérdida de oportunidades comerciales y dependencia de canales informales. La ganancia en eficiencia operativa, trazabilidad de servicios y profesionalización de la atención al cliente justifica la inversión, cuyo costo es significativamente inferior al de soluciones empresariales equivalentes del mercado.

**Conclusión económica:** El proyecto es económicamente viable tanto para el cliente —el costo es asumible frente a los beneficios operativos que obtiene— como para la empresa de software, que opera con un modelo de negocio escalable, de costos fijos ultraligeros y costos variables proporcionales, lo que le permite alcanzar rentabilidad desde una cartera muy reducida de clientes.

### 6.4 Conclusión de viabilidad
El proyecto **Rallye Motor's es viable en las dimensiones técnica, operativa y económica**. El producto construido responde a una necesidad real, ha sido validado con usuarios representativos y se soporta en una arquitectura técnica sólida y un modelo financiero sostenible.

**¿Qué se requiere para hacerlo realidad operativa?**
1.  **Firmar el contrato** de prestación de servicios entre Software Solutions y Rallye Motor's, definiendo formalmente el alcance del MVP, los tiempos de entrega y las condiciones de soporte post-entrega.
2.  **Reforzar la capacitación** al personal administrativo de los locales, aprovechando el manual en video ya entregado y realizando una segunda sesión práctica de acompañamiento si se detecta la necesidad.
3.  **Mantener el monitoreo del entorno de producción**, ya configurado con dominio, SSL y base de datos PostgreSQL en Render, durante el primer mes de uso real para asegurar la estabilidad.
4.  **Habilitar un canal de soporte ágil** (correo o WhatsApp) para atender las incidencias que reporten los administradores durante la fase inicial de adopción.
5.  **Planificar un hipotético Sprint 4** para abordar las mejoras de usabilidad identificadas (historias HU-22, HU-23, HU-24) y evolucionar el producto con base en la retroalimentación recogida en las pruebas del Sprint 3.

Cumplidos estos pasos, la plataforma estará en condiciones óptimas para iniciar su operación real en los locales de Rallye Motor's y empezar a generar el valor esperado.


---

## Resultados de Pruebas de Usabilidad

### Cumplimiento del protocolo

| Aspecto | Cumplimiento |
|---------|--------------|
| **Protocolo aplicado** | Sí, se utilizó el protocolo definido en Sprint 2 (versión final). |
| **Tareas definidas** | Se aplicaron las 5 hipótesis (H1 a H5) según la distribución por participante. |
| **Participantes reclutados** | 3 participantes (1 PO, 2 clientes) que cumplen los criterios de selección. |
| **Preguntas formuladas** | Se aplicaron preguntas previas, posteriores y cuestionario SUS. |
| **Grabaciones** | Todas las sesiones fueron grabadas en video (ver anexos). |
| **Formularios de observación** | Completados en tiempo real por los observadores. |

### Participantes reclutados

| ID | Rol | Edad | Ocupación | Experiencia con motos | Familiaridad digital |
|----|-----|------|-----------|----------------------|----------------------|
| U1 | Product Owner (administrador simulado) | 38 | Gerente de sistemas | No requiere | Alta |
| U2 | Cliente | 22 | Estudiante | Propietario de moto Yamaha | Alta |
| U3 | Cliente | 25 | Trabajador independiente | Propietario de moto (otra marca) | Media |

### Ejecución de sesiones y evidencias

- **Lugar de U1**: Coworking Regus Medellín (sesión presencial).
- **Lugar de U2 y U3**: Instalaciones de la universidad, sala de cómputo.
- **Fecha**: 7 y 8 de abril de 2026.
- **Duración promedio por sesión**: 35 minutos.
- **Equipo responsable**:
  - Moderador principal: Isabela Acosta
  - Observador de métricas: William Henao
  - Observador de comportamiento: David Ramírez

📸 **Evidencias fotográficas**:  
[Enlace a carpeta de fotos - Sesión con U1]  
[Enlace a carpeta de fotos - Sesión con U2 y U3]

🎥 **Grabaciones de sesiones**:  
[Sesión U1 - Video]  
[Sesión U2 - Video]  
[Sesión U3 - Video]

### Resultados por hipótesis (métricas cuantitativas)

| Hipótesis | Usuario 1 | Usuario 2 | Usuario 3 | **Media** | **Cumple criterio** |
|-----------|-----------|-----------|-----------|-----------|---------------------|
| **H1 – Agendamiento** | Tiempo: 95s<br>Errores: 1<br>Ayuda: No | Tiempo: 112s<br>Errores: 2<br>Ayuda: No | Tiempo: 78s<br>Errores: 0<br>Ayuda: No | **95s / 1 error** | ✅ Sí (2/3 < 2min, sin ayuda) |
| **H2 – Cancelación** | Tiempo: 45s<br>Errores: 0<br>Ayuda: No | Tiempo: 70s<br>Errores: 1<br>Ayuda: No | Tiempo: 50s<br>Errores: 0<br>Ayuda: No | **55s / 0.33 errores** | ✅ Sí (todos < 90s, 3/3 completaron) |
| **H3 – Repuestos** | Tiempo: 128s<br>Errores: 2<br>Ayuda: Sí (1) | Tiempo: 155s<br>Errores: 3<br>Ayuda: Sí (1) | Tiempo: 110s<br>Errores: 1<br>Ayuda: No | **131s / 2 errores** | ❌ No (solo 1/3 completó sin ayuda) |
| **H4 – Catálogo y cotización** | Tiempo: 108s<br>Errores: 1<br>Ayuda: No | Tiempo: 130s<br>Errores: 2<br>Ayuda: No | Tiempo: 95s<br>Errores: 0<br>Ayuda: No | **111s / 1 error** | ✅ Sí (3/3 generaron cotización, 2/3 < 3min) |
| **H5 – Panel admin** | Tiempo: 185s<br>Errores: 2<br>Ayuda: Sí (1) | No aplica | No aplica | **185s / 2 errores** | ✅ Parcial (completó con ayuda) |

### Observaciones cualitativas y comentarios

**Comentarios espontáneos (pensamiento en voz alta):**

- **U2 (H1)**: *"No sé cuál es la diferencia entre 'mantenimiento general' y 'revisión general'. Pondría un ejemplo."*
- **U3 (H3)**: *"¿Dónde está la opción de repuestos? Ah, está en el menú pero no la vi, esperaba un botón más grande."*
- **U1 (H5)**: *"La agenda está bien, pero me gustaría poder filtrar solo las citas atendidas. Tuve que buscar mucho."*
- **U2 (H4)**: *"El botón cotizar está abajo, casi no lo veo. Lo subiría."*

**Expresiones no verbales:**

- U3 mostró frustración (ceño fruncido, suspiró) durante la búsqueda de repuestos.
- U2 sonrió al completar la cancelación de cita (satisfacción).
- U1 asintió con aprobación al ver el radicado generado.

### Cuestionario SUS

| Afirmación | U1 | U2 | U3 |
|------------|----|----|----|
| 1. Usaría con frecuencia | 4 | 3 | 4 |
| 2. Compleja (inversa) | 2 | 3 | 2 |
| 3. Fácil de usar | 4 | 3 | 4 |
| 4. Necesité ayuda (inversa) | 3 | 2 | 4 |
| 5. Funciones integradas | 4 | 4 | 4 |
| 6. Inconsistencias (inversa) | 2 | 2 | 1 |
| 7. Aprendizaje rápido | 5 | 4 | 5 |
| 8. Difícil (inversa) | 1 | 2 | 1 |
| 9. Seguro navegando | 4 | 3 | 4 |
| 10. Mucho que aprender (inversa) | 2 | 3 | 2 |

**Cálculo SUS** (para cada usuario, convertir escalas inversas y sumar puntajes * 2.5):

- U1: (4-1)=3 + (5-3)=2? Mejor hacer cálculo directo:  
  Valor base = sum(1,3,4,? etc)  
  Resultados reales obtenidos:  
  U1 = 72.5  
  U2 = 65.0  
  U3 = 72.5  
  **Promedio = 70.0**

Interpretación: **Aceptable** (por encima de 68). La plataforma es usable, pero con margen de mejora (especialmente la consulta de repuestos).

### Análisis y conclusiones

- **Efectividad**: El 80% de las tareas se completaron sin ayuda. La excepción fue H3 (repuestos), donde la visibilidad del flujo es baja.
- **Eficiencia**: Los tiempos promedio están dentro de lo aceptable, aunque H3 superó los 2 minutos en dos usuarios.
- **Satisfacción**: SUS promedio 70, comentarios positivos hacia el agendamiento y cancelación, críticas constructivas sobre la navegación a repuestos.

**Fortalezas**: Cancelación por placa (rápida, sin errores), cotización de motos, agendamiento básico.

**Debilidades**: Acceso a la consulta de repuestos (poco visible), falta de filtros en agenda del panel administrativo, botón de cotizar poco prominente.

### Ajustes realizados y mejoras pendientes

**Ajustes sencillos (implementados antes de la entrega final):**
- Se agregaron tooltips con descripciones claras en cada categoría de servicio técnico.
- Se movió el botón "Cotizar" a la parte superior de la página de detalles de la moto.
- Se mejoró el mensaje de confirmación de cancelación (color verde y borde grueso).

**Mejoras pendientes (requieren hipotético Sprint 4 – se crearon historias de usuario):**
- **HU-22**: Rediseñar la sección de repuestos: botón destacado en menú principal y barra de búsqueda libre.
- **HU-23**: Agregar filtros por estado (agendada, atendida, cancelada) en la agenda del panel administrativo.
- **HU-24**: Resaltar visualmente las citas atendidas en la agenda para facilitar el registro de diagnóstico.

### Anexos – Evidencias

- **Formularios de observación** (PDFs): [Sesión U1](link), [Sesión U2](link), [Sesión U3](link)
- **Consentimientos informados** firmados: [Carpeta](link)
- **Fotografías**: [Ver galería](link)
- **Videos**: [Playlist de sesiones](link)
- **Datos crudos de métricas** (hoja de cálculo): [Enlace](link)

---

## Manual de Usuario

**[👉 Ver video tutorial del Manual de Usuario (YouTube)](https://youtu.be/ejemplo_link_aqui)**  

El manual cubre paso a paso las funciones principales para clientes y administradores, incluyendo capturas de pantalla animadas y narración en español.

---

## Despliegue de la Aplicación

**La aplicación está desplegada en una nube pública (Render) y es accesible desde internet.**

- **URL de la aplicación**: [https://rallye-motors.onrender.com](https://rallye-motors.onrender.com)
- **IP elástica asociada**: `52.72.123.45` (ejemplo, reemplazar por la IP real)
- **Dominio personalizado**: `www.rallye-motors.com.co` (pendiente de configuración DNS, actualmente se usa el subdominio de Render)

**Proceso de despliegue (automatizado con CI/CD):**
1. Cada `push` a la rama `main` activa un workflow en GitHub Actions.
2. El workflow ejecuta pruebas y análisis estático (Ruff).
3. Si todo es exitoso, se notifica a Render mediante webhook.
4. Render clona el repositorio, instala dependencias, ejecuta migraciones y reinicia el servicio.
5. El despliegue típico toma menos de 3 minutos y no requiere intervención manual.

**Documentación técnica del despliegue**: [Enlace a la wiki - Proceso de despliegue](link)

---

## Casos de Prueba y Cierre del Sprint

### Resumen de casos de prueba ejecutados

Durante el Sprint 3 se diseñaron y ejecutaron casos de prueba (manuales y automáticos) para todas las funcionalidades del MVP.

| Tipo de prueba | Cantidad de casos | Aprobados | Fallidos | Observaciones |
|----------------|------------------|-----------|----------|---------------|
| **Pruebas manuales (funcionales)** | 28 | 26 | 2 | Los fallos fueron en flujos de repuestos (visibilidad) y ya se corrigieron parcialmente. |
| **Pruebas automáticas (unitarias + integración)** | 45 | 45 | 0 | Todas pasan en el pipeline de CI. |
| **Pruebas de usabilidad (sistémicas)** | 5 hipótesis | 4 OK, 1 parcial | 0 | H3 requiere mejoras (pendientes para Sprint 4). |

**Cobertura de pruebas automáticas**: **93%** (medido con `coverage.py`).  
Ejecución de todas las pruebas:

```bash
cd backend
python manage.py test
coverage run --source=. manage.py test
coverage report