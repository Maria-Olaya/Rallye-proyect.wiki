## 1. Caso de Negocio

### 1.1 Finanzas

#### Presupuesto Pre-Operación

---

##### Contexto operativo del proyecto

Software Solutions opera bajo un modelo de trabajo **híbrido**, con predominio remoto. Los integrantes del equipo desarrollan sus actividades cotidianas desde sus ubicaciones habituales, haciendo uso de herramientas digitales de comunicación, gestión de código y diseño colaborativo que no requieren presencia física continua. 

Para las reuniones que requieren mayor profundidad, validación funcional con el cliente o toma de decisiones colectivas, el equipo contempla sesiones presenciales periódicas apoyadas en el uso de un **espacio de coworking en la ciudad de Medellín**. Este tipo de espacio ofrece infraestructura profesional de forma flexible y sin el costo fijo de un arrendamiento mensual permanente. Las sesiones virtuales, por su parte, cubren el seguimiento continuo del avance, la sincronización del equipo entre sprints y las reuniones de retroalimentación de menor complejidad, que no requieren coincidir físicamente.

Esta configuración define directamente la estructura de costos del presupuesto: los rubros no contemplan arrendamiento de oficina fija ni desplazamientos diarios, sino los recursos mínimos necesarios para sostener una operación remota profesional durante la etapa pre-operacional, complementada con los desplazamientos puntuales que sí se justifican por su impacto en la calidad del trabajo colaborativo y la relación con el cliente.

---

##### Presupuesto Pre-Operación

El presupuesto pre-operacional de Software Solutions se proyecta sobre un horizonte de **tres meses**, porque en ese periodo se concentran las actividades mínimas necesarias para poner en marcha una capacidad real de desarrollo: análisis de necesidades, levantamiento de requerimientos, definición funcional, desarrollo iterativo, pruebas e implementación inicial del MVP. En otras palabras, no se trata solo de "programar", sino de cubrir el ciclo básico que necesita una empresa emergente para transformar una necesidad del cliente en una primera solución funcional. 

**Nota sobre la expresión "No aplica" en la columna de costo unitario:** esta expresión se utiliza cuando un rubro agrupa varios ítems con costos unitarios distintos entre sí, por lo que no existe un único valor que los represente a todos. En esos casos, el costo unitario de cada ítem se detalla en la tabla de desglose correspondiente al rubro.

---

##### Cuadro resumen

| **RUBROS** | **UNIDAD** | **COSTO UNITARIO** | **CANTIDAD** | **SUBTOTAL** |
|---|---|---|---|---|
| **PERSONAL** | Mes | No aplica* | 5 cargos × 3 meses | $41.818.779 |
| **EQUIPOS** | Unidad | No aplica* | 15 ítems | $14.969.000 |
| **LICENCIAS / ACTIVOS DIG.** | Serv./Registro | Ver detalle | 5 ítems | $129.120 |
| **TRANSPORTE** | Viaje | $7.640 | 15 viajes | $114.600 |
| **PROPIEDAD INTELECTUAL** | Trámite | No aplica* | 2 trámites | $1.348.500 |
| **PUBLICIDAD** | Campaña | $100.000 | 3 campañas | $300.000 |
| **TOTAL** | | | | **$58.679.999** |

**Operación matemática del total general:**

$41.818.779 + $14.969.000 + $129.120 + $114.600 + $1.348.500 + $300.000 = **$58.679.999**

---

#### 1.1.1 Personal

El rubro de personal es el más alto del presupuesto porque, en una empresa de software, el principal factor de producción no es la maquinaria sino el talento humano. Software Solutions no vende un producto físico; vende capacidad de análisis, diseño, construcción y validación de soluciones digitales. Por esa razón, el costo más importante es el del equipo de trabajo.

Para representar de manera realista la estructura mínima de una empresa emergente de desarrollo de software, se proyectan cinco cargos principales: líder de proyecto, desarrollador backend, desarrollador frontend, ingeniero de software con apoyo fullstack y QA analyst. 
Los valores salariales fueron consultados en la plataforma **Computrabajo** (co.computrabajo.com), que publica salarios medios por cargo en Colombia con base en ofertas laborales activas y datos reportados por trabajadores del sector. 

