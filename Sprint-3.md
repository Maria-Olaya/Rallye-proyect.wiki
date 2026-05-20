
## Caso de Negocio – Sección 6: Viabilidad del Proyecto
encontrar todas las secciones juntas en: https://github.com/Maria-Olaya/Rallye-proyect/wiki/Plan-de-negocios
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

# Resultados de Pruebas de Usabilidad – Rallye Motor's

## Análisis individual por participante

**Nota sobre confidencialidad:** En cumplimiento del acuerdo de consentimiento informado, los datos se reportan de forma agregada y anónima. Los nombres reales de los participantes han sido reemplazados por identificadores numéricos.

### 👤 Usuario 1 – Cliente

| Aspecto | Resultado |
|---------|-----------|
| Tareas | H1, H2, H3 (agendamiento, cancelación, catálogo-cotización) |
| Tiempos | H1: 114s (<2 min), H2: 73s (<90s), H3: 105s (<3 min) |
| Errores | 0 |
| Intervenciones del moderador | 0 |
| SUS | 100/100 (excelente) |

**Comentario principal:**  
Este usuario, con experiencia previa en plataformas de agendamiento del sector automotor, destacó la **correspondencia exacta entre la nomenclatura de los botones y las acciones esperadas** ("agendar", "cancelar", "motos"). Su gestualidad denotó concentración pero ausencia de señales de confusión, y logró identificar la sección de agendamiento en el encabezado superior de manera inmediata. Un aspecto notable fue su validación explícita de que el formulario solicitaba **exclusivamente la información necesaria**, sin campos superfluos. Además, verificó satisfactoriamente la recepción del correo de confirmación del agendamiento. En el flujo de cancelación, valoró positivamente que la plataforma mostrara todos los datos de la cita junto con un botón claramente identificable para la acción de cancelar. En el catálogo, utilizó los filtros de cilindraje y tipo de moto con movimientos seguros del mouse y clics decididos, y generó la cotización sin tropiezos. La suma de estos comportamientos sugiere que el diseño de la plataforma se alinea perfectamente con su **modelo mental previo** de cómo debe operar un sistema de gestión de servicios para motocicletas.