| **Ítem** | **Fuente** | **Costo unit./mes** | **Meses** | **Subtotal** |
|---|---|---|---|---|
| Líder de proyecto | Computrabajo — [co.computrabajo.com/salarios/lider-de-proyecto](https://co.computrabajo.com/salarios/lider-de-proyecto) | $2.967.028 | 3 | $8.901.084 |
| Desarrollador backend | Computrabajo — [co.computrabajo.com/salarios/desarrollador-backend](https://co.computrabajo.com/salarios/desarrollador-backend) | $2.700.000 | 3 | $8.100.000 |
| Desarrollador frontend | Computrabajo — [co.computrabajo.com/salarios/desarrolladora-web](https://co.computrabajo.com/salarios/desarrolladora-web) | $2.517.615 | 3 | $7.552.845 |
| Ingeniero de software / fullstack | Computrabajo — [co.computrabajo.com/salarios/desarrollador-software](https://co.computrabajo.com/salarios/desarrollador-software) | $3.172.366 | 3 | $9.517.098 |
| QA analyst | Computrabajo — [co.computrabajo.com/salarios/qa-analyst](https://co.computrabajo.com/salarios/qa-analyst) | $2.582.584 | 3 | $7.747.752 |
| **Total personal** | | | | **$41.818.779** |

##### Cálculo y sustento detallado por cargo

**Líder de proyecto:**
Computrabajo reporta un salario medio de $2.967.028 por mes para este cargo en Colombia. El líder de proyecto asume la coordinación general del equipo, la gestión de sprints bajo metodología Scrum, la comunicación con el Product Owner y la toma de decisiones estratégicas sobre el alcance funcional del producto. Es el cargo con mayor responsabilidad transversal dentro de la estructura del equipo, ya que debe articular los frentes técnico, funcional y de relación con el cliente de manera simultánea.
Fuente: [co.computrabajo.com/salarios/lider-de-proyecto](https://co.computrabajo.com/salarios/lider-de-proyecto)
Operación: $2.967.028 × 3 meses = **$8.901.084**

**Desarrollador backend:**
El salario medio visible en ofertas laborales de Computrabajo para perfil backend junior-intermedio en Colombia se sitúa en torno a $2.700.000 por mes. El desarrollador backend es responsable de la construcción de la lógica del servidor, los modelos de datos, las APIs que alimentan la plataforma y la conexión con la base de datos.
Fuente: [co.computrabajo.com/salarios/desarrollador-backend](https://co.computrabajo.com/salarios/desarrollador-backend)
Operación: $2.700.000 × 3 meses = **$8.100.000**

**Desarrollador frontend:**
Computrabajo reporta un salario medio de $2.517.615 por mes para desarrollador web. El desarrollador frontend construye las interfaces que interactúan directamente con el usuario final. La calidad de este trabajo determina en gran medida la experiencia del usuario con la plataforma, por lo que no es un perfil prescindible ni reemplazable fácilmente por el resto del equipo.
Fuente: [co.computrabajo.com/salarios/desarrolladora-web](https://co.computrabajo.com/salarios/desarrolladora-web)
Operación: $2.517.615 × 3 meses = **$7.552.845**

**Ingeniero de software / fullstack:**
Computrabajo reporta un salario medio de $3.172.366 por mes para desarrollador de software. Este es el cargo con el salario más alto del equipo, justificado por la amplitud de su responsabilidad: apoya tanto en backend como en frontend, se encarga de la integración entre módulos, vela por la arquitectura general del sistema y actúa como soporte técnico para resolver bloqueos que surjan durante el desarrollo iterativo. En un equipo pequeño, contar con un perfil fullstack es especialmente valioso porque reduce la dependencia de un único especialista por capa tecnológica y hace posible absorber fluctuaciones en la carga de trabajo entre sprints.
Fuente: [co.computrabajo.com/salarios/desarrollador-software](https://co.computrabajo.com/salarios/desarrollador-software)
Operación: $3.172.366 × 3 meses = **$9.517.098**

**QA analyst:**
Computrabajo reporta un salario medio de $2.582.584 por mes para este rol. El analista de calidad es responsable de diseñar y ejecutar pruebas funcionales sobre cada sprint entregado, documentar los errores encontrados y verificar que las funcionalidades desarrolladas responden a los requerimientos definidos durante el levantamiento inicial. Su presencia es indispensable para garantizar que el MVP entregado sea funcional y coherente con lo acordado con el cliente: sin un perfil dedicado a la calidad, los errores se acumulan entre iteraciones y el costo de corregirlos crece exponencialmente a medida que avanza el proyecto.
Fuente: [co.computrabajo.com/salarios/qa-analyst](https://co.computrabajo.com/salarios/qa-analyst)
Operación: $2.582.584 × 3 meses = **$7.747.752**

**Verificación de la suma total del rubro:**
$8.901.084 + $8.100.000 + $7.552.845 + $9.517.098 + $7.747.752 = **$41.818.779**

---

#### 1.1.2 Equipos

El rubro de equipos contempla la dotación de cinco puestos de trabajo completos. No basta con registrar "computadores" como ítem genérico; es necesario justificar qué equipo se selecciona, por qué ese equipo específico y por qué sus características técnicas son suficientes y adecuadas para una empresa de desarrollo de software. 

Se selecciona como equipo principal el **Lenovo IdeaPad Slim 3 con procesador AMD Ryzen 5, 16 GB de RAM y 512 GB de almacenamiento SSD**, publicado en el portal de Éxito a un precio de $2.899.000. Esta configuración es adecuada para desarrollo web profesional sin incurrir en costos de gama alta que no se justifican en esta etapa. La selección de 16 GB de RAM no es caprichosa: el equipo de desarrollo debe ejecutar simultáneamente un editor de código como Visual Studio Code, un navegador web con múltiples pestañas abiertas para documentación técnica y pruebas en el entorno de desarrollo, terminales de sistema, cliente Git para control de versiones, servidor de desarrollo local que simule el entorno de producción y herramientas de diseño colaborativo como Figma. Con 8 GB de RAM esa carga genera cuellos de botella visibles que se traducen en lentitud, cierres inesperados de aplicaciones y pérdida de tiempo en cada sesión de trabajo. La elección de 16 GB garantiza que el equipo pueda operar con fluidez en todas esas condiciones concurrentes.

El procesador AMD Ryzen 5 ofrece rendimiento sólido para tareas de compilación, ejecución de servidores locales y procesamiento paralelo de procesos, con una relación costo-rendimiento superior a opciones equivalentes de otras marcas en el mismo rango de precio. El almacenamiento SSD de 512 GB asegura tiempos de carga y respuesta rápidos tanto del sistema operativo como de los entornos de desarrollo, reduciendo los tiempos muertos entre tareas.

El mouse y la diadema con micrófono no son accesorios opcionales en este contexto. Dado que el modelo de operación es predominantemente remoto, la **diadema con micrófono** es un elemento de trabajo esencial para reuniones virtuales con el equipo y con el Product Owner, sesiones de levantamiento de requerimientos por videollamada, revisiones de sprint en formato digital y cualquier comunicación síncrona que reemplace el encuentro presencial. Operar sin diadema en un equipo técnico remoto implica depender del micrófono ambiente del portátil, lo que degrada significativamente la calidad del audio en reuniones y genera fricciones que afectan la comunicación. El **mouse** mejora la precisión y la ergonomía en jornadas prolongadas de desarrollo, especialmente en tareas de diseño de interfaces, revisión de código y navegación entre múltiples ventanas, reduciendo la fatiga acumulada y los errores derivados de la imprecisión del touchpad en sesiones extendidas.

| **Ítem** | **Fuente** | **Costo unitario** | **Cant.** | **Subtotal** |
|---|---|---|---|---|
| Lenovo IdeaPad Slim 3, Ryzen 5, 16 GB RAM, 512 GB SSD | Éxito — [exito.com](https://www.exito.com/portatil-lenovo-ip-slim-3-15abr8-amd-r7-7730u-ram-16gb-ddr4-512gb-ssd-grey-104179127-mp/p) | $2.899.000 | 5 | $14.495.000 |
| Mouse Logitech M90 | Logitech Store Colombia — [logitechstore.com.co](https://www.logitechstore.com.co/products/mco-2425760826-mouse-usb-con-cable-logitech-m90-comodo-diseno-ambidiestro-jm?_pos=1&_psq=Mouse+Logitech+M90&_ss=e&_v=1.0) | $24.900 | 5 | $124.500 |
| Diadema con micrófono Logitech H111 | Logitech Store Colombia — [logitechstore.com.co](https://www.logitechstore.com.co/products/mco-1436125447-auriculares-multidispositivo-logitech-h111-con-microfono-jm?srsltid=AfmBOor-80sfTQKWX4Yz_Wx1u3BPw3W6MC1XFBGY9Kt_lPR_PzYsS9ki) | $69.900 | 5 | $349.500 |
| **Total equipos** | | | | **$14.969.000** |

##### Cálculo detallado por ítem

**Portátiles Lenovo IdeaPad Slim 3:**
$2.899.000 × 5 unidades = **$14.495.000**
Fuente: portal de Éxito Colombia — exito.com. Precio publicado en la sección de computadores portátiles para el modelo referenciado.

**Mouse Logitech M90:**
$24.900 × 5 unidades = **$124.500**
Fuente: logitechstore.com.co — precio publicado en la tienda oficial de Logitech Colombia para el modelo M90, mouse con cable de uso general apto para jornadas de trabajo continuo.

**Diadema con micrófono Logitech H111:**
$69.900 × 5 unidades = **$349.500**
Fuente: logitechstore.com.co — precio publicado en la tienda oficial de Logitech Colombia para el modelo H111, diadema estéreo con micrófono plegable diseñada para trabajo y comunicación en entornos de oficina y remoto.

**Verificación de la suma total del rubro:**
$14.495.000 + $124.500 + $349.500 = **$14.969.000**

---

#### 1.1.3 Licencias y Activos Digitales

Este rubro agrupa dos categorías con naturalezas distintas pero complementarias: las herramientas de software necesarias para el proceso de desarrollo (licencias) y los recursos de infraestructura digital que permiten que la solución desarrollada opere y sea accesible en internet (activos digitales). Ambas se presentan en el mismo rubro porque comparten el carácter de recursos intangibles indispensables para la operación tecnológica de la empresa.

##### Licencias de software

En la etapa inicial, varias herramientas estratégicas para el desarrollo de software pueden utilizarse en su versión gratuita sin comprometer la calidad ni la capacidad operativa básica del equipo. Esto no significa que estas herramientas sean de segunda categoría; significa que sus planes gratuitos están diseñados precisamente para equipos pequeños y proyectos en etapa inicial, y cubren con amplitud las necesidades de una empresa emergente como Software Solutions. Cada cero en la columna de costo está sustentado en la política de precios oficial de cada plataforma, no asumido sin verificación.

| **Herramienta** | **Justificación y fuente** | **Costo unit.** | **Cant.** | **Subtotal** |
|---|---|---|---|---|
| GitHub Free | Plan Free publicado en $0 USD/mes — [github.com/pricing](https://github.com/pricing) | $0 | 1 | $0 |
| Figma Starter / Free | Plan gratuito disponible sin restricciones para equipos pequeños — [figma.com/pricing](https://www.figma.com/pricing) | $0 | 1 | $0 |
| Visual Studio Code | Editor de código abierto y gratuito de Microsoft — [code.visualstudio.com](https://code.visualstudio.com) | $0 | 1 | $0 |
| **Total licencias** | | | | **$0** |

**Sustento detallado por herramienta:**

**GitHub Free:**
La plataforma GitHub ofrece un plan gratuito que incluye repositorios públicos y privados ilimitados, colaboración entre integrantes del equipo, historial completo de versiones del código, integración con herramientas de despliegue y funcionalidades básicas de GitHub Actions para automatización de flujos de trabajo. Para una empresa en etapa pre-operacional con un equipo de cinco personas trabajando en un proyecto inicial, este plan cubre completamente las necesidades de control de versiones, revisión de código entre pares y colaboración distribuida. El plan de pago (GitHub Team, a $4 USD por usuario al mes) agrega funcionalidades avanzadas de administración que no son necesarias en esta fase, por lo que el plan gratuito es la elección correcta.
Fuente verificada: [github.com/pricing](https://github.com/pricing)

**Figma Starter (Free):**
Figma ofrece un plan gratuito denominado Starter que permite a equipos pequeños crear, compartir, editar y colaborar en tiempo real sobre prototipos, flujos de usuario, wireframes y componentes visuales. En la etapa pre-operacional, donde el diseño de interfaces y la definición funcional de los módulos de la plataforma representan una actividad central, este plan cubre todas las necesidades del equipo sin requerir inversión en licencia. El plan de pago (Figma Professional) añade funcionalidades de organización avanzada de proyectos que no resultan necesarias para el alcance actual.
Fuente verificada: [figma.com/pricing](https://www.figma.com/pricing)

**Visual Studio Code:**
VS Code es un editor de código fuente de código abierto desarrollado y distribuido gratuitamente por Microsoft bajo licencia MIT. No genera ningún costo de licencia bajo ninguna condición de uso, incluyendo uso comercial y empresarial. Es el editor más utilizado en la industria del desarrollo de software a nivel global, cuenta con un ecosistema extenso de extensiones gratuitas para múltiples lenguajes y frameworks, y es ampliamente compatible con los flujos de trabajo de equipos que usan Git, Node.js, Python, bases de datos y herramientas de despliegue en la nube.
Fuente verificada: [code.visualstudio.com](https://code.visualstudio.com)

##### Activos digitales

Aquí se incluyen los recursos que sí tienen costo directo y que son indispensables para que la plataforma desarrollada pueda existir, probarse y ser validada en un entorno real de internet. Sin dominio y sin hosting, la solución permanece únicamente en el entorno local de desarrollo y no puede ser evaluada por el cliente ni accedida por usuarios reales, lo que impediría cualquier proceso de validación funcional del MVP.

| **Ítem** | **Fuente y cálculo** | **Costo unit.** | **Meses/Cant.** | **Subtotal** |
|---|---|---|---|---|
| Dominio .com (1 año) | Namecheap: $11,28 USD/año × $4.000 COP/USD — [namecheap.com](https://www.namecheap.com) | $45.120 | 1 | $45.120 |
| Hosting Render Starter (3 meses) | Render.com: $7 USD/mes × $4.000 COP/USD — [render.com/pricing](https://render.com/pricing) | $28.000/mes | 3 | $84.000 |
| **Total activos digitales** | | | | **$129.120** |

**Sustento detallado por ítem:**

**Dominio .com — 1 año:**
El dominio es la dirección web bajo la cual operará la plataforma de Software Solutions en internet. Un dominio .com registrado en Namecheap tiene un costo anual de $11,28 USD según los precios publicados en su portal oficial. Namecheap es uno de los registradores de dominios más reconocidos a nivel global, con precios competitivos y una interfaz de administración clara. La tasa de conversión utilizada para este presupuesto es de $4.000 COP por dólar estadounidense, valor adoptado como referencia interna para estandarizar todas las conversiones del presupuesto y declarado explícitamente para que sea verificable y auditable.
Fuente: [namecheap.com](https://www.namecheap.com)
Operación: $11,28 USD × $4.000 COP/USD = **$45.120 COP**

**Hosting en Render — Plan Starter (3 meses):**
Render es una plataforma de hosting en la nube que ofrece un plan Starter con precio publicado de $7 USD por mes. Este plan permite desplegar aplicaciones web, conectar bases de datos básicas y operar con una disponibilidad suficiente para la etapa de validación del MVP. Render fue seleccionado sobre otras alternativas porque combina facilidad de despliegue, soporte para múltiples lenguajes y frameworks, y un precio mensual razonable para una empresa en etapa inicial. Aplicando la tasa de conversión interna de $4.000 COP/USD: $7 USD × $4.000 = $28.000 COP por mes. Para los tres meses del periodo pre-operacional: $28.000 × 3 = $84.000 COP.
Fuente: [render.com/pricing](https://render.com/pricing)
Operación: $7 USD/mes × $4.000 COP/USD = $28.000 COP/mes × 3 meses = **$84.000 COP**

**Verificación de la suma total del rubro:**
Licencias ($0) + Dominio ($45.120) + Hosting 3 meses ($84.000) = **$129.120**

---

#### 1.1.4 Transporte

Dado que Software Solutions opera bajo un modelo híbrido con predominio remoto, no se presupuestan desplazamientos diarios ni arrendamiento de espacio de oficina fijo. Sin embargo, la etapa pre-operacional contempla reuniones periódicas de coordinación, seguimiento y validación con el cliente, algunas de las cuales se realizan de manera presencial para aprovechar la riqueza del encuentro físico en momentos clave del proceso de desarrollo.

##### Estructura de reuniones durante los tres meses

A lo largo de los tres meses del periodo pre-operacional, el equipo realiza un total de **seis reuniones**, distribuidas de la siguiente manera:

**Tres reuniones virtuales:** se realizan a través de plataformas de videollamada y no generan costo de desplazamiento. Estas cubren seguimientos intermedios de sprint, sincronización de avances, retroalimentación de entregables parciales y ajustes menores de requerimientos que no exigen presencia física.

**Tres reuniones presenciales:** se realizan en un espacio de coworking en la ciudad de Medellín, con asistencia de los cinco integrantes del equipo. Estas sesiones se destinan a los momentos de mayor densidad de trabajo colaborativo: la reunión de inicio del proyecto y levantamiento de requerimientos con el Product Owner, la revisión de la arquitectura funcional y prototipo del sistema, y la validación final del MVP antes de la entrega. En estos momentos, la presencialidad reduce drásticamente el riesgo de malentendidos, agiliza la toma de decisiones conjuntas y fortalece la relación de trabajo entre el equipo y el cliente.

##### Cálculo del costo de transporte

Como referencia tarifaria se adopta la **tarifa Frecuente del Metro de Medellín para 2026**, publicada en $3.820 por trayecto. Esta tarifa es la más representativa para desplazamientos dentro del área metropolitana de Medellín, ciudad donde se ubica el equipo de trabajo. El viaje de ida y vuelta por persona equivale a dos trayectos: $3.820 × 2 = **$7.640 por persona por reunión**.
Fuente: [metrodemedellin.gov.co](https://www.metrodemedellin.gov.co)

Cada reunión presencial involucra a los **cinco integrantes** del equipo. Por lo tanto, el costo de desplazamiento por reunión presencial es: $7.640 × 5 personas = **$38.200 por reunión presencial**.

Con tres reuniones presenciales durante los tres meses: $38.200 × 3 reuniones = **$114.600**.

##### Cálculo consolidado

Trayecto ida y vuelta por persona: $3.820 × 2 = $7.640
Personas por reunión: 5
Costo por reunión presencial: $7.640 × 5 = $38.200
Número de reuniones presenciales: 3
Total: $38.200 × 3 = **$114.600**

Las tres reuniones virtuales no generan costo de desplazamiento y por tanto no se registran en este rubro.

---

#### 1.1.5 Registro de Propiedad Intelectual

Este rubro protege los activos intangibles de la empresa desde su etapa inicial. En el caso de Software Solutions hay dos elementos que requieren protección jurídica diferenciada: el software desarrollado como producto tecnológico y la marca de la empresa como identidad comercial. Cada uno tiene un tratamiento legal distinto y, en consecuencia, un costo distinto. Presupuestar la protección de estos activos desde la fase pre-operacional no es un gasto superfluo ni un trámite meramente formal: es una inversión que garantiza que tanto el producto construido como el nombre comercial de la empresa queden amparados legalmente antes de salir al mercado, previniendo conflictos de propiedad que podrían resultar costosos de resolver en una etapa posterior.

| **Ítem** | **Fuente y justificación** | **Costo unit.** | **Cant.** | **Subtotal** |
|---|---|---|---|---|
| Registro de software (DNDA) | Trámite totalmente gratuito — [derechodeautor.gov.co](https://derechodeautor.gov.co/es/otros/software) | $0 | 1 | $0 |
| Registro de marca 'Software Solutions' (SIC) | Tasa oficial SIC 2026, una clase — [signa.com.co/precios](https://signa.com.co/precios) | $1.348.500 | 1 | $1.348.500 |
| **Total propiedad intelectual** | | | | **$1.348.500** |

##### Sustento detallado por trámite

**Registro de software ante la DNDA:**
La Dirección Nacional de Derecho de Autor (DNDA) indica expresamente en su portal oficial que el trámite de registro de obras de software es **totalmente gratuito**. El registro otorga al titular una prueba jurídica de la fecha de creación del software y protege los derechos patrimoniales y morales sobre el producto desarrollado, sin costo de tasa ni de trámite. Dado que la plataforma construida para Rallye Motor's constituye un activo original creado por el equipo de Software Solutions, su registro es una medida básica y cero-costo de protección que toda empresa de desarrollo debería contemplar desde su primera entrega. El trámite se realiza directamente en el portal de la DNDA con los archivos del código fuente y la documentación técnica del sistema.
Fuente: [derechodeautor.gov.co/es/otros/software](https://derechodeautor.gov.co/es/otros/software)
Operación: $0

**Registro de marca 'Software Solutions' ante la SIC:**
Para 2026, la tasa oficial de la Superintendencia de Industria y Comercio (SIC) por solicitud de registro de una marca en una clase del nomenclátor de Niza asciende a $1.348.500. El registro de marca protege el nombre comercial de la empresa ante usos no autorizados por parte de terceros, y es una condición necesaria para que Software Solutions pueda operar con identidad comercial protegida en el mercado colombiano. Sin registro de marca, cualquier tercero podría adoptar el mismo nombre comercial o uno similar sin que la empresa cuente con herramientas jurídicas suficientes para oponerse. El valor de la tasa es verificable a través de plataformas especializadas en propiedad industrial que publican y actualizan las tarifas vigentes de la SIC.
Fuente: [signa.com.co/precios](https://signa.com.co/precios)
Operación: $1.348.500 × 1 trámite = **$1.348.500**

**Verificación de la suma total del rubro:**
$0 + $1.348.500 = **$1.348.500**

---

#### 1.1.6 Publicidad

Meta Ads (Facebook e Instagram) no establece una tarifa fija obligatoria para los anunciantes, sino que funciona mediante un modelo de subasta en el que el anunciante define si trabajará con presupuesto diario o con presupuesto total de campaña, y la plataforma distribuye ese presupuesto de acuerdo con los objetivos de optimización configurados. Por tanto, no existe un precio oficial de catálogo equivalente al de un dominio o un portátil. Lo que sí es posible es estructurar un plan de pauta con presupuesto interno definido por la empresa, seleccionando los formatos, canales y objetivos más pertinentes para su etapa inicial.
Fuente de referencia sobre el modelo de precios de Meta Ads: [facebook.com/business/help/214319341922580](https://www.facebook.com/business/help/214319341922580)

Software Solutions define una estrategia de publicidad digital inicial orientada al reconocimiento de marca y a la generación de primeros contactos comerciales con el segmento de pequeñas y medianas empresas regionales. La estrategia se ejecuta mediante **tres campañas mensuales de $100.000 cada una**, una por mes durante el periodo pre-operacional, distribuidas de manera progresiva para acompañar el avance del proyecto y la madurez comunicacional de la empresa.

##### Campaña 1 — Reconocimiento de marca (mes 1)

**Canal:** Redes sociales
**Formato:** imagen estática acompañada de texto corto que presenta al equipo, la propuesta de valor de Software Solutions y el tipo de clientes al que se dirige la empresa.
**Objetivo de campaña:** visibilidad inicial entre empresas, gerentes y administradores del área metropolitana de Medellín que gestionan operaciones con procesos manuales o fragmentados.
**Segmentación propuesta:** por cargo (gerente, administrador, coordinador de operaciones), sector (servicios, comercio, distribución) e intereses relacionados con gestión empresarial, productividad y tecnología.
**Presupuesto:** $100.000.
**Justificación:** Este es el primer punto de contacto del negocio con su audiencia potencial. Una pauta de bajo presupuesto pero correctamente segmentada es suficiente para generar primeras impresiones cualificadas entre tomadores de decisión en pymes regionales. 

##### Campaña 2 — Demostración del caso de uso (mes 2)

**Canal:** Instagram y Facebook Ads.
**Formato:** carrusel de imágenes o video corto mostrando cómo funciona la plataforma desarrollada para Rallye Motor's como ejemplo de una solución real, concreta y funcional.
**Objetivo de campaña:** generar interés entre potenciales clientes que reconocen en el caso de Rallye Motor's un problema similar al que enfrentan en su propia empresa.
**Segmentación propuesta:** similar a la campaña anterior, con refinamiento basado en los datos de interacción generados en el mes 1.
**Presupuesto:** $100.000.
**Justificación:** Mostrar un caso concreto resuelto tiene mayor poder de persuasión que una descripción abstracta del servicio. Esta campaña aprovecha el MVP entregado al primer cliente como evidencia de la capacidad real del equipo, convirtiendo el resultado del proyecto en una herramienta de comunicación comercial. En la etapa inicial de una empresa de servicios tecnológicos, la demostración de un caso real es el argumento más sólido disponible para generar confianza en potenciales clientes.

##### Campaña 3 — Generación de contactos (mes 3)

**Canal:** Redes sociales con formulario de contacto integrado mediante el formato Lead Ads de Meta.
**Formato:** anuncio con llamado a la acción directo orientado a capturar interés específico: "¿Tu empresa necesita ordenar sus procesos digitalmente? Hablemos."
**Objetivo de campaña:** capturar datos de contacto de tomadores de decisión interesados en conocer la propuesta de Software Solutions para iniciar una conversación comercial.
**Segmentación propuesta:** audiencia similar (Lookalike Audience) construida a partir de los perfiles que interactuaron con las campañas anteriores, combinada con una segmentación directa por cargo e intereses.
**Presupuesto:** $100.000.
**Justificación:** Los Lead Ads de Meta permiten que el usuario complete un formulario de contacto sin salir de la aplicación, lo que reduce la fricción del proceso y aumenta significativamente la tasa de respuesta frente a anuncios que redirigen a un sitio web externo. 


| **Ítem** | **Plataforma** | **Costo unit.** | **Cant.** | **Subtotal** |
|---|---|---|---|---|
| Campaña 1 — Reconocimiento de marca (mes 1) | Redes sociales  | $100.000 | 1 | $100.000 |
| Campaña 2 — Demostración caso de uso (mes 2) | Redes sociales  | $100.000 | 1 | $100.000 |
| Campaña 3 — Generación de contactos (mes 3) | Redes sociales| $100.000 | 1 | $100.000 |
| **Total publicidad** | | | | **$300.000** |

##### Nota sobre el valor de las campañas

El valor de $100.000 por campaña no proviene de una tarifa fija publicada por Meta, sino de una **decisión presupuestal interna** de Software Solutions, coherente con el alcance inicial de una empresa emergente y con las posibilidades reales del mercado de pauta digital en Colombia. Meta Ads permite comenzar con presupuestos muy bajos —incluso desde $5.000 COP diarios—, y en el mercado colombiano $100.000 por campaña correctamente segmentada es suficiente para alcanzar un volumen de impresiones cualificadas que justifica la inversión en esta etapa. Esta cifra queda declarada explícitamente para que no se interprete como una tarifa de mercado impuesta externamente, sino como una decisión de asignación presupuestal interna que la empresa puede ajustar en fases posteriores según los resultados obtenidos.

**Verificación de la suma total del rubro:**
$100.000 + $100.000 + $100.000 = **$300.000**

---

#### Conclusión del presupuesto pre-operacional

El presupuesto pre-operacional de Software Solutions asciende a **$58.679.999**, resultado de sumar los seis rubros que componen la estructura de costos de la etapa inicial:

| **Rubro** | **Subtotal** |
|---|---|
| Personal | $41.818.779 |
| Equipos | $14.969.000 |
| Licencias y activos digitales | $129.120 |
| Transporte | $114.600 |
| Propiedad intelectual | $1.348.500 |
| Publicidad | $300.000 |
| **TOTAL** | **$58.679.999** |

**Operación final de verificación:**
$41.818.779 + $14.969.000 + $129.120 + $114.600 + $1.348.500 + $300.000 = **$58.679.999**

La cifra más alta corresponde al rubro de **personal**, lo que es coherente con la naturaleza de una empresa de servicios tecnológicos cuyo principal activo es el talento humano. Le siguen los **equipos**, como infraestructura material mínima e indispensable para producir software de calidad. Los **activos digitales** y la **propiedad intelectual** representan las bases de formalización tecnológica y legal que permiten que la empresa opere y proteja lo que construye. La **publicidad** cierra el ciclo con una estrategia progresiva de tres campañas orientadas a construir visibilidad y generar los primeros contactos comerciales.

El hecho de que las licencias de herramientas de desarrollo representen un costo de $0 no reduce la solidez del presupuesto; por el contrario, refleja una decisión estratégica informada: apoyarse en herramientas de alta calidad y uso extendido en la industria que están disponibles en versiones gratuitas completamente funcionales para equipos pequeños en etapa inicial. Esta decisión libera recursos que se concentran donde realmente se genera valor: el personal técnico y la infraestructura de trabajo.


---

#### 1.1.7 Presupuesto de la Operación

Una vez concluida la etapa pre-operacional y con el MVP desarrollado y validado, el presupuesto operacional recoge los costos necesarios para que Software Solutions funcione mes a mes como empresa activa, atendiendo clientes y sosteniendo su operación de manera continua.

Los costos se dividen en dos categorías: **costos fijos**, que se mantienen con independencia del número de clientes activos, y **costos variables**, que escalan directamente con cada cliente que la empresa incorpora.

---

##### Costos Fijos

Los costos fijos son aquellos que Software Solutions debe asumir con independencia de cuántos proyectos estén en curso o cuántos clientes tenga activos. Representan la base mínima de operación que la empresa necesita sostener para existir y estar disponible comercialmente.

| **Rubro** | **Valor mensual** |
|---|---|
| Hosting corporativo (Render — Starter) | $28.000 |
| Auxilio de conectividad (internet) | $173.750 |
| Coworking (Regus Medellín) | $95.000 |
| Contabilidad (Grupcont) | $139.900 |
| **Total costos fijos mensuales** | **$436.650** |

**Operación de verificación:**
$28.000 + $173.750 + $95.000 + $139.900 = **$436.650 COP/mes**

Adicionalmente, la empresa asume un **pago anual de $45.120 COP** por la renovación del dominio web (.com — Namecheap). Este costo no se incluye en el total mensual porque su naturaleza es anual: ningún registrador de dominios del mercado ofrece planes de pago mensual, por lo que registrarlo como valor mensual representaría una periodicidad que no existe en la realidad. Se declara de forma separada para reflejar con precisión cuándo y cómo ocurre este desembolso.

**Operación:** $11,28 USD × $4.000 COP/USD = **$45.120 COP/año**
Fuente: [namecheap.com/domains/registration/gtld/com/](https://www.namecheap.com/domains/registration/gtld/com/)

---

##### Justificación detallada de costos fijos

###### 1.1.7.1 Hosting corporativo — Render, plan Starter

Lo que Software Solutions necesita alojar de forma permanente en esta etapa es su **propio sitio web corporativo**, que es el canal digital desde el cual la empresa presenta su propuesta de valor, recibe contactos comerciales y construye credibilidad ante potenciales clientes.

Sin un sitio corporativo activo y disponible en internet, la empresa no tiene presencia digital propia ni un punto de referencia al que puedan dirigirse las personas que ven sus campañas de publicidad, reciben una recomendación o buscan información sobre el negocio. En una empresa de servicios tecnológicos, carecer de presencia web propia genera una contradicción evidente con su propuesta de valor.

Se mantiene el plan Starter de Render, publicado a $7 USD por mes, aplicando la tasa de conversión interna de $4.000 COP/USD establecida desde el presupuesto pre-operacional y mantenida de forma consistente en todos los cálculos que involucran valores en dólares.

Fuente: [render.com/pricing](https://render.com/pricing)

**Operación:** $7 USD × $4.000 COP/USD = **$28.000 COP/mes**

Este costo es fijo porque el sitio corporativo debe permanecer activo con independencia del volumen de actividad comercial del mes.

---

###### 1.1.7.2 Dominio web — Namecheap, extensión .com

El dominio corresponde al sitio corporativo de Software Solutions y debe renovarse cada año para mantener la presencia digital de la empresa activa. El registro y renovación de dominios no se comercializa por mes en ningún registrador del mercado; plataformas como Namecheap, GoDaddy, Hostinger y DonWeb operan exclusivamente bajo un modelo de pago anual. Por esa razón este costo se declara con su periodicidad real: un pago único de $45.120 COP una vez al año.

Fuente: [namecheap.com/domains/registration/gtld/com/](https://www.namecheap.com/domains/registration/gtld/com/)

**Operación:** $11,28 USD × $4.000 COP/USD = **$45.120 COP/año**

---

###### 1.1.7.3 Auxilio de conectividad — internet

Software Solutions opera bajo un modelo predominantemente remoto, lo que convierte al internet en el recurso de infraestructura más crítico para el funcionamiento del equipo. Sin conexión estable y con las condiciones técnicas adecuadas no es posible desarrollar código, realizar reuniones virtuales con clientes, desplegar soluciones ni utilizar las herramientas colaborativas del equipo de forma confiable.

Dado que cada integrante contrata y paga su propio servicio de internet desde su hogar, la empresa no puede verificar ni controlar qué plan tiene cada persona. Por esa razón el enfoque correcto es definir un auxilio de conectividad fijo por persona, calculado a partir del costo mínimo de un plan que garantice las condiciones técnicas necesarias para el teletrabajo en desarrollo de software.

Se toma como base el plan de menor precio disponible en Medellín que garantiza condiciones mínimas para teletrabajo: **500 megas de fibra óptica simétrica de LIWA**, publicado a $69.500/mes para estratos 1, 2 y 3. La velocidad simétrica es un requisito técnico justificado para el perfil de trabajo del equipo: las videollamadas, el uso de herramientas como GitHub y Figma, y el despliegue de aplicaciones demandan tanto velocidad de descarga como de carga de forma simultánea.

Fuente: [liwa.co/internet-fibra-hogar/](https://liwa.co/internet-fibra-hogar/)

La empresa reconoce el **50% del valor del plan por persona**, asumiendo que el uso del servicio se divide en partes aproximadamente iguales entre actividad laboral y uso personal del hogar.

**Operación por persona:** $69.500 ÷ 2 = **$34.750 COP/mes**

**Operación total para 5 integrantes:** $34.750 × 5 = **$173.750 COP/mes**

Este costo es fijo porque la conectividad debe garantizarse para los cinco integrantes con independencia del número de proyectos activos en el mes.

---

###### 1.1.7.4 Coworking — Regus Medellín

Aunque Software Solutions opera bajo un modelo predominantemente remoto, el trabajo en equipo de alta densidad y la relación cercana con clientes activos requieren encuentros presenciales periódicos. Reuniones como revisiones de arquitectura, sesiones de retroalimentación con clientes o espacios de coordinación interna tienen mayor calidad y eficiencia cuando se realizan en persona: la comunicación no verbal, la posibilidad de trabajar sobre materiales físicos o pantallas compartidas en el mismo espacio y la dinámica de grupo que se genera presencialmente no tienen equivalente completo en formato virtual.

Se establece **una reunión presencial mensual** como práctica estándar de la empresa. Esta frecuencia responde a una lógica de balance entre el modelo remoto predominante y la necesidad de mantener cohesión de equipo y relación directa con los clientes activos.

Para este propósito se utiliza un espacio de coworking en lugar de una oficina permanente porque el modelo de trabajo de la empresa no justifica presencia física diaria, y arrendar una oficina fija generaría un costo mensual significativamente mayor que no se corresponde con el nivel de uso real que tendría el espacio.

Regus Medellín publica una tarifa de **$95.000 por día** para uso de sala de coworking, con infraestructura de internet, mobiliario y energía incluidos.

Fuente: [regus.com/en-gb/colombia/medellin/coworking](https://www.regus.com/en-gb/colombia/medellin/coworking)

**Operación:** $95.000 × 1 día = **$95.000 COP/mes**

Este costo se clasifica como fijo porque la reunión presencial mensual se planifica como práctica regular del equipo, con independencia del número de clientes activos o proyectos en curso durante ese mes.

---

###### 1.1.7.5 Contabilidad — Grupcont

Toda empresa legalmente constituida en Colombia debe cumplir con obligaciones contables y tributarias periódicas, incluyendo la presentación de declaraciones de renta, IVA y retención en la fuente según corresponda. Gestionar estas obligaciones sin un contador profesional expone a la empresa a errores de registro, sanciones por incumplimiento y sobrecostos futuros que superarían con creces el valor del servicio contable mensual.

Se contrata un servicio contable externo básico orientado a microempresas con Grupcont. El plan publicado por Grupcont para este perfil de empresa inicia en **$139.900/mes**.

Fuente: [grupcont.com](https://grupcont.com)

**Operación:** **$139.900 COP/mes**

Este costo es fijo porque las obligaciones contables y tributarias son periódicas y no dependen del volumen de ventas ni del número de clientes activos en el mes.

---

##### Costos Variables

Los costos variables son aquellos que escalan directamente con el número de clientes activos que Software Solutions atiende. A mayor número de clientes incorporados, mayor es el desembolso mensual total por estos conceptos.

| **Rubro** | **Valor por cliente** |
|---|---|
| Servicios externos — SendGrid | $79.800 |
| Soporte técnico (1 hora por cliente) | $15.341 |
| **Total variable por cliente** | **$95.141** |

**Operación de verificación:** $79.800 + $15.341 = **$95.141 COP por cliente activo por mes**

---

##### Justificación detallada de costos variables

###### 1.1.7.6 Servicios externos — SendGrid

SendGrid es una plataforma de envío de correo electrónico transaccional que permite enviar notificaciones automáticas, confirmaciones de procesos, alertas del sistema y comunicaciones con los usuarios finales de las plataformas desarrolladas. Cualquier solución digital que Software Solutions construya para un cliente puede requerir este tipo de comunicaciones como parte del flujo operativo de la plataforma entregada: confirmaciones de registros, notificaciones de estado de solicitudes, alertas al panel administrativo del cliente o mensajes automáticos disparados por eventos dentro del sistema.

Este costo es variable porque el volumen de correos enviados y la cantidad de plataformas activas escalan directamente con el número de clientes que la empresa tiene en producción.

Fuente: [sendgrid.com/pricing](https://sendgrid.com/pricing)

**Operación:** $19,95 USD × $4.000 COP/USD = **$79.800 COP por cliente activo por mes**

---

###### 1.1.7.7 Soporte técnico

El soporte técnico corresponde a la atención post-entrega que Software Solutions
brinda a cada cliente activo para resolver dudas, ajustes menores o errores
reportados sobre la plataforma entregada.

Para calcular este costo variable se toma como referencia una hora de soporte
por cliente, que multiplicada por el costo hora del desarrollador backend arroja
el valor unitario del rubro.

El costo de esa hora se calcula con base en el **salario del desarrollador
backend**, perfil que asume las tareas de soporte técnico dentro del equipo.
Se utiliza el mismo valor salarial definido en el presupuesto pre-operacional
para mantener consistencia entre los dos documentos financieros del proyecto.

Salario mensual de referencia: $2.700.000 COP
Fuente: [co.computrabajo.com/salarios/desarrollador-backend](https://co.computrabajo.com/salarios/desarrollador-backend)

**Operación horas laborales al mes:** 22 días hábiles × 8 horas/día = **176 horas**

**Operación costo por hora:** $2.700.000 ÷ 176 horas = **$15.341 COP por hora**

Este costo es variable porque escala directamente con el número de clientes
activos: a más clientes, más horas de soporte requeridas mensualmente.

---

##### Conclusión del presupuesto operacional

| **Concepto** | **Valor** |
|---|---|
| Hosting corporativo | $28.000/mes |
| Auxilio de conectividad | $173.750/mes |
| Coworking | $95.000/mes |
| Contabilidad | $139.900/mes |
| **Total costos fijos mensuales** | **$436.650/mes** |
| Dominio web (pago anual) | $45.120/año |
| Costo variable por cliente activo | $95.141/mes |

Los costos fijos mensuales de **$436.650** representan la base mínima que Software Solutions debe sostener cada mes para mantenerse operativa y disponible comercialmente. A estos se suma el pago anual del dominio de **$45.120**, que ocurre una sola vez al año y se gestiona de forma separada por su naturaleza de pago anual.

Los costos variables de **$95.141 por cliente activo** reflejan el costo real de atender a cada cliente adicional una vez que la estructura fija está cubierta. Esta distinción entre fijo y variable permite calcular con precisión el punto de equilibrio de la empresa: el número mínimo de clientes activos que se necesita para que los ingresos cubran los costos totales y la operación comience a generar margen positivo, análisis que se desarrolla en la sección siguiente.

---


## 1.2 Riesgos


### 1.2.1 Inventario de Riesgos

| **Código** | **Riesgo** | **Descripción** |
|---|---|---|
| R1 | Baja disponibilidad del Product Owner | Alexandra Caro, como representante de Rallye Motor's, puede tener limitaciones de tiempo para participar en revisiones, validaciones o ceremonias del sprint. Su ausencia en momentos clave puede retrasar decisiones funcionales críticas, bloquear la priorización del backlog o generar ambigüedad en los requisitos del sistema. |
| R2 | Error en cálculo de disponibilidad de citas | Fallo en la lógica de generación de slots (`citas_por_dia` / `generar_citas_para_local`) que permita sobreasignación de citas, bloqueo de horarios válidos o generación de duplicados para el mismo local y fecha. Este riesgo afecta directamente la confiabilidad del módulo de agendamiento, que es una funcionalidad central del sistema. |
| R3 | Condiciones de carrera en agendamiento | Múltiples usuarios que intenten reservar el mismo slot de forma simultánea pueden generar duplicación de citas o inconsistencias en la base de datos si la lógica de reserva no implementa control de concurrencia. Este riesgo se hace más probable en escenarios de alta demanda sobre un mismo local y fecha. |
| R4 | Fallo en el servicio de correo SMTP | El sistema depende del envío automático de correos para confirmar citas, enviar radicados de diagnóstico y notificar cancelaciones al administrador. Una falla en la configuración SMTP, en las credenciales del proveedor o en la disponibilidad del servicio externo puede interrumpir estos flujos y afectar la experiencia del usuario y del administrador. |
| R5 | Pérdida de integridad de datos | Durante el desarrollo iterativo con SQLite en entorno local, los cambios en los modelos de Django generan migraciones que, si no se gestionan correctamente entre ramas del repositorio, pueden producir inconsistencias en el esquema de la base de datos, pérdida de registros o ruptura de relaciones entre citas, clientes, diagnósticos y locales. |
| R6 | Vulnerabilidades de seguridad | La configuración incorrecta de tokens JWT puede permitir accesos no autorizados al panel administrativo o una expiración incorrecta de sesiones. Adicionalmente, el manejo inadecuado de datos personales de clientes, la ausencia de validación de entradas o la falta de HTTPS en el despliegue pueden generar exposición de información sensible y vulnerabilidades explotables. |
| R7 | Baja adopción del sistema por parte del personal | Los administradores de local están habituados a gestionar citas y diagnósticos mediante WhatsApp y atención presencial. La resistencia al cambio, la falta de familiaridad con herramientas digitales o una curva de aprendizaje elevada pueden limitar el uso real del sistema incluso después de su entrega, reduciendo el impacto operativo del producto. |
| R8 | Alcance subestimado en el sprint | El equipo puede comprometer más funcionalidades de las que es posible implementar en el tiempo disponible del sprint, especialmente considerando la complejidad de módulos como el agendamiento, el panel administrativo y la integración con servicios externos. Esto puede generar entregas incompletas, historias de usuario abiertas al cierre del sprint o funcionalidades con calidad insuficiente. |
| R9 | Fallo o indisponibilidad de la API de mapas | El módulo de visualización de sedes depende de una API externa como Google Maps o Leaflet. Cambios en los términos de uso, agotamiento de cuotas de consumo gratuito, actualizaciones de versión o interrupciones del servicio pueden afectar la visualización del mapa y la consulta de información de los locales por parte de los usuarios. |
| R10 | Conflictos de merge en el repositorio | Con cinco desarrolladores trabajando en paralelo sobre distintas ramas del repositorio, pueden generarse conflictos de merge complejos, especialmente en archivos compartidos como modelos de Django, archivos de URLs, configuraciones globales y migraciones. Si no se gestiona adecuadamente el flujo de ramas, estos conflictos pueden introducir regresiones o bloquear la integración del código. |
| R11 | Bajo rendimiento y deuda técnica acumulada | Consultas no optimizadas sobre módulos de alta carga como la agenda, el catálogo y el dashboard estadístico pueden generar tiempos de respuesta elevados. Paralelamente, si los integrantes no aplican consistentemente el estándar PEP 8 ni ejecutan Ruff antes de hacer merge, el código acumulará inconsistencias que dificultarán la revisión, el mantenimiento y la detección de errores en sprints posteriores. |
| R12 | Configuración incorrecta de entornos | Las diferencias entre el entorno de desarrollo local y el entorno de producción pueden generar errores inesperados al momento del despliegue, incluyendo fallos en variables de entorno, dependencias no instaladas, configuraciones de base de datos incompatibles o comportamientos distintos entre sistemas operativos del equipo. |
| R13 | Baja trazabilidad de eventos en producción | La ausencia de logs estructurados en el backend dificulta la identificación y diagnóstico de errores en producción. Sin un sistema de registro adecuado, los fallos en flujos críticos como el agendamiento, la autenticación o el envío de correos pueden pasar desapercibidos o requerir tiempos de resolución elevados. |

---

### 1.2.2 Matriz de Probabilidad e Impacto

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/85d17572-1070-41cd-836d-e6b38ad675d7" />

---

### 1.2.3 Matriz RACI de Gestión de Riesgos

La matriz RACI establece el nivel de involucramiento de cada rol en las actividades de gestión de riesgos del proyecto.

🔴 **R** (Responsible): ejecuta la actividad.
🟣 **A** (Accountable): rinde cuentas por el resultado.
🟢 **C** (Consulted): aporta criterio o información.
🟡 **I** (Informed): se mantiene al tanto.

**Roles:** Product Owner (PO): Alexandra Caro — Scrum Master (SM): Isabela Acosta Pareja — Tech Lead (TL): María Mercedes Olaya López — Desarrolladores (DEV): Sofía Acosta Pareja, William Andrés Henao López y David Alejandro Ramírez.

| **Actividad** | **PO** | **SM** | **TL** | **DEV** |
|---|:---:|:---:|:---:|:---:|
| 1. Identificar riesgos | 🟣 A | 🔴 R | 🟢 C | 🟡 I |
| 2. Evaluar probabilidad e impacto | 🟡 I | 🟣 A | 🔴 R | 🟢 C |
| 3. Priorizar riesgos | 🟢 C | 🟣 A | 🔴 R | 🟡 I |
| 4. Planificar estrategias de mitigación | 🟢 C | 🟣 A | 🔴 R | 🟢 C |
| 5. Ejecutar acciones de mitigación | 🟡 I | 🟣 A | 🟢 C | 🔴 R |
| 6. Monitorear riesgos en cada sprint | 🟡 I | 🔴 R | 🟣 A | 🟢 C |
| 7. Comunicar estado al Product Owner | 🟣 A | 🔴 R | 🟢 C | 🟡 I |

---

### Argumentación por actividad

**1. Identificar riesgos**
El Scrum Master (Isabela Acosta) es Responsible porque es quien facilita las sesiones de identificación dentro del equipo, organiza el inventario y estructura el proceso de levantamiento. El Product Owner (Alexandra Caro) es Accountable porque, como representante del cliente y voz del negocio, es quien debe responder si un riesgo relevante no fue detectado a tiempo y termina afectando el producto entregado. El Tech Lead (María Mercedes Olaya) es Consulted porque su conocimiento técnico es indispensable para detectar amenazas relacionadas con arquitectura, seguridad, concurrencia y servicios externos, dimensiones que el Scrum Master no puede evaluar en solitario. Los desarrolladores (Sofía Acosta, William Henao, David Ramírez) se mantienen Informed porque conocer los riesgos identificados les permite anticipar decisiones en su trabajo diario y actuar con mayor criterio frente a situaciones críticas.

**2. Evaluar probabilidad e impacto**
El Tech Lead (María Mercedes Olaya) es Responsible porque la mayoría de los riesgos del proyecto tienen naturaleza técnica —concurrencia, migraciones, seguridad, servicios externos, deuda técnica— y su criterio es el más calificado para estimar con precisión qué tan probable es que ocurran y qué tan grave sería su impacto sobre el sistema. El Scrum Master (Isabela Acosta) es Accountable porque debe garantizar que esta evaluación se realice correctamente, en el momento adecuado dentro del ciclo del sprint y con base en criterios claros. Los desarrolladores son Consulted porque trabajan directamente sobre el código y pueden aportar información concreta sobre la complejidad real de cada módulo, lo que enriquece la estimación técnica del Tech Lead. El Product Owner se mantiene Informed para tener contexto sobre el nivel de exposición del proyecto sin necesidad de participar en la evaluación técnica detallada.

**3. Priorizar riesgos**
El Tech Lead (María Mercedes Olaya) es Responsible porque la priorización requiere combinar el criterio técnico de la evaluación anterior con una visión clara de qué riesgos representan mayor amenaza para la estabilidad y funcionalidad del sistema. El Scrum Master (Isabela Acosta) es Accountable porque la priorización debe traducirse en decisiones concretas sobre el backlog y la planificación de los sprints, articulación que recae directamente sobre su rol. El Product Owner (Alexandra Caro) es Consulted porque algunos riesgos tienen impacto directo sobre funcionalidades prioritarias del negocio, y su criterio permite orientar la priorización desde la perspectiva del valor entregado al cliente. Los desarrolladores se mantienen Informed para comprender qué riesgos están en el radar del equipo y por qué, de manera que puedan alinear sus decisiones técnicas cotidianas con esa jerarquía de prioridades.

**4. Planificar estrategias de mitigación**
El Tech Lead (María Mercedes Olaya) es Responsible porque diseñar una respuesta efectiva ante los riesgos técnicos del proyecto requiere conocimiento profundo de la arquitectura del sistema, las dependencias entre módulos y las opciones de solución disponibles dentro del stack tecnológico del equipo. El Scrum Master (Isabela Acosta) es Accountable porque debe asegurar que las estrategias definidas sean viables dentro del marco de trabajo del proyecto, que queden registradas de forma clara y que se integren en la planificación de los sprints correspondientes. Tanto el Product Owner como los desarrolladores son Consulted: el primero porque algunas estrategias pueden implicar ajustes de alcance o prioridad funcional que requieren su validación, y los segundos porque son quienes ejecutarán las acciones de mitigación y deben confirmar que las estrategias propuestas sean técnicamente realizables dentro de los tiempos del sprint.

**5. Ejecutar acciones de mitigación**
Los desarrolladores (Sofía Acosta, William Henao, David Ramírez) son Responsible porque la ejecución concreta de las acciones de mitigación ocurre en el código: implementar control de concurrencia para el agendamiento, corregir configuraciones de seguridad y tokens JWT, gestionar migraciones de base de datos, optimizar consultas sobre módulos de alta carga, resolver conflictos de merge y aplicar estándares de calidad como PEP 8 son tareas que pertenecen al trabajo directo del equipo de desarrollo. El Scrum Master (Isabela Acosta) es Accountable porque debe verificar que las acciones comprometidas en el sprint se ejecuten dentro del tiempo disponible y que su resultado sea coherente con la estrategia de mitigación definida. El Tech Lead (María Mercedes Olaya) es Consulted porque su criterio técnico es necesario para validar que las soluciones implementadas resuelven el riesgo de forma adecuada y no introducen nuevos problemas en el sistema. El Product Owner se mantiene Informed para conocer el estado de resolución de los riesgos que pueden afectar directamente las funcionalidades del producto.

**6. Monitorear riesgos en cada sprint**
El Tech Lead (María Mercedes Olaya) es Accountable porque el seguimiento técnico de los riesgos activos requiere una visión continua del estado del sistema, y es quien puede detectar señales tempranas de materialización de un riesgo antes de que se convierta en un problema que afecte la entrega del sprint. El Scrum Master (Isabela Acosta) es Responsible porque el monitoreo debe integrarse como práctica regular dentro de las ceremonias del sprint —especialmente en la retrospectiva y la revisión— y su facilitación es responsabilidad directa de este rol. Los desarrolladores son Consulted porque son la fuente de información más inmediata sobre lo que ocurre en el código y pueden alertar con anticipación sobre comportamientos inesperados o situaciones que indiquen que un riesgo está próximo a materializarse. El Product Owner se mantiene Informed para tener visibilidad sobre la evolución de los riesgos sin necesidad de participar en el seguimiento técnico diario.

**7. Comunicar estado de riesgos al Product Owner**
El Scrum Master (Isabela Acosta) es Responsible porque es el canal natural de comunicación entre el equipo y el Product Owner, y es quien sintetiza el estado de los riesgos en un formato comprensible y accionable para el cliente, sin tecnicismos innecesarios que dificulten la toma de decisiones. El Product Owner (Alexandra Caro) es Accountable porque esta actividad existe precisamente para que pueda tomar decisiones informadas sobre el producto: si la comunicación no llega o llega de forma incorrecta, es el resultado del proyecto el que se ve comprometido, y esa responsabilidad recae sobre quien representa al cliente y tiene la última palabra sobre las prioridades del sistema. El Tech Lead (María Mercedes Olaya) es Consulted para asegurar que la información comunicada sea técnicamente precisa y no genere malentendidos sobre el estado real del sistema o sobre la gravedad de los riesgos activos. Los desarrolladores se mantienen Informed para conocer qué fue comunicado al Product Owner y mantener alineación entre lo que el equipo está construyendo y lo que el cliente espera recibir.

---

### 1.2.4 Estrategias de Mitigación

Las estrategias definidas a continuación responden directamente al nivel de criticidad
asignado a cada riesgo en la matriz de probabilidad e impacto. Los riesgos clasificados
como extremos y altos reciben estrategias de mitigación activa con acciones concretas
y responsables definidos; los riesgos moderados contemplan controles preventivos
integrados al flujo de trabajo; y los riesgos bajos se gestionan mediante monitoreo
y planes de contingencia de activación condicional.

---

#### 🟪 Riesgos extremos

---

**R1 — Baja disponibilidad del Product Owner** `Seguro · Crítico`

Responsable de la estrategia: Scrum Master (Isabela Acosta) — PO (Alexandra Caro)

Dado que la materialización de este riesgo es prácticamente segura y su impacto es
crítico para la toma de decisiones funcionales, la estrategia principal es reducir
la dependencia de disponibilidad espontánea mediante una estructura de comunicación
formal y anticipada.

- Acordar con Alexandra Caro, desde el inicio del proyecto, una agenda fija de
  participación: una sesión de validación por sprint con fecha y hora definidas
  con al menos una semana de anticipación.
- Coordinar agendas y confirmar disponibilidad antes de cada ceremonia importante,
  especialmente la revisión de sprint y la sesión de refinamiento del backlog, para
  evitar cancelaciones de último momento que bloqueen decisiones funcionales.
- Preparar para cada sesión un documento de decisiones pendientes priorizado, de
  manera que el tiempo disponible del Product Owner se use de forma eficiente y
  sin improvisación.
- Documentar todas las decisiones tomadas en cada sesión para evitar retrabajo por
  falta de trazabilidad entre sprints.

---

#### 🟧 Riesgos altos

---

**R2 — Error en cálculo de disponibilidad de citas** `Posible · Crítico`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV

Por tratarse de la funcionalidad central del sistema, cualquier fallo en la lógica
de `citas_por_dia` y `generar_citas_para_local` tiene impacto directo sobre la
confiabilidad del producto entregado. La estrategia es validación exhaustiva antes
de integrar al sprint mediante pruebas unitarias sobre la lógica de generación
de slots.

- Diseñar casos de prueba unitarios que cubran los escenarios límite del módulo:
  día sin citas disponibles, último slot del día, coincidencia de horarios entre
  mecánicos y locales, y fechas fuera del rango permitido.
- El Tech Lead debe revisar la lógica de generación de slots antes de que el código
  ingrese a revisión de PR, verificando que los cálculos de disponibilidad no
  permitan sobreasignación ni bloqueos de horarios válidos.
- Ejecutar pruebas unitarias exhaustivas sobre este módulo en cada sprint en que
  sea modificado, sin excepción, como condición de aceptación del PR correspondiente.

---

**R3 — Condiciones de carrera en agendamiento** `Posible · Crítico`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV

La ausencia de control de concurrencia en el módulo de reserva de citas puede
producir duplicados en la base de datos cuando múltiples usuarios acceden al mismo
slot simultáneamente. La estrategia es implementar bloqueo transaccional o control
de concurrencia en base de datos desde el diseño del módulo, combinado con la
garantía de que el registro de la cita y el envío del correo de confirmación se
traten como una unidad atómica: ambos deben completarse para que el sistema
confirme la operación al usuario, porque los dos son igualmente obligatorios para
que el flujo esté completo.

- Implementar bloqueo transaccional sobre la operación de reserva de cita,
  garantizando que dos solicitudes simultáneas sobre el mismo slot no puedan
  completarse en paralelo y que la base de datos rechace cualquier duplicado
  mediante una restricción de unicidad sobre la combinación local + fecha +
  franja horaria.
- El flujo de agendamiento debe registrar la cita y encolar el correo de
  confirmación de forma atómica dentro de la misma transacción: si el correo
  no puede enviarse después de los reintentos definidos, el sistema debe informar
  al usuario que la confirmación está pendiente, sin silenciar el fallo ni
  asumir que la operación quedó completa.
- Incluir pruebas de concurrencia simulada dentro del plan de pruebas del módulo
  de agendamiento antes de la entrega del sprint correspondiente.

---

**R4 — Fallo en el servicio de correo SMTP** `Muy probable · Crítico`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV

Dado que este riesgo es muy probable y el correo de confirmación es parte
obligatoria del flujo de agendamiento, la estrategia es implementar reintentos
automáticos y logging del estado del envío, de manera que el sistema tenga
visibilidad completa sobre si el correo fue entregado o no.

- Implementar un mecanismo de reintentos automáticos para el envío de correos
  fallidos, con un máximo de tres intentos y un intervalo de espera entre cada
  uno, antes de registrar el fallo como definitivo.
- Registrar en el log del sistema el resultado de cada intento de envío, con
  suficiente contexto para diagnosticar si el fallo fue por credenciales,
  disponibilidad del proveedor o error de configuración.
- Configurar y probar las credenciales SMTP en el entorno de desarrollo desde el
  primer sprint en que se implemente este servicio, sin postergar la validación
  al momento del despliegue en producción.

---

**R12 — Configuración incorrecta de entornos** `Muy probable · Crítico`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV (todo el equipo)

Con cinco desarrolladores trabajando desde sistemas operativos distintos, las
diferencias entre el entorno local y el entorno de producción en Render son muy
probables. La estrategia es documentar entornos y estandarizar la configuración
desde el inicio del proyecto para que todos los integrantes trabajen bajo las
mismas condiciones.

- Definir y documentar en el repositorio un archivo `.env.example` con todas las
  variables de entorno requeridas, sus tipos y valores de ejemplo, de manera que
  ningún integrante configure su entorno de forma diferente al resto del equipo.
- Establecer como práctica obligatoria que cada integrante configure su entorno
  local siguiendo el README del proyecto antes de iniciar el desarrollo de
  cualquier funcionalidad nueva.
- Documentar cualquier diferencia de comportamiento detectada entre entornos en
  un registro compartido del repositorio, para que todo el equipo tenga visibilidad
  sobre las configuraciones especiales que apliquen.

---

**R6 — Vulnerabilidades de seguridad** `Poco probable · Crítico`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV

Aunque la probabilidad es baja, el impacto de una vulnerabilidad en autenticación
o manejo de datos personales es crítico. La estrategia es aplicar cifrado,
configuración segura de JWT y buenas prácticas de validación como estándar del
proyecto desde la primera implementación.

- Configurar correctamente la expiración y renovación de tokens JWT desde la
  primera implementación del módulo de autenticación, aplicando los valores de
  expiración recomendados sin dejar configuraciones por defecto inseguras.
- Validar todas las entradas del usuario en el backend antes de procesarlas,
  independientemente de las validaciones que existan en el frontend, para prevenir
  inyecciones y manipulación de datos.


---

#### 🟨 Riesgos moderados

---

**R5 — Pérdida de integridad de datos** `Posible · Moderado`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV

- Establecer como norma del equipo que las migraciones de Django solo se generan
  desde la rama principal y nunca desde ramas de funcionalidad, para evitar
  conflictos de esquema entre ramas paralelas.
- Antes de hacer merge de cualquier rama que modifique modelos, el desarrollador
  responsable debe verificar que las migraciones no generen conflictos con las
  existentes en la rama principal y que la integridad referencial entre citas,
  clientes, diagnósticos y locales se mantenga.
- Realizar backups frecuentes de la base de datos durante el desarrollo iterativo,
  especialmente antes de ejecutar migraciones que modifiquen tablas con datos
  de prueba ya cargados.

---

**R8 — Alcance subestimado en el sprint** `Muy probable · Moderado`

Responsable de la estrategia: Scrum Master (Isabela Acosta) — PO (Alexandra Caro)

- Al inicio de cada sprint, el Scrum Master debe facilitar una estimación realista
  del esfuerzo requerido por cada historia de usuario, ajustando el alcance de
  las historias a la capacidad real del equipo en ese periodo, especialmente en
  módulos de alta complejidad como el agendamiento y el panel administrativo.
- Si al cierre del sprint una historia no está completada, debe trasladarse al
  siguiente sprint con su estimación revisada, sin forzar entregas parciales que
  comprometan la calidad del producto ni generen deuda técnica innecesaria.
- El Product Owner debe participar activamente en la priorización del backlog para
  garantizar que las historias comprometidas en cada sprint sean las de mayor valor
  y estén correctamente dimensionadas antes de iniciar el desarrollo.

---

**R10 — Conflictos de merge en el repositorio** `Muy probable · Moderado`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV (todo el equipo)

- Adoptar GitHub Flow como estrategia de ramas: cada funcionalidad se desarrolla
  en una rama propia, los PRs se revisan por al menos un integrante diferente al
  autor antes de hacer merge a la rama principal, y ningún integrante hace push
  directo a main.
- Acordar como práctica diaria que cada desarrollador sincronice su rama con main
  al inicio de su jornada de trabajo, reduciendo la acumulación de divergencias
  que generan conflictos de difícil resolución.
- El Tech Lead coordina las ventanas de merge en momentos de alta actividad
  paralela para evitar que varios integrantes integren cambios sobre los mismos
  archivos al mismo tiempo.

---

**R13 — Baja trazabilidad de eventos en producción** `Posible · Moderado`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV (todo el equipo)

- Implementar logging estructurado y monitoreo básico en los flujos críticos del
  backend desde el primer sprint: agendamiento, autenticación y envío de correos
  deben registrar tanto los eventos exitosos como los errores, con suficiente
  contexto para diagnosticar fallos sin necesidad de acceso directo al entorno
  de producción.
- Estandarizar el formato de los logs entre todos los módulos del sistema para
  facilitar la búsqueda y correlación de eventos, especialmente en flujos que
  involucran múltiples componentes como el agendamiento con notificación por correo.

---

#### 🟩 Riesgos bajos

---

**R7 — Baja adopción del sistema por parte del personal** `Posible · Marginal`

Responsable de la estrategia: Scrum Master (Isabela Acosta) — PO (Alexandra Caro)

- Incluir al menos una sesión de demostración del sistema con los administradores
  de local antes de la entrega final, con acompañamiento durante la adopción
  inicial, de manera que el usuario real tenga contacto con la plataforma antes
  de que sea su herramienta de trabajo cotidiana.
- Recoger retroalimentación de usabilidad en esa sesión y priorizar ajustes de
  interfaz que reduzcan la fricción de adopción, en coordinación con el Product
  Owner y los stakeholders del negocio.
- El Product Owner actúa como enlace con el personal de Rallye Motor's para
  comunicar el valor de la herramienta y gestionar la resistencia al cambio desde
  adentro de la organización.

---

**R9 — Fallo o indisponibilidad de la API de mapas** `Poco probable · Marginal`

Responsable de la estrategia: DEV

- Diseñar el módulo de mapa de sedes de manera que, ante una falla del servicio
  externo, el sistema muestre la información de contacto y dirección de cada local
  en formato de texto como alternativa funcional, sin que la experiencia del usuario
  quede completamente bloqueada.
- Monitorear el estado de la API utilizada e implementar manejo de errores explícito
  que informe al usuario cuando el mapa no esté disponible, en lugar de mostrar
  una pantalla en blanco o un error sin contexto.

---

**R11 — Bajo rendimiento y deuda técnica acumulada** `Posible · Marginal`

Responsable de la estrategia: Tech Lead (María Mercedes Olaya) — DEV (todo el equipo)

- Ejecutar Ruff como paso obligatorio antes de cada PR para mantener el estándar
  PEP 8 de forma automatizada, sin depender del criterio individual de cada
  desarrollador ni acumular inconsistencias entre sprints.

---
# Protocolo de Pruebas de Usabilidad — Rallye Motor's

## 2.1 Nombre del proyecto

**Rallye Motor's** — Plataforma web de atención y gestión de servicios

---

## 2.2 Objetivo principal

Evaluar la usabilidad de la plataforma web de Rallye Motor's para garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales, identificando fricciones, errores de navegación y oportunidades de mejora antes de la entrega final del sistema.

---

## 2.3 Metodología

Se llevarán a cabo pruebas presenciales con tres usuarios. Cada participante realizará tareas específicas dentro de la plataforma mientras el equipo observa y registra su comportamiento sin intervenir. Las sesiones serán grabadas en video para análisis posterior en el Sprint 3.

### Justificación del tamaño de la muestra

Se trabaja con tres participantes en coherencia con el enfoque exploratorio de la prueba y las restricciones de tiempo y recursos propias del sprint. La investigación en usabilidad (Nielsen & Landauer) señala que entre 3 y 5 usuarios permiten detectar la mayoría de los problemas de usabilidad críticos en una primera ronda de pruebas. El objetivo de esta fase no es la validación estadística sino la identificación de fricciones prioritarias antes de la entrega final.

### Distribución de tareas por participante

| Hipótesis | Usuario 1 — PO (administrador) | Usuario 2 — Cliente | Usuario 3 — Cliente |
|---|---|---|---|
| H1 — Agendamiento de servicio técnico | ✓ | ✓ | ✓ |
| H2 — Cancelación de cita | ✓ | ✓ | ✓ |
| H3 — Consulta de repuestos | ✓ | ✓ | ✓ |
| H4 — Catálogo y cotización | ✓ | ✓ | ✓ |
| H5 — Panel administrativo | ✓ | — | — |

Los usuarios 2 y 3 realizan las hipótesis 1 a 4, que corresponden al recorrido completo del usuario cliente. El Usuario 1 (Product Owner) realiza las cinco hipótesis: primero el recorrido del cliente para evaluar la experiencia desde esa perspectiva, y luego la hipótesis 5 para evaluar el panel administrativo simulando el rol de administrador del local.

---

## 2.4 Criterios de selección de participantes

Los participantes deben cumplir el siguiente perfil:

| Criterio | Usuario 1 (PO / Administrador) | Usuarios 2 y 3 (Clientes) |
|---|---|---|
| Rol en el sistema | Administrador del local | Usuario cliente |
| Relación con motocicletas | No requerida (perfil de gestión) | Preferiblemente propietario o usuario habitual de motocicleta |
| Experiencia con servicios técnicos | No requerida | Deseable (haber agendado o consultado servicios técnicos previamente) |
| Familiaridad con plataformas digitales | Alta (uso frecuente de herramientas web o aplicaciones de gestión) | Media o alta (uso habitual de aplicaciones web o móviles) |
| Disponibilidad | Acordada con el Product Owner | Acordada en el entorno universitario |

La selección de usuarios 2 y 3 debe priorizar perfiles representativos del usuario objetivo del sistema (clientes reales o potenciales de talleres de motocicletas), evitando participantes del equipo de desarrollo.

---

## 2.5 Logística de la prueba

**Lugar:** Las pruebas se realizarán en dos entornos presenciales:

- **Usuarios 2 y 3:** instalaciones de la universidad, en un espacio habilitado para la sesión.
- **Usuario 1 (Product Owner):** entorno externo a la universidad, en un lugar acordado con el Product Owner, posiblemente un centro comercial o espacio de trabajo cercano.

**Fecha:** A definir al inicio del Sprint 3.

**Duración estimada por sesión:** 30 a 45 minutos.

### Roles del equipo durante la sesión

Cada sesión requiere la participación de tres integrantes del equipo con roles diferenciados:

| Rol | Responsabilidad |
|---|---|
| **Moderador principal** | Conduce la sesión: saluda al participante, explica el propósito de la prueba, lee los escenarios e instrucciones de cada tarea, aplica las preguntas previas y posteriores, y administra el cuestionario SUS. No interviene durante la ejecución de las tareas salvo en los casos definidos en el protocolo de intervención. |
| **Observador de métricas** | Registra con cronómetro el tiempo de inicio y finalización de cada tarea, cuenta y tipifica los errores de navegación según la definición establecida, y completa el formulario de observación en tiempo real. |
| **Observador de comportamiento** | Registra comentarios espontáneos del usuario (pensamiento en voz alta), expresiones no verbales (confusión, frustración, seguridad, satisfacción) y cualquier reacción significativa asociada a elementos específicos de la interfaz. Opera la grabación durante toda la sesión. |

### Equipos

- Computador portátil con la plataforma lista para usar
- Cámara o celular para grabación de la sesión
- Cronómetro para medición de tiempos por tarea
- Formularios de observación impresos o digitales por sesión

---

## 2.6 Definición de error de navegación

Para efectos de este protocolo, se considera **error de navegación** cualquiera de las siguientes situaciones observadas durante la ejecución de una tarea:

| Tipo de error | Descripción |
|---|---|
| **Selección incorrecta** | El usuario selecciona una opción, enlace o botón que no corresponde al flujo esperado para completar la tarea. |
| **Retroceso no planificado** | El usuario usa el botón de retroceso del navegador o navega hacia atrás en el flujo sin haber completado el paso actual. |
| **Pausa prolongada** | El usuario permanece sin interactuar con la interfaz durante más de 10 segundos en un punto que no representa una espera del sistema, indicando desorientación o duda. |
| **Repetición de acción** | El usuario ejecuta la misma acción más de una vez (por ejemplo, hacer clic en el mismo botón repetidamente o rellenar un campo que ya había completado). |
| **Solicitud de ayuda** | El usuario verbaliza explícitamente que no sabe cómo continuar o pregunta al moderador qué debe hacer. |

El observador de métricas debe registrar cada error con su tipo, el momento de la sesión en que ocurrió y el elemento de la interfaz con el que estaba interactuando el usuario.

---

## 2.7 Protocolo de intervención del moderador

El moderador principal **no interviene** durante la ejecución de las tareas salvo en las siguientes condiciones:

1. **Tiempo de espera antes de intervenir:** si el usuario está completamente bloqueado (sin posibilidad de continuar) durante al menos **15 a 20 segundos** después de una pausa prolongada o tras haber verbalizado que no puede continuar.
2. **Tipo de ayuda permitida:** la intervención debe ser mínima y no guiada. El moderador puede hacer preguntas neutras que ayuden al usuario a retomar la exploración sin revelar el paso correcto. Ejemplos permitidos: *"¿Qué esperarías encontrar en esta pantalla?"*, *"¿Qué harías a continuación si estuvieras solo?"*. No se permite señalar elementos de la interfaz ni describir pasos.
3. **Forma estandarizada de intervención:** el moderador debe usar siempre la misma frase para iniciar la intervención: *"Tómate tu tiempo. ¿Qué estás pensando en este momento?"*. Si tras esta pregunta el usuario sigue bloqueado, puede añadir: *"¿Hay algo en la pantalla que te llame la atención?"*
4. **Registro:** el observador de métricas debe registrar cada intervención indicando la hipótesis, el momento aproximado y el motivo del bloqueo.

---

## 2.8 Preparación previa a la sesión

Antes de iniciar cada sesión, el equipo debe verificar:

- Plataforma lista y accesible desde el computador de prueba.
- La grabación está configurada y funcionando antes de que el usuario ingrese al espacio.
- Los formularios de observación (uno por sesión) están disponibles para los dos observadores.
- La base de datos está en estado correcto para que el usuario pueda agendar su propia cita en la tarea 1 y cancelarla en la tarea 2, manteniendo coherencia en el flujo de las pruebas.
- **Para la hipótesis 5:** existe en el sistema una cita con estado *atendida* pre-cargada, sobre la cual el administrador podrá registrar el diagnóstico durante la prueba. Esta condición es necesaria porque el sistema solo permite registrar diagnósticos sobre citas cuya atención ya fue completada.
- **Para la hipótesis 5:** las credenciales del administrador del local (usuario y contraseña) están registradas en la base de datos y deben ser entregadas al Usuario 1 antes de iniciar la tarea. El registro de credenciales es responsabilidad del equipo técnico y no hace parte de la prueba.

---

## 2.9 Flujo de actividades de una sesión

1. **Consentimiento informado:** antes de iniciar cualquier actividad, el moderador presenta al participante el formulario de consentimiento informado. El participante debe leerlo y firmarlo (o aprobarlo digitalmente) para autorizar la grabación de la sesión y el uso de los datos recopilados con fines académicos. Sin este paso, la sesión no puede comenzar.
2. **Adecuación del equipo:** verificar que la plataforma esté funcional y que la grabación esté activa antes de que el usuario interactúe con el sistema.
3. **Contextualización del usuario:** el moderador explica el propósito de la prueba, aclara que se evalúa el sistema y no al usuario, e indica que puede hablar en voz alta mientras navega para expresar lo que piensa (técnica de pensamiento en voz alta).
4. **Ejecución de la sesión:** el usuario realiza las tareas asignadas mientras el moderador observa sin intervenir, salvo que aplique el protocolo de intervención definido en la sección 2.7.
5. **Aplicación de preguntas:** el moderador aplica las preguntas previas antes de cada tarea y las preguntas posteriores una vez el usuario la completa o abandona.
6. **Aplicación del cuestionario SUS** al finalizar todas las tareas.
7. **Aplicación del formulario de post-prueba** para capturar la percepción general del participante.
8. **Agradecimiento al usuario** por su participación en la investigación.

---

## 2.10 Hipótesis, tareas y preguntas

### Hipótesis 1 — Agendamiento de servicio técnico

**Hipótesis:** Si el flujo de agendamiento está estructurado en pasos claros con selección de local, categoría, fecha y hora, los usuarios podrán completar la cita sin errores y sin necesidad de ayuda externa en menos de 2 minutos.

**Preguntas previas:**
- ¿Cómo agenda actualmente un servicio técnico para su motocicleta?
- ¿Qué información esperaría que le pidiera una plataforma para agendar una cita de servicio?

**Tarea 1**

> *Escenario:* Su motocicleta necesita un mantenimiento. Desea agendar un servicio técnico seleccionando el local de su preferencia para el próximo sábado en la mañana.
>
> *Instrucción:* Use la plataforma para agendar el servicio técnico con la información solicitada. Recuerde la placa que ingrese porque la necesitará en la siguiente tarea.

**Preguntas posteriores:**
- ¿Encontró fácilmente la opción para agendar el servicio?
- ¿Hubo algún paso que le resultara confuso o poco claro?
- ¿La información que le pidió el formulario le pareció suficiente y comprensible?

**Criterios de evaluación:**
- Al menos 2 de 3 usuarios completan la tarea sin ayuda del moderador.
- Al menos 2 de 3 usuarios completan la tarea en menos de 2 minutos.
- Ningún usuario comete más de 2 errores de navegación durante el flujo.

---

### Hipótesis 2 — Cancelación de cita

**Hipótesis:** Si el sistema permite cancelar una cita mediante la búsqueda por placa de la motocicleta con un flujo de pocos pasos, los usuarios podrán completar la cancelación de forma autónoma en menos de 90 segundos.

**Preguntas previas:**
- ¿Qué tan fácil espera que sea cancelar una cita que ya agendó?
- ¿Qué información cree que debería pedirle el sistema para encontrar su cita?

**Tarea 2**

> *Escenario:* Agendó un servicio técnico en la tarea anterior pero surgió un imprevisto y necesita cancelarlo.
>
> *Instrucción:* Use la plataforma para encontrar la cita que acaba de agendar usando la placa que ingresó, y cancélela.

**Preguntas posteriores:**
- ¿Le resultó fácil encontrar su cita ingresando la placa?
- ¿El proceso de cancelación fue claro y directo?
- ¿Quedó claro que la cita fue cancelada exitosamente?

**Criterios de evaluación:**
- Al menos 2 de 3 usuarios completan la cancelación sin ayuda.
- Al menos 2 de 3 usuarios completan la tarea en menos de 90 segundos.
- El mensaje de confirmación de cancelación es comprendido por todos los usuarios sin necesidad de explicación adicional.

---

### Hipótesis 3 — Consulta de repuestos

**Hipótesis:** Si el flujo de consulta de repuestos guía al usuario mediante preguntas secuenciales sobre el repuesto, la referencia y el modelo o año de la motocicleta, los usuarios podrán encontrar el repuesto que necesitan sin conocimientos técnicos previos y sin abandonar el flujo a mitad del proceso.

**Preguntas previas:**
- ¿Alguna vez ha buscado un repuesto para su motocicleta? ¿Cómo lo hizo?
- ¿Qué información sobre su moto tiene disponible normalmente cuando necesita un repuesto?

**Tarea 3**

> *Escenario:* Necesita un repuesto para su motocicleta Yamaha y quiere consultar si está disponible en Rallye Motor's.
>
> *Instrucción:* Use la plataforma para consultar si hay repuestos disponibles para su motocicleta Yamaha. El sistema le hará algunas preguntas para ayudarle a encontrar lo que necesita.

> **Nota de moderación:** esta instrucción es intencionalmente abierta. No se mencionan los pasos del flujo para evaluar si el usuario puede descubrirlos de forma autónoma. El moderador no debe anticipar ni detallar las preguntas del sistema.

**Preguntas posteriores:**
- ¿Las preguntas que le hizo el sistema fueron fáciles de responder?
- ¿Los resultados que obtuvo correspondían a lo que buscaba?
- ¿Sintió en algún momento que el flujo era confuso o que no sabía cómo continuar?

**Criterios de evaluación:**
- Al menos 2 de 3 usuarios completan el flujo sin abandonarlo.
- Al menos 2 de 3 usuarios identifican el repuesto buscado en menos de 2 minutos.
- Ningún usuario requiere más de una intervención del moderador para completar la tarea.

---

### Hipótesis 4 — Visualización del catálogo y cotización

**Hipótesis:** Si el catálogo presenta las motocicletas con imagen, referencia y precio de forma organizada y permite filtrar por categoría o precio, los usuarios podrán explorar las opciones disponibles y generar una cotización de forma intuitiva en menos de 3 minutos.

**Preguntas previas:**
- ¿Cómo buscaría normalmente información sobre una motocicleta antes de comprarla?
- ¿Qué información esperaría ver en un catálogo de motos en línea?

**Tarea 4**

> *Escenario:* Está interesado en comprar una motocicleta y quiere explorar las opciones disponibles en Rallye Motor's. Le interesa una moto de bajo cilindraje y desea saber cuánto le costaría aproximadamente.
>
> *Instrucción:* Explore el catálogo, encuentre una motocicleta que le interese usando los filtros disponibles y genere una cotización.

**Preguntas posteriores:**
- ¿La información de cada motocicleta fue suficiente para orientar una decisión?
- ¿Le resultó fácil encontrar el botón para cotizar?
- ¿El resumen de la cotización fue claro y comprensible?

**Criterios de evaluación:**
- Al menos 2 de 3 usuarios encuentran una moto de su interés usando los filtros sin ayuda del moderador.
- Al menos 2 de 3 usuarios generan una cotización en menos de 3 minutos.
- Al menos 2 de 3 usuarios consideran que la información del catálogo es suficiente para orientar una decisión de compra.

---

### Hipótesis 5 — Panel administrativo: agenda y diagnóstico

**Hipótesis:** Si el panel administrativo presenta la agenda del día de forma clara y permite registrar diagnósticos sobre citas ya atendidas desde una interfaz simple, el usuario con rol de administrador podrá gestionar la operación diaria del taller sin necesidad de capacitación adicional.

> Esta hipótesis aplica únicamente al **Usuario 1 (Product Owner)**, quien simulará el rol de administrador del local durante la prueba.

**Condiciones previas:**
- **Credenciales:** las credenciales del administrador (usuario y contraseña) son registradas en la base de datos por el equipo técnico antes de la prueba y entregadas al Usuario 1 al inicio de esta tarea. El participante solo debe ingresarlas para acceder; el registro de credenciales no hace parte de la evaluación.
- **Cita atendida:** el moderador habrá pre-cargado en el sistema una cita con estado *atendida* antes de iniciar esta tarea, dado que el sistema solo permite registrar diagnósticos sobre citas cuya atención ya fue completada.

**Preguntas previas:**
- ¿Cómo organizaría la agenda de servicios técnicos de un local si tuviera que gestionarla?
- ¿Qué información necesitaría ver de cada cita para organizar bien el día de trabajo?

**Tarea 5**

> *Escenario:* Es el encargado de gestionar el panel del local. El equipo le ha proporcionado sus credenciales de acceso. Tiene citas agendadas para hoy y necesita revisar la agenda del día. Además, hay una cita que ya fue atendida y debe registrar el diagnóstico del servicio realizado para generar el radicado del cliente.
>
> *Instrucción:* Ingrese al panel administrativo con las credenciales proporcionadas, revise las citas del día y registre el diagnóstico sobre la cita que ya fue atendida.

**Preguntas posteriores:**
- ¿La agenda le permitió ver claramente las citas del día y su estado?
- ¿El formulario de diagnóstico fue fácil de completar?
- ¿Quedó claro que el radicado fue generado correctamente tras registrar el diagnóstico?
- ¿Hubo algún elemento del panel que le pareciera confuso, innecesario o que esperaba encontrar de otra forma?

**Criterios de evaluación:**
- El usuario accede al panel administrativo con las credenciales proporcionadas sin dificultad.
- El usuario identifica las citas del día y distingue correctamente cuál tiene estado *atendida* y sobre cuál puede registrar el diagnóstico.
- El usuario registra el diagnóstico y verifica la generación del radicado en menos de 3 minutos.

---

## 2.11 Formulario de observación por sesión

> Uno por sesión. Completado en tiempo real por el observador de métricas y el observador de comportamiento.

**Datos generales**

| Campo | Valor |
|---|---|
| Número de sesión | |
| Fecha | |
| Usuario | |
| Moderador principal | |
| Observador de métricas | |
| Observador de comportamiento | |

---

**Registro por tarea**

Repetir el siguiente bloque para cada hipótesis evaluada (H1 a H5 según corresponda al usuario).

---

**Hipótesis ___**

| Campo | Registro |
|---|---|
| Hora de inicio | |
| Hora de finalización | |
| Tiempo total (segundos) | |
| Tarea completada sin ayuda | Sí / No |
| Número de errores de navegación | |

**Detalle de errores de navegación**

| # | Tipo de error | Elemento de la interfaz | Momento aproximado |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

**Intervenciones del moderador**

| # | Momento | Motivo del bloqueo | Pregunta utilizada |
|---|---|---|---|
| 1 | | | |

**Comentarios espontáneos del usuario** *(pensamiento en voz alta)*

```
[Transcribir literalmente los comentarios más relevantes]
```

**Expresiones no verbales observadas**

| Momento | Expresión / reacción | Elemento asociado |
|---|---|---|
| | | |

---

## 2.12 Formulario de post-prueba por participante

> Aplicado por el moderador al finalizar todas las tareas, antes del cuestionario SUS.

**Preguntas de percepción general**

1. En general, ¿cómo describiría su experiencia usando la plataforma?
2. ¿Qué parte del sistema le resultó más fácil de usar? ¿Por qué?
3. ¿En qué momento tuvo más dificultades? ¿Qué cree que lo causó?
4. ¿Hay algo que esperaba encontrar en la plataforma y no encontró?
5. ¿Qué cambiaría o mejoraría si pudiera modificar algo del sistema?

**Respuestas a preguntas posteriores por tarea** *(resumen del moderador)*

| Tarea | Pregunta | Respuesta resumida |
|---|---|---|
| H1 | ¿Encontró fácilmente la opción para agendar? | |
| H1 | ¿Hubo algún paso confuso? | |
| H1 | ¿La información solicitada fue comprensible? | |
| H2 | ¿Fue fácil encontrar la cita por placa? | |
| H2 | ¿El proceso de cancelación fue claro? | |
| H2 | ¿Quedó claro que la cita fue cancelada? | |
| H3 | ¿Las preguntas del sistema fueron fáciles de responder? | |
| H3 | ¿Los resultados correspondían a lo buscado? | |
| H3 | ¿Hubo confusión en algún punto del flujo? | |
| H4 | ¿La información del catálogo fue suficiente? | |
| H4 | ¿Fue fácil encontrar el botón de cotizar? | |
| H4 | ¿El resumen de cotización fue claro? | |
| H5 *(solo U1)* | ¿La agenda mostró claramente las citas y su estado? | |
| H5 *(solo U1)* | ¿El formulario de diagnóstico fue fácil de completar? | |
| H5 *(solo U1)* | ¿Quedó claro que el radicado fue generado? | |
| H5 *(solo U1)* | ¿Hubo algún elemento confuso en el panel? | |

---

## 2.13 Cuestionario SUS — System Usability Scale

Al finalizar todas las tareas, cada participante calificará las siguientes afirmaciones en una escala de **1 (Totalmente en desacuerdo)** a **5 (Totalmente de acuerdo)**:

| # | Afirmación |
|---|---|
| 1 | Me gustaría usar esta plataforma con frecuencia. |
| 2 | La plataforma me pareció más compleja de lo necesario. *(Inversa)* |
| 3 | Consideré que la plataforma era fácil de usar. |
| 4 | Necesité ayuda de alguien para poder usar la plataforma. *(Inversa)* |
| 5 | Las funciones de la plataforma estaban bien integradas entre sí. |
| 6 | Me pareció que la plataforma tenía demasiadas inconsistencias. *(Inversa)* |
| 7 | Aprendí a usar la plataforma con rapidez. |
| 8 | Encontré la plataforma difícil de usar. *(Inversa)* |
| 9 | Me sentí seguro navegando en la plataforma. |
| 10 | Necesité aprender muchas cosas nuevas antes de poder usarla. *(Inversa)* |

> Un puntaje SUS ≥ 68 puntos indica una experiencia de usuario positiva y aceptable. Este resultado se calculará y analizará durante la ejecución de las pruebas en el Sprint 3.

---

## 2.14 Consentimiento informado

El consentimiento informado debe presentarse al participante al inicio de la sesión, antes de cualquier actividad. Su firma o aprobación es condición obligatoria para proceder.

El documento debe incluir:

- Nombre del proyecto y equipo responsable
- Propósito de la sesión (evaluación del sistema, no del usuario)
- Descripción de las actividades que realizará el participante
- Autorización para la grabación en video de la sesión
- Confirmación de que los datos serán usados exclusivamente con fines académicos
- Garantía de anonimato en el análisis y reporte de resultados
- Derecho del participante a retirarse en cualquier momento sin consecuencias
- Espacio para nombre, firma y fecha

> El equipo debe conservar una copia firmada por cada participante.


---


## 3. Pruebas Automáticas de Software
 
### 3.1 Estrategia general
 
El proyecto utiliza **Django TestCase** junto con **Django REST Framework APIClient**
para las pruebas automáticas del backend. Esta combinación permite ejecutar pruebas
unitarias, de integración y de API sobre una base de datos en memoria sin depender
de servicios externos. 
 
Todas las funcionalidades entregadas están cubiertas por al menos dos pruebas
automáticas: una para el happy path y una para un flujo alternativo o de error.
 
---
 
### 3.2 Tabla de estrategia de pruebas automáticas — Sprint 2
 
| **Funcionalidad** | **Tipo de prueba** | **Justificación** | **Estado** |
|---|---|---|---|
| HU-13 — Agregar motocicleta | Unitaria + Control de acceso + Integración | Se prueba que un administrador autenticado puede crear una motocicleta con todos los campos obligatorios y que queda visible en el catálogo. Se verifica que sin token JWT el endpoint retorna 401. La prueba de integración confirma que la marca queda como Yamaha y los datos se persisten correctamente en BD. | ✅ Implementada |
| HU-11 — Visualizar catálogo | Unitaria + Integración | Se prueba unitariamente que el endpoint retorna solo motocicletas con `activa=True` y excluye las inactivas. La prueba de integración verifica que los datos se consultan correctamente desde la base de datos, incluyendo campos como marca, año, cilindraje y tipo. | ✅ Implementada |
| HU-12 — Filtrar catálogo | Unitaria + Integración | Se prueba que los filtros por referencia (búsqueda parcial insensible a mayúsculas), cilindraje (mínimo, máximo y rango) y tipo retornan únicamente los registros que cumplen la condición. Las pruebas de integración verifican la combinación simultánea de múltiples filtros. Los flujos alternativos verifican que filtros sin coincidencias retornan lista vacía y que motos inactivas nunca aparecen en los resultados. | ✅ Implementada |
| HU-14 — Editar motocicleta | Unitaria + Control de acceso + Integración | Se prueba que un administrador autenticado puede modificar todos los campos de una motocicleta vía PUT (actualización completa) y PATCH (actualización parcial), y que los cambios se reflejan inmediatamente en el catálogo público. Se verifica que sin token JWT el endpoint retorna 401 y los datos originales permanecen intactos. Las pruebas de integración confirman que todos los campos persisten correctamente en BD y que el campo `marca` no editable se mantiene como Yamaha. | ✅ Implementada |
| HU-15 — Desactivar motocicleta | Unitaria + Integración | El happy path verifica que al desactivar una motocicleta su campo `activa` cambia a `False` y deja de aparecer en el catálogo público. La prueba de integración verifica que el registro sigue existiendo en la base de datos con estado inactivo. | ✅ Implementada |
| HU-09 — Consultar repuestos | Unitaria | Se prueba que el flujo por referencia y modelo retorna únicamente repuestos activos con precio y disponibilidad. El flujo alternativo verifica que una consulta sin coincidencias retorna lista vacía sin error. | ✅ Implementada |
| HU-08 — Registrar interés en repuestos | Unitaria + Integración | El happy path verifica que cada consulta queda registrada en la tabla estadística. La prueba de integración verifica la integridad referencial del registro. | ✅ Implementada |
| HU-10 — Cotizar motocicleta | Unitaria + Integración | Se prueba que el sistema genera el desglose de costos y un radicado de cotización. La prueba de integración verifica que la cotización queda almacenada con los datos correctos del usuario y la motocicleta. | ✅ Implementada |
 
---
 
### 3.3 Pruebas implementadas — HU-13
 https://github.com/Maria-Olaya/Rallye-proyect/issues/57

| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU13-01 | Caja negra — flujo feliz | Admin autenticado agrega moto con todos los campos válidos | ✅ PASS |
| CP-HU13-02 | Control de acceso | Sin token JWT retorna 401 y no se crea registro en BD | ✅ PASS |
| CP-HU13-03 | Caja negra — validación | Campo referencia vacío retorna 400 Bad Request | ✅ PASS |
| CP-HU13-04 | Integración | Moto creada queda en BD con marca Yamaha y datos correctos | ✅ PASS |
| CP-HU13-05 | Caja negra — validación | Cilindraje = 0 retorna 400 Bad Request | ✅ PASS |
| CP-HU13-06 | Caja negra — validación | Año = 1800 retorna 400 Bad Request | ✅ PASS |
| CP-HU13-07 | Caja negra — validación | Precio negativo retorna 400 Bad Request | ✅ PASS |
 
**Resultado:** 7 tests · OK · sin fallos.
 EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/57#issuecomment-4267540171
---
 
### 3.4 Pruebas implementadas — HU-11
 https://github.com/Maria-Olaya/Rallye-proyect/issues/58

| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU11-01 | Unitaria — flujo feliz | Catálogo retorna solo motos activas y excluye las inactivas | ✅ PASS |
| CP-HU11-02 | Unitaria — campos | Respuesta incluye todos los campos requeridos por el frontend | ✅ PASS |
| CP-HU11-03 | Unitaria — flujo alternativo | Sin motos activas el endpoint retorna lista vacía y HTTP 200 | ✅ PASS |
| CP-HU11-04 | Control de acceso | Endpoint es público y no requiere autenticación | ✅ PASS |
| CP-HU11-05 | Integración | Datos consultados desde BD son correctos: marca, año, cilindraje, tipo | ✅ PASS |
| CP-HU11-06 | Unitaria — flujo feliz | Con múltiples motos activas el catálogo las retorna todas | ✅ PASS |
| CP-HU11-07 | Unitaria — flujo alternativo | Motos activas de distintos tipos coexisten correctamente en el catálogo | ✅ PASS |
 
**Resultado:** 7 tests · OK · sin fallos.
 EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/58#issuecomment-4267533080
---
 
### 3.5 Pruebas implementadas — HU-12
https://github.com/Maria-Olaya/Rallye-proyect/issues/59
 
| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU12-01 | Unitaria — flujo feliz | Filtro por referencia retorna solo motos cuya referencia contiene la cadena buscada | ✅ PASS |
| CP-HU12-02 | Unitaria — flujo alternativo | Filtro por referencia es insensible a mayúsculas (icontains) | ✅ PASS |
| CP-HU12-03 | Unitaria — flujo alternativo | Filtro por referencia sin coincidencias retorna lista vacía y HTTP 200 | ✅ PASS |
| CP-HU12-04 | Integración | Filtro por referencia excluye motos inactivas aunque coincida la cadena buscada | ✅ PASS |
| CP-HU12-05 | Unitaria — flujo feliz | cilindraje_min retorna solo motos con cilindraje igual o mayor al valor indicado | ✅ PASS |
| CP-HU12-06 | Unitaria — flujo feliz | cilindraje_max retorna solo motos con cilindraje igual o menor al valor indicado | ✅ PASS |
| CP-HU12-07 | Unitaria — flujo feliz | Combinación cilindraje_min y cilindraje_max retorna motos dentro del rango | ✅ PASS |
| CP-HU12-08 | Unitaria — flujo alternativo | Rango de cilindraje sin coincidencias retorna lista vacía y HTTP 200 | ✅ PASS |
| CP-HU12-09 | Unitaria — flujo feliz | Filtro por tipo retorna solo motos del tipo indicado | ✅ PASS |
| CP-HU12-10 | Unitaria — flujo alternativo | Tipo inválido no genera error y retorna lista vacía | ✅ PASS |
| CP-HU12-11 | Integración — flujo feliz | Combinación de referencia y tipo aplica ambos filtros simultáneamente | ✅ PASS |
| CP-HU12-12 | Integración — flujo feliz | Combinación de tipo y cilindraje_min filtra correctamente | ✅ PASS |
| CP-HU12-13 | Integración — flujo alternativo | Combinación de tres filtros sin resultado retorna lista vacía | ✅ PASS |
| CP-HU12-14 | Unitaria — flujo feliz | Sin filtros el endpoint retorna todo el catálogo activo | ✅ PASS |
 
**Resultado:** 14 tests · OK · sin fallos.
 EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/59#issuecomment-4267538238
---
 
### 3.6 Pruebas implementadas — HU-14
https://github.com/Maria-Olaya/Rallye-proyect/issues/60
 
| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU14-01 | Unitaria — flujo feliz | GET retorna los datos actuales de la moto para precargar el formulario | ✅ PASS |
| CP-HU14-02 | Unitaria — flujo alternativo | GET con pk inexistente retorna 404 | ✅ PASS |
| CP-HU14-03 | Unitaria — flujo feliz | PUT con datos válidos actualiza los campos correctamente en BD | ✅ PASS |
| CP-HU14-04 | Integración — flujo feliz | Tras PUT exitoso el catálogo público refleja los datos actualizados | ✅ PASS |
| CP-HU14-05 | Unitaria — flujo alternativo | PUT con pk inexistente retorna 404 | ✅ PASS |
| CP-HU14-06 | Control de acceso | PUT sin token JWT retorna 401 y los datos originales permanecen intactos | ✅ PASS |
| CP-HU14-07 | Caja negra — validación | PUT con cilindraje = 0 retorna 400 y no modifica la moto | ✅ PASS |
| CP-HU14-08 | Caja negra — validación | PUT con precio negativo retorna 400 y no modifica la moto | ✅ PASS |
| CP-HU14-09 | Caja negra — validación | PUT con año fuera del rango válido retorna 400 | ✅ PASS |
| CP-HU14-10 | Unitaria — flujo feliz | PATCH actualiza solo el campo enviado y deja los demás intactos | ✅ PASS |
| CP-HU14-11 | Control de acceso | PATCH sin token JWT retorna 401 y los datos originales permanecen intactos | ✅ PASS |
| CP-HU14-12 | Integración | Todos los campos modificados via PUT persisten correctamente en BD | ✅ PASS |
 
**Resultado:** 12 tests · OK · sin fallos.
 EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/60#issuecomment-4267542272
---

### 3.7 Pruebas implementadas — HU-15
https://github.com/Maria-Olaya/Rallye-proyect/issues/61

| CP | Tipo | Escenario | Resultado |
|---|---|---|---|
| CP-HU15-01 | Caja negra — flujo feliz | Admin autenticado desactiva moto activa: `activa=False` en BD, respuesta contiene `"mensaje"` | ✅ PASS |
| CP-HU15-02 | Integración — visibilidad | Moto desactivada deja de aparecer en el catálogo público (`/api/catalog/motocicletas/`) | ✅ PASS |
| CP-HU15-03 | Base de datos — registro | Moto desactivada permanece en BD con `activa=False` tras el PATCH | ✅ PASS |
| CP-HU15-04 | Control de acceso | PATCH sin token JWT a `/desactivar/` retorna 401 · `activa=True` intacto en BD | ✅ PASS |
| CP-HU15-05 | Caja negra — ID inválido | PATCH a `/motocicletas/99999/desactivar/` retorna 404 | ✅ PASS |
| CP-HU15-06 | Caja negra — estado duplicado | Desactivar moto ya inactiva retorna 400 · respuesta contiene `"error"` | ✅ PASS |
| CP-HU15-07 | Integración — aislamiento | Al desactivar una moto, las demás motos activas siguen visibles en el catálogo público | ✅ PASS |
| CP-HU15-08 | Caja negra — flujo feliz | Admin autenticado activa moto inactiva: `activa=True` en BD, respuesta contiene `"mensaje"` | ✅ PASS |
| CP-HU15-09 | Integración — visibilidad | Moto activada aparece en el catálogo público tras el PATCH | ✅ PASS |
| CP-HU15-10 | Caja negra — estado duplicado | Activar moto ya activa retorna 400 · respuesta contiene `"error"` | ✅ PASS |
| CP-HU15-11 | Control de acceso | PATCH sin token JWT a `/activar/` retorna 401 · `activa=False` intacto en BD | ✅ PASS |
| CP-HU15-12 | Caja negra — ID inválido | PATCH a `/motocicletas/99999/activar/` retorna 404 | ✅ PASS |
| CP-HU15-13 | Listado admin | GET autenticado a `/api/catalog/motocicletas/admin/` retorna activas e inactivas | ✅ PASS |
| CP-HU15-14 | Control de acceso | GET sin token a `/admin/` retorna 401 | ✅ PASS |
| CP-HU15-15 | Serializer | Cada objeto en el listado admin incluye el campo `"activa"` | ✅ PASS |

Resultado: 15 tests · OK · sin fallos.
EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/61#issuecomment-4267525288

---

### 3.8 Pruebas implementadas — HU-08
https://github.com/Maria-Olaya/Rallye-proyect/issues/78

| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU08-01 | Unitaria — flujo feliz | Endpoint retorna lista de modelos únicos sin duplicados | ✅ PASS |
| CP-HU08-02 | Control de acceso | Endpoint de modelos no requiere autenticación | ✅ PASS |
| CP-HU08-03 | Unitaria — flujo feliz | Endpoint retorna los años asociados a un modelo existente | ✅ PASS |
| CP-HU08-04 | Caja negra — flujo alternativo | Modelo inexistente retorna HTTP 404 | ✅ PASS |

**Resultado:** 4 tests · OK · sin fallos.  
EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/78#issuecomment-4293318862
---

### 3.9 Pruebas implementadas — HU-09
https://github.com/Maria-Olaya/Rallye-proyect/issues/79

| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU09-01 | Unitaria — flujo feliz | Se registra correctamente una consulta de repuesto | ✅ PASS |
| CP-HU09-02 | Base de datos | Los datos de la consulta se guardan correctamente en BD | ✅ PASS |
| CP-HU09-03 | Caja negra — validación | Campo `repuesto_nombre` vacío retorna 400 | ✅ PASS |
| CP-HU09-04 | Caja negra — validación | Local inexistente retorna 400 | ✅ PASS |
| CP-HU09-05 | Unitaria — flujo feliz | Se genera URL de WhatsApp cuando se envía un local válido | ✅ PASS |
| CP-HU09-06 | Unitaria — flujo alternativo | Sin local el campo `whatsapp_url` es `null` | ✅ PASS |
| CP-HU09-07 | Control de acceso | Endpoint no requiere autenticación | ✅ PASS |

**Resultado:** 7 tests · OK · sin fallos.  
EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/79#issuecomment-4293322426

---
### 3.10 Pruebas implementadas — HU-10
https://github.com/Maria-Olaya/Rallye-proyect/issues/72

| **CP** | **Tipo** | **Escenario** | **Resultado** |
|---|---|---|---|
| CP-HU10-01 | Unitaria — flujo feliz | Cotización sin local genera desglose completo, radicado con prefijo `COT-` y WhatsApp genérico de la empresa | ✅ PASS |
| CP-HU10-02 | Base de datos | Los datos del cliente y el desglose calculado se guardan correctamente en BD | ✅ PASS |
| CP-HU10-03 | Integración | Si el cliente proporciona email, se envía exactamente un correo con el radicado en el asunto | ✅ PASS |
| CP-HU10-04 | Flujo alternativo | Sin email del cliente no se envía correo y `correo_cotizacion_enviado` queda en `False` | ✅ PASS |
| CP-HU10-05 | Caja negra — validación | `motocicleta_id` inexistente retorna 400 y no se crea ninguna cotización en BD | ✅ PASS |
| CP-HU10-06 | Caja negra — validación | Motocicleta inactiva retorna 400 con error en `motocicleta_id` | ✅ PASS |
| CP-HU10-07 | Caja negra — validación | Local inactivo retorna 400 con error en `local_id` | ✅ PASS |
| CP-HU10-08 | Unitaria — flujo feliz | Cotización con local genera WhatsApp apuntando al teléfono del local e incluye el radicado | ✅ PASS |
| CP-HU10-09 | Integración | Usuario autenticado queda asociado a la cotización en BD | ✅ PASS |
| CP-HU10-10 | Control de acceso | Usuario anónimo puede cotizar; `cotizacion.usuario` queda en `None` | ✅ PASS |
| CP-HU10-11 | Normalización | Campos nombre, teléfono y comentario se guardan sin espacios al inicio ni al final | ✅ PASS |
| CP-HU10-12 | Unicidad | Dos cotizaciones creadas en la misma sesión obtienen radicados distintos | ✅ PASS |

**Resultado:** 12 tests · OK · sin fallos.  
EVIDENCIAS: https://github.com/Maria-Olaya/Rallye-proyect/issues/72#issuecomment-4288012397
---
### 3.11 Tipos de prueba utilizados
 
**Unitarias con Django TestCase:** prueban una sola función, método o endpoint de forma
aislada, con datos controlados creados directamente en la base de datos de prueba.
Son el tipo predominante porque permiten verificar comportamientos específicos como
validaciones de campos, restricciones de negocio y respuestas de error sin depender
de otros módulos.
 
**De integración:** verifican que varios componentes del sistema funcionan correctamente
en conjunto: el endpoint recibe la petición, la lógica de negocio la procesa y la
base de datos persiste el resultado de forma correcta.
 
**De control de acceso:** verifican que los endpoints protegidos rechazan peticiones
sin token JWT válido con código 401. Se aplican a las funcionalidades del panel
administrativo donde la autenticación es un requisito de seguridad explícito.
 
---
 
### 3.12 Coherencia con casos de prueba manuales
 
Las pruebas automáticas no reemplazan los casos de prueba manuales definidos en las
historias de usuario, sino que los complementan. Los casos de prueba manuales cubren
aspectos que requieren juicio humano como la usabilidad, la claridad visual del
catálogo y la experiencia de navegación. Las pruebas automáticas se enfocan en la
corrección lógica del backend: que los datos sean correctos, que las restricciones
se cumplan y que los errores retornen los códigos HTTP esperados.
 
---
 
### 3.13 Ejecución automática en pull requests
 
El repositorio cuenta con un workflow de GitHub Actions
(`.github/workflows/quality.yml`) que ejecuta Ruff y las pruebas automáticas
en cada pull request hacia `main`. Un PR no puede hacer merge si alguna prueba falla.
```yaml
  django-tests:
    name: Pruebas automaticas Django
    runs-on: ubuntu-latest
 
    steps:
      - name: Checkout del codigo
        uses: actions/checkout@v4
 
      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
 
      - name: Instalar dependencias
        run: pip install -r backend/requirements.txt
 
      - name: Ejecutar pruebas
        run: cd backend && python manage.py test
        env:
          SECRET_KEY: test-secret-key
          DEBUG: "True"
```
 
<img src="https://github.com/user-attachments/assets/488f8a95-9c76-4632-9c8f-39375f1eb669" />

<img src="https://github.com/user-attachments/assets/251b4849-9dd8-499d-8a5f-0fe2de1798d7" />

<img src="https://github.com/user-attachments/assets/3d358d14-8a2f-4e2b-b66b-b7ffbbf69cd6" />

<img src="https://github.com/user-attachments/assets/08e3fb3e-c63a-418e-8da2-0f5e7d90263b" />

<img src="https://github.com/user-attachments/assets/5faa8764-4e2f-47f1-9213-436b864a9464" />


---
 
### 3.14 Control de coverage
```bash
coverage run --source=. manage.py test
coverage report
```
 
**Coverage total del proyecto: 92%**
 
| **Módulo** | **Coverage** |
|---|---|
| catalog/serializers.py | 100% |
| catalog/views.py | 100% |
| catalog/tests.py | 100% |
| catalog/models.py | 90% |
| **Total proyecto** | **92%** |

----- actualizacion (borrar anterior luego de revision final con los chicos
**Coverage total del proyecto: 93%**

| **Módulo** | **Coverage** |
|---|---|
| catalog/models.py | 90% |
| catalog/serializers.py | 86% |
| catalog/views.py | 97% |
| core/models.py | 89% |
| diagnostics/services.py | 89% |
| scheduling/services.py | 78% |
| scheduling/views.py | 49% |
| users/models.py | 93% |
| users/views.py | 94% |
| **Total proyecto** | **93%** |

<img width="1913" height="975" alt="image" src="https://github.com/user-attachments/assets/d83654ca-b3c4-4b51-a521-2a4da31eeda0" />

<img width="1711" height="490" alt="image" src="https://github.com/user-attachments/assets/f5306a56-dc38-466c-a77e-dfd3471c06a8" />

 
El objetivo mínimo de coverage para el sprint 2 es que cada módulo del catálogo
tenga al menos el 80% de sus líneas cubiertas por pruebas automáticas.