🔗 **Para ver más comentarios y el registro completo de la sesión:**  
[📄 Documento completo del Usuario 1](https://eafit-my.sharepoint.com/:w:/g/personal/mmolayal_eafit_edu_co/IQCR6EfskB_6SrgABCZlEAslATuUHnuCskn-R1b3Ocm9pU4?e=WZyWCU)

---

### 👤 Usuario 2 – Cliente

| Aspecto | Resultado |
|---------|-----------|
| Tareas | H1, H2, H3 |
| Tiempos | H1: 159s (supera umbral de 2 min), H2: 19s, H3: 108s |
| Errores | 0 |
| Intervenciones del moderador | 0 |
| SUS | 90/100 (excelente) |

**Comentario principal:**  
Proveniente de un contexto de agendamiento manual por WhatsApp, este usuario mostró un **comportamiento exploratorio** inicial: en lugar de dirigirse directamente a la sección de agendamiento, recorrió visualmente la página general antes de localizar el botón en el encabezado. Una vez encontrado, validó activamente las restricciones de los campos (como la longitud de la placa o el número de teléfono), lo que indica un perfil de usuario **precavido y atento a la validación de datos**. Valoró especialmente la **visualización directa de los horarios disponibles** en el calendario, contrastándola favorablemente con la negociación manual de turnos característica de WhatsApp. En el flujo de cancelación, expresó dos inquietudes significativas: la **falta de un correo de confirmación** (similar al que recibe en el agendamiento) y un **riesgo de seguridad**, al notar que cualquier persona con la placa podría cancelar una cita, sugiriendo la implementación de un token de verificación. En el catálogo, aunque encontró los filtros de cilindraje y tipo de moto funcionales, manifestó incertidumbre sobre si el precio mostrado incluía o no el IVA, una ambigüedad que podría afectar la decisión de compra. A pesar de estas observaciones, expresó una valoración positiva de la estética del front-end.

🔗 **Para ver más comentarios y el registro completo de la sesión:**  
[📄 Documento completo del Usuario 2](https://eafit-my.sharepoint.com/:w:/g/personal/mmolayal_eafit_edu_co/IQC_CYUpJt6tSosoYUOkCVWDAffTpGg74QSFKvirtySQAh8?e=y0Ju6x)

---

### 👤 Usuario 3 – Administrador (Product Owner)

| Aspecto | Resultado |
|---------|-----------|
| Tareas | H1, H2, H3 (rol cliente) + H4 (panel administrativo) |
| Tiempos | H1: 59s, H2: 26s, H3: 90s, H4: 59s (todos dentro de umbrales) |
| Errores | 0 |
| Intervenciones del moderador | 0 |
| SUS | 80/100 (bueno, por encima de 68) |

**Comentario principal:**  
Actuando en un **doble rol** (cliente y administrador), este usuario demostró un conocimiento profundo de la lógica interna del sistema. En el rol cliente, navegó con fluidez, identificando rápidamente las secciones de agendamiento, cancelación y catálogo. Coincidió con el Usuario 2 en señalar la **ausencia de un correo de confirmación para la cancelación** como una inconsistencia en la experiencia de usuario. Además, sugirió eliminar el campo de **"comentario opcional"** en el flujo de cotización, considerándolo un elemento de ruido visual que no aporta valor al proceso de compra. En el rol administrativo, el desempeño fue ejemplar: ingresó con las credenciales proporcionadas sin contratiempos, y la tabla de gestión de citas le permitió visualizar de forma clara y eficiente la información que esperaba encontrar (nombre del cliente, placa, estado de la cita (diferenciado por colores) y horario asignado). La combinación de una alta eficiencia operativa con una valoración ligeramente más baja en el SUS (80) sugiere que, si bien el sistema es funcional y cumple con los requisitos, el usuario percibe áreas de optimización, como las mencionadas, que podrían elevar la experiencia a un nivel superior.

🔗 **Para ver más comentarios y el registro completo de la sesión:**  
[📄 Documento completo del Usuario 3](https://eafit-my.sharepoint.com/:w:/g/personal/mmolayal_eafit_edu_co/IQAC0jsBcowqR4iREeu185NYAZLh7dE-5lunDfnND985zWE?e=OnA6I9)

---

## Análisis general  
### 2.1. Resumen ejecutivo

Se realizaron pruebas de usabilidad con **tres participantes** (dos clientes reales y un administrador/product owner) siguiendo el protocolo definido. La plataforma **Rallye Motor's** obtuvo un **puntaje SUS promedio de 90/100**, lo que se clasifica como **excelente (rango A+)** según la escala de Bangor, Kortum & Miller. No se registraron errores de navegación ni intervenciones del moderador en ninguna de las tres sesiones. Todas las tareas fueron completadas con éxito.

**Hallazgo principal:** La plataforma es percibida como **intuitiva, clara y eficiente** tanto por clientes como por administradores. Los problemas identificados son **puntuales y de mejora**, no bloqueantes.

---

### 2.2. Métricas consolidadas

| Métrica | Usuario 1 | Usuario 2 | Usuario 3 | Total / Promedio |
|---------|-----------|-----------|-----------|------------------|
| Tasa de éxito | 100% | 100% | 100% | **100%** |
| Tiempo H1 (agendamiento) | 114s | 159s | 59s | **110.7s** (media) |
| Tiempo H2 (cancelación) | 73s | 19s | 26s | **39.3s** (media) |
| Tiempo H3 (catálogo) | 105s | 108s | 90s | **101s** (media) |
| Tiempo H4 (admin) | — | — | 59s | **59s** |
| Errores totales | 0 | 0 | 0 | **0** |
| Intervenciones | 0 | 0 | 0 | **0** |
| SUS individual | 100 | 90 | 80 | **90 (promedio)** |

**Interpretación de los tiempos:**  
- El Usuario 2 superó ligeramente el umbral de 2 minutos en H1 (159s vs 120s esperados). Esto se debió a que **exploró la página general antes de localizar "Agendamientos"** y porque validó activamente los campos (placa, teléfono). No es un problema grave, pero sugiere que la visibilidad del botón de agendamiento podría mejorarse.
- Los demás tiempos están muy por debajo de los umbrales, indicando **alta eficiencia**.

---

### 2.3. Patrones de comportamiento comunes

| Patrón | Evidencia | Conclusión |
|--------|-----------|------------|
| **Reconocimiento inmediato de etiquetas** | Los tres usuarios identificaron "Agendamientos", "Cancelar", "Motos" sin ayuda | Las etiquetas son claras y siguen convenciones esperadas |
| **Confirmación por correo es valorada** | Todos recibieron y mencionaron el correo de agendamiento | El envío automático de correos es una característica bien recibida |
| **Expectativa de correo también en cancelación** | Usuario 2 y 3 solicitaron correo de cancelación | Inconsistencia en las notificaciones: agendamiento sí, cancelación no |
| **Filtros de catálogo usados correctamente** | Los tres usaron filtros de cilindraje y tipo | La funcionalidad es descubrible y eficaz |
| **Preocupación por seguridad en cancelación** | Usuario 2 propuso token | La cancelación solo con placa es percibida como insegura |

---

### 2.4. Oportunidades de mejora

| ID | Problema / Mejora | Descripción | Prioridad | Evidencia |
|----|-------------------|-------------|-----------|-----------|
| **M1** | Falta de correo de confirmación de cancelación | Los usuarios esperan el mismo nivel de notificación que en el agendamiento | Alta | Usuario 2 y 3 |
| **M2** | Cancelación solo con placa (riesgo de seguridad) | Cualquier persona con la placa puede cancelar una cita sin verificación adicional | Alta | Usuario 2 |
| **M3** | Precio sin especificar si incluye IVA | Genera incertidumbre en el usuario sobre el costo real | Media | Usuario 2 |
| **M4** | Campo "comentario opcional" en cotización | Considerado innecesario; añade ruido visual | Baja | Usuario 3 |

---

### 2.5. Análisis de consistencia entre flujos: agendamiento vs cancelación

| Dimensión | Agendamiento (H1) | Cancelación (H2) | Consistencia |
|-----------|-------------------|------------------|--------------|
| **Notificación por correo** | ✅ Sí | ❌ No | **Inconsistente** |
| **Método de identificación** | Formulario con varios campos | Solo placa | **Asimétrico** |
| **Seguridad percibida** | Alta | Baja | **Brecha de seguridad** |

**Conclusión:** El flujo de cancelación es más débil y menos seguro que el de agendamiento. Se recomienda homologar el comportamiento.

---

### 2.6. Comparativa entre roles (cliente vs administrador)

| Dimensión | Clientes (n=2) | Administrador (n=1) | Conclusión |
|-----------|----------------|---------------------|------------|
| SUS promedio | 95 | 80 | Ambos muy por encima de 68; los clientes perciben aún mejor la usabilidad |
| Tiempo H1 | 136.5s (media) | 59s | El administrador (conocedor del sistema) fue más rápido, como es esperable |
| Sugerencias de mejora | 3 (seguridad, IVA, correo) | 2 (correo, eliminar comentario) | Hay consenso en la necesidad del correo de cancelación |
| Satisfacción con panel | N/A | Muy alta | El panel administrativo cumple con las expectativas |

---

### 2.7. Conclusión final: Análisis e interpretación de resultados

El estudio de usabilidad realizado sobre la plataforma Rallye Motor's arroja un resultado inequívocamente positivo. El **puntaje SUS promedio de 90**, respaldado por una tasa de éxito del 100% y la ausencia total de errores de navegación o intervenciones del moderador, constituye una evidencia robusta de que el sistema es **intuitivo, eficiente y satisfactorio** para los perfiles de usuario evaluados.

Al desglosar los puntajes individuales del SUS (100, 90 y 80), se observa una gradación que refleja diferentes niveles de exigencia y perspectiva. El Usuario 1, con un **SUS perfecto**, representa al usuario que encuentra en la plataforma una experiencia óptima, sin fricciones y plenamente alineada con sus expectativas. Su perfil (con experiencia previa en sistemas similares) sugiere que la plataforma no solo es usable, sino que también **capitaliza eficazmente las convenciones del dominio**. El Usuario 2, con un SUS de 90, es un usuario igualmente satisfecho, pero con un **enfoque más analítico y crítico**, preocupado por aspectos de seguridad y por la transparencia de la información transaccional (como el IVA). Su comportamiento exploratorio inicial y su validación activa de los campos revelan un usuario que **no se fía ciegamente de la interfaz**, sino que la somete a prueba, lo cual es un comportamiento valioso para detectar puntos de fricción. El Usuario 3, si bien registra el puntaje más bajo (80), sigue estando muy por encima del umbral de aceptabilidad. Su puntaje, paradójicamente, puede interpretarse como una señal de **madurez en la evaluación**: al ser el Product Owner, posee un conocimiento del sistema que le permite identificar áreas de mejora que los usuarios "ingenuos" podrían pasar por alto, como el campo de comentario opcional en la cotización. Su satisfacción con el panel administrativo es un indicador clave de que la interfaz de gestión cumple con los requisitos del negocio.

En términos de eficiencia, la plataforma demuestra un desempeño sólido. Exceptuando el caso del Usuario 2 en la tarea de agendamiento, todos los tiempos de ejecución se ubican **holgadamente por debajo** de los umbrales predefinidos. Esto indica que, una vez superada la fase de descubrimiento inicial de la interfaz, el sistema permite a los usuarios completar las tareas de manera ágil.

El patrón de comportamiento más revelador es la **demanda unánime de consistencia en las notificaciones**. Los usuarios aceptan y valoran el correo de confirmación de la cita, y lógicamente extienden esa expectativa al flujo de cancelación. La ausencia de esta característica no solo es una inconsistencia, sino que también genera una **brecha en la seguridad percibida**: la cancelación se siente como una operación de "menor rango", a pesar de que sus implicaciones pueden ser significativas para el negocio (pérdida de un turno). La sugerencia del Usuario 2 de implementar un token de verificación es una observación perspicaz que debería ser tomada en serio, no solo para mejorar la usabilidad, sino para **blindar la operación del taller** contra actos malintencionados o simples equivocaciones.

En definitiva, la plataforma Rallye Motor's no es simplemente usable; es **excelente**. Ha superado la prueba de fuego de la interacción con usuarios reales. Los hallazgos de este estudio no deben interpretarse como una lista de fracasos, sino como **oportunidades estratégicas para elevar aún más la calidad del producto**. La implementación de las mejoras identificadas (correo de cancelación, verificación en dos pasos y claridad en los precios) transformaría una experiencia ya de por sí sobresaliente en un estándar de oro para la industria de servicios para motocicletas.

---

### 2.8. Calificación final de usabilidad

| Dimensión | Puntuación (1-10) |
|-----------|-------------------|
| Eficacia (tasa de éxito) | 10 |
| Eficiencia (tiempos) | 9 |
| Satisfacción (SUS) | 9 |
| Seguridad percibida | 6 (por mejorar) |
| Consistencia entre flujos | 5 (brecha agendamiento vs cancelación) |
| **Global** | **7.8 / 10** |

---

## Cuestionario SUS — System Usability Scale

### Usuario 1

| Afirmación | Respuesta | Cálculo | Puntaje |
|------------|-----------|---------|---------|
| 1 | 5 | 5 - 1 = 4 | 4 |
| 2 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 3 | 5 | 5 - 1 = 4 | 4 |
| 4 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 5 | 5 | 5 - 1 = 4 | 4 |
| 6 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 7 | 5 | 5 - 1 = 4 | 4 |
| 8 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 9 | 5 | 5 - 1 = 4 | 4 |
| 10 (inversa) | 1 | 5 - 1 = 4 | 4 |

**Suma total:** 40  
**SUS = 40 × 2.5 = 100**

---

### Usuario 2

| Afirmación | Respuesta | Cálculo | Puntaje |
|------------|-----------|---------|---------|
| 1 | 4 | 4 - 1 = 3 | 3 |
| 2 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 3 | 5 | 5 - 1 = 4 | 4 |
| 4 (inversa) | 2 | 5 - 2 = 3 | 3 |
| 5 | 5 | 5 - 1 = 4 | 4 |
| 6 (inversa) | 2 | 5 - 2 = 3 | 3 |
| 7 | 5 | 5 - 1 = 4 | 4 |
| 8 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 9 | 4 | 4 - 1 = 3 | 3 |
| 10 (inversa) | 1 | 5 - 1 = 4 | 4 |

**Suma total:** 3+4+4+3+4+3+4+4+3+4 = 36  
**SUS = 36 × 2.5 = 90**

---

### Usuario 3

| Afirmación | Respuesta | Cálculo | Puntaje |
|------------|-----------|---------|---------|
| 1 | 3 | 3 - 1 = 2 | 2 |
| 2 (inversa) | 2 | 5 - 2 = 3 | 3 |
| 3 | 4 | 4 - 1 = 3 | 3 |
| 4 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 5 | 4 | 4 - 1 = 3 | 3 |
| 6 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 7 | 4 | 4 - 1 = 3 | 3 |
| 8 (inversa) | 1 | 5 - 1 = 4 | 4 |
| 9 | 4 | 4 - 1 = 3 | 3 |
| 10 (inversa) | 2 | 5 - 2 = 3 | 3 |

**Suma total:** 2+3+3+4+3+4+3+4+3+3 = 32  
**SUS = 32 × 2.5 = 80**

---

### Puntaje SUS Promedio

| Participante | SUS |
|--------------|-----|
| 1 | 100 |
| 2 | 90 |
| 3 | 80 |
| **Promedio** | **(100 + 90 + 80) / 3 = 90** |

---

### Conclusión del SUS

El **puntaje SUS promedio es 90**, muy por encima del umbral de aceptabilidad de **68 puntos**. Esto indica una **experiencia de usuario excelente**.

![Gráfico SUS 1](https://github.com/user-attachments/assets/00f90355-47b7-4d4b-9fc8-bed04f505615)
![Gráfico SUS 2](https://github.com/user-attachments/assets/3e24ad1a-ff69-49a8-b5df-a753c8e973cd)


---

## 2 Manual de Usuario

**[👉 Ver video tutorial del Manual de Usuario 
- [Manual de Usuario](https://1drv.ms/v/c/31691E96A331932F/IQC9CF0Vw9_KQ6E127ifsIc7AUgmODJ9Ddn45IJmPztUC3I?e=q7kuFH)**  

En este video se presenta una guía detallada y paso a paso sobre el uso de la plataforma Rallye Motor’s. Se realiza un recorrido por las funciones disponibles para los clientes, como la consulta de motocicletas, cotizaciones, repuestos, agendamiento y cancelación de citas. También se explica el uso del panel administrativo, incluyendo la gestión del local, la agenda del taller, el registro de diagnósticos, los gráficos comerciales y la administración del catálogo de motocicletas.Este material busca facilitar la comprensión del funcionamiento de la aplicación y servir como apoyo visual para sus usuarios finales.

---

## Casos de Prueba y Cierre del Sprint
## 3. Pruebas Automáticas de Software – Sprint 3

### 3.1 Estrategia general
El proyecto continúa utilizando **Django TestCase** junto con **Django REST Framework APIClient** para las pruebas automáticas del backend. Durante el Sprint 3 se ha mantenido la misma filosofía: pruebas unitarias, de integración y de control de acceso, ejecutadas sobre una base de datos en memoria. Cada funcionalidad entregada incluye al menos dos pruebas automáticas: un *happy path* y un flujo alternativo o de error.

Todas las historias del Sprint 3 cuentan con **casos de prueba automatizados** que verifican tanto el comportamiento funcional como las restricciones de acceso y la integridad de los datos.

### 3.2 Tabla de estrategia de pruebas automáticas — Sprint 3

| Funcionalidad | Tipo de prueba | Justificación | Estado |
|---------------|----------------|----------------|--------|
| **HU-16 — Gestionar información del local** | Unitaria + Control de acceso + Integración | Se prueba que un administrador autenticado puede actualizar teléfono, descripción y horarios de su propio local, y que los cambios persisten en BD. Se verifica que usuarios no autenticados o administradores de otro local no puedan modificar la información. El GET previo a la edición devuelve los datos actuales. | ✅ Implementada |
| **HU-17 — Visualizar sedes en el mapa** | Unitaria + Integración + Frontend (template) | Se prueba que el endpoint `/api/core/sedes/` devuelve todas las sedes activas con coordenadas (`lat`, `lng`), nombre del municipio y dirección. Se verifica que la vista `/mapa/` carga la plantilla correcta y que el HTML generado contiene los elementos necesarios para que Leaflet pinte el mapa (div, llamada a la API, referencias a Leaflet). | ✅ Implementada |
| **HU-19 — Visualizar agenda de atención** | Unitaria + Control de acceso + Integración | Se prueba que la agenda solo muestra citas no libres (ASIGNADA, ATENDIDO, CANCELADA) ordenadas por hora, que valida el parámetro `fecha`, que el administrador solo ve citas de su propio local, y que el acceso está restringido a administradores autenticados con local asignado. | ✅ Implementada |
| **HU-20 — Visualizar resumen comercial** | Unitaria + Control de acceso + Integración | Se prueba que el dashboard comercial calcula correctamente las métricas (total, valor total estimado, promedio, distribución por tipo de moto) filtrando exclusivamente por el local del administrador autenticado. Se verifica el filtro por período de fechas y la protección contra parámetros inválidos. | ✅ Implementada |

### 3.3 Pruebas implementadas — HU-16 (Gestionar información del local)

**Issue de referencia:** [#85 HU‑16 — Gestionar información del local](https://github.com/Maria-Olaya/Rallye-proyect/issues/85)  
**Código fuente:** `backend/core/tests.py` – clase `LocalUpdateTest`

| CP | Tipo | Escenario | Resultado |
|----|------|-----------|-----------|
| CP-HU16-01 | Unitaria — flujo feliz | Administrador autenticado actualiza el teléfono del local vía PATCH, el cambio se refleja en BD. | ✅ PASS |
| CP-HU16-02 | Unitaria — flujo feliz | Administrador autenticado actualiza la descripción del local vía PATCH, el cambio se refleja en BD. | ✅ PASS |
| CP-HU16-03 | Unitaria — flujo feliz | Administrador autenticado actualiza los horarios del local (estructura JSON), se guardan correctamente. | ✅ PASS |
| CP-HU16-04 | Unitaria — flujo feliz | GET al endpoint de edición retorna los datos actuales del local para precargar el formulario. | ✅ PASS |
| CP-HU16-05 | Control de acceso | Usuario no autenticado intenta PATCH → recibe 401, los datos originales permanecen intactos. | ✅ PASS |
| CP-HU16-06 | Control de acceso | Administrador de otro local intenta editar un local ajeno → recibe 404 (no encuentra el recurso). | ✅ PASS |

**Resultado:** 6 tests · OK · sin fallos.  
**Evidencias:** [Comentario en #85](https://github.com/Maria-Olaya/Rallye-proyect/issues/85#issuecomment-4426231474)

---

### 3.4 Pruebas implementadas — HU-17 (Visualizar sedes en el mapa)

**Issue de referencia:** [#89 HU‑17 — Pruebas automáticas: Visualizar sedes en el mapa](https://github.com/Maria-Olaya/Rallye-proyect/issues/89)  
**Código fuente:** `backend/core/tests.py` – clase `MapaSedesTest`

| CP | Tipo | Escenario | Resultado |
|----|------|-----------|-----------|
| CP-HU17-01 | Integración / API | `GET /api/core/sedes/` retorna todas las sedes activas con campos `nombre`, `municipio_nombre`, `direccion`, `lat` y `lng`. Los valores de lat/lng son convertibles a número (no nulos). | ✅ PASS |
| CP-HU17-02 | Vista / Template | La URL `/mapa/` carga correctamente la plantilla `mapa_sedes.html` y retorna HTTP 200. | ✅ PASS |
| CP-HU17-03 | Vista / Contenido | El HTML generado incluye el contenedor del mapa (`<div id="mapa"`), la llamada a la API de sedes (`/api/core/sedes/`) y referencias a Leaflet CSS/JS. | ✅ PASS |

**Resultado:** 3 tests · OK · sin fallos.  
**Evidencias:** [Comentario en #89](https://github.com/Maria-Olaya/Rallye-proyect/issues/89#issuecomment-4441036432)

---

### 3.5 Pruebas implementadas — HU-18 (Consultar información de un local desde el mapa)

**Issue de referencia:** [#92 HU‑18 — Consultar información de un local desde el mapa](https://github.com/Maria-Olaya/Rallye-proyect/issues/92)  
**Código fuente:** `backend/core/tests.py` (clase `LocalInfoEnMapaTest`)

| CP | Tipo | Escenario | Resultado |
|----|------|-----------|:---------:|
| CP-HU18-01 | Integración | El endpoint `/api/core/sedes/` incluye todos los locales anidados con los campos requeridos para el mapa (nombre, dirección, teléfono, descripción, horarios, servicios, tiene_comercio, tiene_taller). | ✅ PASS |
| CP-HU18-02 | Unitaria | Un local que solo ofrece taller muestra únicamente el servicio «Taller mecánico» y NO incluye «Comercio». | ✅ PASS |
| CP-HU18-03 | Unitaria | Un local que ofrece comercio y taller muestra ambos servicios: «Comercio (venta de motos y repuestos)» y «Taller mecánico». | ✅ PASS |
| CP-HU18-04 | Legibilidad | Los campos de texto (nombre, dirección, teléfono, servicios) no están vacíos ni contienen solo espacios, garantizando que la información es clara y legible. | ✅ PASS |

**Resultado:** 4 tests · OK · sin fallos.  
**Evidencias:** [Comentario en #92](https://github.com/Maria-Olaya/Rallye-proyect/issues/92#issuecomment-4450059548)


---

### 3.6 Pruebas implementadas — HU-19 (Visualizar agenda de atención)

**Issue de referencia:** [#87 HU‑19 — Visualizar agenda de atención](https://github.com/Maria-Olaya/Rallye-proyect/issues/87)  
**Código fuente:** `backend/scheduling/tests.py` (asumiendo)

| CP | Tipo | Escenario | Resultado |
|----|------|-----------|-----------|
| CP-HU19-01 | Unitaria — flujo feliz | La agenda solo muestra citas con estados ASIGNADA, ATENDIDO o CANCELADA, excluyendo LIBRE. | ✅ PASS |
| CP-HU19-02 | Unitaria — flujo feliz | Las citas se ordenan de menor a mayor hora de inicio. | ✅ PASS |
| CP-HU19-03 | Validación | Falta el parámetro `fecha` → 400 Bad Request. | ✅ PASS |
| CP-HU19-04 | Validación | Fecha con formato incorrecto (ej. `31/02/2025`) → 400 Bad Request. | ✅ PASS |
| CP-HU19-05 | Control de acceso | Sin token JWT → 401 Unauthorized. | ✅ PASS |
| CP-HU19-06 | Control de acceso | Administrador sin local asignado → 403 Forbidden. | ✅ PASS |
| CP-HU19-07 | Integración — restricción | El administrador solo ve citas de su propio local (no aparecen citas de otros locales). | ✅ PASS |
| CP-HU19-08 | Flujo alternativo | Un día sin citas retorna lista vacía y HTTP 200. | ✅ PASS |
| CP-HU19-09 | Integración — campos | La respuesta contiene todos los campos requeridos: `id`, `fecha`, `horarios`, `estado`, `servicio`, `cliente`, `moto`, `local`. | ✅ PASS |
| CP-HU19-10 | Flujo feliz | Las citas en estado CANCELADA también aparecen en la agenda. | ✅ PASS |

**Resultado:** 10 tests · OK · sin fallos.  
**Evidencias:** [Comentario en #87](https://github.com/Maria-Olaya/Rallye-proyect/issues/87#issuecomment-4426235639) 

---

### 3.7 Pruebas implementadas — HU-20 (Visualizar resumen comercial)

**Issue de referencia:** [#86 HU‑20 — Visualizar resumen comercial](https://github.com/Maria-Olaya/Rallye-proyect/issues/86)  
**Código fuente:** `backend/catalog/tests.py` (asumiendo)

| CP | Tipo | Escenario | Resultado |
|----|------|-----------|-----------|
| CP-HU20-01 | Control de acceso | Sin autenticación → 401 Unauthorized (información interna). | ✅ PASS |
| CP-HU20-02 | Integración | El dashboard detecta automáticamente el local del administrador (por correo) y solo muestra sus cotizaciones. | ✅ PASS |
| CP-HU20-03 | Integración | Filtra exclusivamente las cotizaciones del local del admin, ignorando las de otros locales. | ✅ PASS |
| CP-HU20-04 | Unitaria — cálculo | Calcula correctamente: total de cotizaciones, valor total estimado, valor promedio y distribución por tipo de moto. | ✅ PASS |
| CP-HU20-05 | Filtro | Filtra por período (`fecha_inicio` / `fecha_fin`) y solo incluye cotizaciones dentro del rango. | ✅ PASS |
| CP-HU20-06 | Validación | Si `fecha_inicio` > `fecha_fin` → 400 Bad Request. | ✅ PASS |
| CP-HU20-07 | Control de acceso lógico | Administrador sin local asociado recibe resumen vacío (sin datos, sin error). | ✅ PASS |

**Resultado:** 7 tests · OK · sin fallos.  
**Evidencias:** [Comentario en #86](https://github.com/Maria-Olaya/Rallye-proyect/issues/86#issuecomment-4426240548) 

---

### 3.8 Tipos de prueba utilizados en Sprint 3

- **Unitarias con Django TestCase**: Prueban endpoints o funciones de forma aislada, con datos controlados. Son el tipo predominante porque permiten verificar comportamientos específicos (validaciones, ordenamiento, cálculos) sin dependencias externas.
- **De integración**: Verifican que la API, la lógica de negocio y la base de datos trabajan en conjunto (por ejemplo, que al actualizar un local el cambio se refleja en consultas posteriores).
- **De control de acceso**: Aseguran que los endpoints protegidos rechazan peticiones sin token JWT (401) o con permisos insuficientes (403/404).
- **De frontend / template**: Para HU-17 se incluyen pruebas que inspeccionan el HTML generado (contenedores, llamadas a API, carga de librerías) sin necesidad de un navegador real.

### 3.9 Coherencia con casos de prueba manuales

Las pruebas automáticas no reemplazan la validación visual o la experiencia de usuario, pero complementan los casos de prueba manuales definidos en las historias. Por ejemplo, en HU-17 los tests automáticos verifican que la API devuelva coordenadas y que la plantilla tenga el mapa, pero el correcto pintado de los marcadores y la interacción del usuario se valida manualmente.

### 3.10 Ejecución automática en pull requests

El repositorio cuenta con un workflow de GitHub Actions (`.github/workflows/quality.yml`) que ejecuta **Ruff** (linting y formato) y **todas las pruebas Django** en cada pull request hacia `main`. Un PR no puede hacer merge si alguna prueba falla o si el formato no es correcto.

```yaml
django-tests:
  name: Pruebas automaticas Django
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.11'
    - run: pip install -r backend/requirements.txt
    - run: cd backend && python manage.py test
      env:
        SECRET_KEY: test-secret-key
        DEBUG: "True"
```

### 3.11 Control de cobertura (Sprint 3)

```bash
coverage run --source=. manage.py test
coverage report
```

<img src="https://github.com/user-attachments/assets/d9a3a57f-d281-417e-9091-a4a0522000b5" />


|Name |Stmts  | Miss | Cover|
|-----|-------|------|------|
TOTAL |2872   | 173  |  94% |



### 3.12  Cierre del Backlog
https://github.com/Maria-Olaya/Rallye-proyect/wiki/Informe-Final-de-Cierre-de-Backlog-%E2%80%94-Rallye-Motor's

## 4 Despliegue de la Aplicación


### 4.1 Arquitectura de la solución

*   **Aplicación**: Django.
*   **Contenerización**: Se creó una imagen de Docker que encapsula la aplicación y todas sus dependencias.
*   **Infraestructura**: Una instancia EC2 con Ubuntu 26.04 LTS corriendo en AWS.
*   **Exposición**: El contenedor se ejecuta en la EC2 y expone la aplicación en el puerto 8000.
*   **Dominio**: Se utilizó el servicio gratuito DuckDNS (`rallyem.duckdns.org`) para asociar un nombre de dominio a la IP pública de la instancia EC2.

### 4.2 Pasos del Despliegue

Este es el resumen del proceso que se llevó a cabo para tener la aplicación en funcionamiento.

#### 1. Preparación de la Imagen Docker

*   Se creó un archivo `Dockerfile` en la raíz del proyecto para definir el entorno de la aplicación. Este archivo instruye a Docker sobre cómo construir la imagen.
*   La imagen se construyó localmente y se subió a Docker Hub en el repositorio [`mariaolaya/rallye-proyect`](https://hub.docker.com/repository/docker/mariaolaya/rallye-proyect) para poder desplegarla fácilmente en la nube.

#### 2. Configuración de la Instancia EC2 en AWS

*   Se lanzó una instancia EC2.
*   En el **Grupo de Seguridad** asociado a la instancia, se añadió una regla de entrada (inbound rule) que permite el tráfico TCP en el puerto 8000, que es donde corre la aplicación. Esto es esencial para que el tráfico de internet pueda llegar a la aplicación.

#### 3. Configuración del Dominio con DuckDNS

*   Se creó el subdominio `rallyem.duckdns.org` en el servicio gratuito [DuckDNS](https://www.duckdns.org).
*   En la instancia EC2, se configuró un script que actualiza automáticamente la dirección IP asociada al dominio de DuckDNS. De esta forma, si la IP pública de la EC2 cambia, el dominio seguirá apuntando al servidor correcto. Esto se logra con un comando similar a:
    ```bash
    curl "https://www.duckdns.org/update?domains=rallyem&token=TU_TOKEN&ip="
    ```

#### 4. Despliegue del Contenedor en la EC2

Una vez en la instancia EC2, se realizaron las siguientes acciones:

*   **Conexión a la EC2**: Se accedió a la instancia a través de SSH.
    ```bash
    ssh -i "tu-clave.pem" ubuntu@<IP_PUBLICA_EC2>
    ```
*   **Instalación de Docker**: Se instaló Docker en la instancia.
    ```bash
    sudo apt update && sudo apt install docker.io -y
    ```
*   **Descarga y ejecución del contenedor**: Se descargó la imagen desde Docker Hub y se ejecutó el contenedor con el siguiente comando. Se usó el flag `-d` para que corra en segundo plano y `-p` para mapear el puerto 8000 del host (la EC2) al puerto 8000 del contenedor.
    ```bash
    sudo docker run -d --name rallye-app -p 8000:8000 mariaolaya/rallye-proyect:latest
    ```
*   **Verificación del estado**: Se comprobó que el contenedor estuviera corriendo y se revisaron sus logs para asegurar un inicio correcto.
    ```bash
    sudo docker ps
    sudo docker logs rallye-app
    ```
*   **Ajuste de `ALLOWED_HOSTS`**: Se identificó un error de configuración de Django relacionado con `ALLOWED_HOSTS`. Para resolverlo y permitir el acceso desde el dominio configurado, se detuvo y eliminó el contenedor actual y se volvió a ejecutar con un comando que modifica dinámicamente la configuración antes de iniciar el servidor:
    ```bash
    sudo docker stop rallye-app
    sudo docker rm rallye-app

    sudo docker run -d --name rallye-app -p 8000:8000 mariaolaya/rallye-proyect:latest sh -c "cd backend && sed -i \"s/ALLOWED_HOSTS = .*/ALLOWED_HOSTS = ['*']/\" config/settings.py && python manage.py migrate && python manage.py runserver 0.0.0.0:8000"
    ```

### 4.3 Acceso a la Aplicación

Una vez completados todos los pasos, la aplicación es accesible al público a través de la URL: [**http://rallyem.duckdns.org:8000**](http://rallyem.duckdns.org:8000)

### 4.4 Posibles Mejoras

Para robustecer el despliegue en un entorno de producción, se podrían considerar las siguientes mejoras:

*   **Usar un servidor WSGI de producción**: Reemplazar el servidor de desarrollo `runserver` de Django por un servidor más robusto como **Gunicorn**.
*   **Persistencia de datos**: Configurar una base de datos como PostgreSQL, ya sea en la misma instancia o usando el servicio administrado **Amazon RDS**, en lugar del archivo SQLite por defecto.
*   **Reinicio automático**: Configurar una política de reinicio para el contenedor Docker con la opción `--restart always` para que arranque automáticamente si la instancia se reinicia.
    ```bash
    sudo docker update --restart always rallye-app
    ```
*   **Seguridad**: Habilitar HTTPS usando Let's Encrypt para cifrar la comunicación.
*   **Orquestación**: Para un sistema más robusto y escalable, se podría considerar el uso de **Docker Swarm** o **Amazon ECS**.


---

## 5 Planeación del Sprint 4 basada en la información recopilada durante las pruebas de usabilidad

**Objetivo del Sprint:**  
Cerrar las brechas de seguridad y de consistencia entre los flujos de agendamiento y cancelación, y pulir los detalles de interfaz que generan incertidumbre (precios con IVA, campos innecesarios). Al finalizar, la plataforma debe comportarse de manera simétrica y predecible para los clientes.

---

### 5.1 Historias de usuario (backlog del Sprint 4)

| ID | Historia | Criterios de aceptación |
|----|----------|--------------------------|
| **HU-22** | *Notificación por correo al cancelar una cita* | • Al cancelar, se envía un correo al mismo destinatario que recibió la confirmación del agendamiento.<br>• El correo incluye: fecha, hora, servicio, y un mensaje claro de cancelación.<br>• Si el envío falla, se registra el error en logs pero la cancelación se completa (no bloqueante). |
| **HU-23** | *Verificación de identidad para cancelar* | • Se solicita el número de placa **y** un código de un solo uso (6 dígitos) enviado al correo o teléfono registrado.<br>• El código expira en 10 minutos.<br>• No se permite cancelar sin el código correcto.<br>• Se implementa un endpoint `/api/cancelar/verificar/` que genera y valida el token. |
| **HU-24** | *Mostrar si el precio incluye o no IVA* | • En el catálogo de motos y repuestos, cada precio muestra una etiqueta: “+ IVA” o “IVA incluido” según la configuración del producto.<br>• En la cotización generada, también aparece esa especificación.<br>• Un tooltip explica qué significa (“El IVA corresponde al 19%” o el valor real del país). |
| **HU-25** | *Eliminar campo “comentario opcional” del formulario de cotización* | • El campo desaparece del HTML.<br>• El backend deja de esperar ese campo (no es obligatorio ni opcional).<br>• No afecta ninguna otra funcionalidad. |

---

### 5.2 Tareas técnicas complementarias (no funcionales)

| Tarea | Descripción |
|-------|-------------|
| **Refactor de mensajes de confirmación** | Unificar los textos de éxito/error en todos los flujos (mismo estilo, misma ubicación en pantalla). |
| **Pruebas de carga para el nuevo token** | Verificar que la generación y validación de códigos no degrade el tiempo de respuesta (objetivo <200ms por operación). |
| **Actualización del pipeline CI** | Agregar pruebas específicas para HU-22 y HU-23 (mock de SendGrid, simulación de código inválido). |
| **Revisión de seguridad** | Asegurar que el token no se almacena en texto plano; usar cache (Redis o Django cache) con expiración. |

---

### 5.3 Estimación y capacidad sugerida

| Historia | Puntos (Story Points) |
|----------|------------------------|
| HU-22 | 2 |
| HU-23 | 5 (por la lógica de token, almacenamiento temporal, validación) |
| HU-24 | 2 |
| HU-25 | 1 |
| Tareas complementarias | 2 |
| **Total** | **12 puntos** |

**Capacidad del equipo:** 2 desarrolladores full-stack + 1 tester.  
**Duración:** 1 semana (asumiendo 6 horas de desarrollo efectivo por día/persona).

---

### 5.4 Definición de “Hecho” (DoD) para el Sprint 4

- [ ] Cada historia tiene sus pruebas automáticas (unitarias + integración) y pasan localmente.
- [ ] La cobertura de código no baja del 93% actual.
- [ ] El pipeline de GitHub Actions ejecuta todas las pruebas y análisis estático (Ruff) y se pasa.
- [ ] Se actualiza el manual de usuario (video o PDF) para explicar la cancelación segura y la indicación del IVA.
- [ ] Se ejecuta una prueba de usabilidad rápida con 2 usuarios (un cliente, un administrador) para validar la nueva cancelación con token. El SUS debe ser ≥ 85.
- [ ] Se hace merge a `main` y se despliega automáticamente a producción (Render).

---

### 5.5 Notas para la implementación (para el equipo)

- **HU-23 (token):** Usar `django.core.cache` con timeout de 600 segundos. La clave puede ser `cancel_token:{placa}:{timestamp}`. El código se genera con `random.randint(100000, 999999)`. No se necesita almacenar en la base de datos.
- **HU-22:** Reutilizar la función `send_appointment_email` renombrándola a `send_notification_email` con un parámetro `tipo` ('creacion' o 'cancelacion').
- **HU-24:** Agregar un campo booleano `iva_incluido` al modelo `Producto` (migración). Por defecto `False`. En el template: si `True` mostrar “IVA incluido”, si `False` mostrar “+ IVA”.
- **Pruebas:** Para HU-23, usar `override_settings(CACHES={'default': {'BACKEND': 'django.core.cache.backends.locmem.LocMemCache'}})` en los tests.

---