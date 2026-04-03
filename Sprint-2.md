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
| **TRANSPORTE** | Viaje | $7.640 | 15 trayectos | $114.600 |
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

Una vez concluida la etapa pre-operacional y con el MVP desarrollado y validado, el presupuesto operacional recoge los costos necesarios para que Software Solutions funcione mes a mes como empresa activa, atendiendo clientes y sosteniendo su operación de manera continua. A diferencia del presupuesto pre-operacional, que corresponde a una inversión única concentrada en un periodo de tres meses orientada a construir el producto inicial, este presupuesto refleja la estructura de costos recurrentes que la empresa debe sostener indefinidamente mientras opera.

Software Solutions mantiene su modelo híbrido con predominio remoto, sin oficina fija, apoyándose en espacios de coworking para reuniones presenciales periódicas. Esa configuración define directamente qué rubros son necesarios y cuáles no aplican en esta etapa.

Los costos se dividen en dos categorías: **costos fijos**, que se mantienen con independencia del número de clientes activos, y **costos variables**, que escalan directamente con cada cliente que la empresa incorpora.

---

##### Costos Fijos

Los costos fijos son aquellos que Software Solutions debe asumir con independencia de cuántos proyectos estén en curso o cuántos clientes tenga activos. Representan la base mínima de operación que la empresa necesita sostener para existir y estar disponible comercialmente. Algunos de estos costos se pagan mensualmente y otros anualmente, según la naturaleza del servicio contratado; en cada caso se indica la periodicidad real del pago.

| **Rubro** | **Periodicidad** | **Valor** |
|---|---|---|
| Hosting corporativo (Render — Starter) | Mensual | $28.000/mes |
| Dominio web (.com — Namecheap) | Anual | $45.120/año |
| Auxilio de conectividad (internet) | Mensual | $173.750/mes |
| Coworking (Regus Medellín) | Mensual | $95.000/mes |
| Contabilidad (Grupcont) | Mensual | $139.900/mes |
| **Total costos fijos mensuales*** | **Mensual** | **$436.650/mes** |
| **Dominio web** | **Anual** | **$45.120/año** |

*El total de costos fijos mensuales excluye el dominio porque su pago real es anual, no mensual.

**Operación de verificación costos fijos mensuales:**
$28.000 + $173.750 + $95.000 + $139.900 = **$436.650 COP/mes**

---

##### Justificación detallada de costos fijos

###### 1.1.7.1 Hosting corporativo — Render, plan Starter

En la etapa operacional, el hosting no cubre las plataformas entregadas a los clientes. Una vez que una solución entra en producción, cada cliente asume el costo de su propio hosting en su entorno, ya que la plataforma desarrollada pasa a ser un activo operativo del negocio del cliente. Lo que Software Solutions necesita alojar de forma permanente en esta etapa es su **propio sitio web corporativo**, que es el canal digital desde el cual la empresa presenta su propuesta de valor, recibe contactos comerciales y construye credibilidad ante potenciales clientes.

Sin un sitio corporativo activo y disponible en internet, la empresa no tiene presencia digital propia ni un punto de referencia al que puedan dirigirse las personas que ven sus campañas de publicidad, reciben una recomendación o buscan información sobre el negocio. En una empresa de servicios tecnológicos, carecer de presencia web propia genera una contradicción evidente con su propuesta de valor.

Este hosting es distinto al que se presupuestó en la etapa pre-operacional. Allí el hosting cubría el despliegue del MVP del cliente durante el desarrollo y la validación. Aquí cubre el sitio institucional de Software Solutions como empresa.

Se mantiene el plan Starter de Render, publicado a $7 USD por mes, aplicando la tasa de conversión interna de $4.000 COP/USD establecida desde el presupuesto pre-operacional y mantenida de forma consistente en todos los cálculos que involucran valores en dólares.

Fuente: [render.com/pricing](https://render.com/pricing)

**Operación:** $7 USD × $4.000 COP/USD = **$28.000 COP/mes**

Este costo es fijo porque el sitio corporativo debe permanecer activo con independencia del volumen de actividad comercial del mes.

---

###### 1.1.7.2 Dominio web — Namecheap, extensión .com

El dominio registrado durante la etapa pre-operacional debe renovarse cada año para mantener la presencia digital de la empresa. Al igual que en el caso del hosting, este dominio corresponde al sitio corporativo de Software Solutions, no a las plataformas de los clientes, que gestionan sus propios dominios de forma independiente una vez que la solución entra en producción.

El registro y renovación de dominios no se comercializa por mes en ningún registrador del mercado; plataformas como Namecheap, GoDaddy, Hostinger y DonWeb operan exclusivamente bajo un modelo de pago anual. Por esa razón este rubro se presenta con su valor y periodicidad reales: un pago único de $45.120 COP que se realiza una vez al año para mantener el dominio activo.

Fuente: [namecheap.com/domains/registration/gtld/com/](https://www.namecheap.com/domains/registration/gtld/com/)

**Operación:** $11,28 USD × $4.000 COP/USD = **$45.120 COP/año**

---

###### 1.1.7.3 Auxilio de conectividad — internet

Software Solutions opera bajo un modelo predominantemente remoto, lo que convierte al internet en el recurso de infraestructura más crítico para el funcionamiento del equipo. Sin conexión estable y con las condiciones técnicas adecuadas no es posible desarrollar código, realizar reuniones virtuales con clientes, desplegar soluciones ni utilizar las herramientas colaborativas del equipo de forma confiable.

Dado que cada integrante contrata y paga su propio servicio de internet desde su hogar, la empresa no puede verificar ni controlar qué plan tiene cada persona. Por esa razón el enfoque correcto es definir un auxilio de conectividad fijo por persona, calculado a partir del costo mínimo de un plan que garantice las condiciones técnicas necesarias para el teletrabajo en desarrollo de software.

Se toma como base el plan de menor precio disponible en Medellín que garantiza condiciones mínimas para teletrabajo: **500 megas de fibra óptica simétrica de LIWA**, publicado a $69.500/mes para estratos 1, 2 y 3. La velocidad simétrica es un requisito técnico justificado para el perfil de trabajo del equipo: las videollamadas, el uso de herramientas como GitHub y Figma, y el despliegue de aplicaciones demandan tanto velocidad de descarga como de carga de forma simultánea. Un plan asimétrico estándar no garantiza esas condiciones de manera confiable, especialmente durante sesiones de trabajo colaborativo en tiempo real.

Fuente: [liwa.co/internet-fibra-hogar/](https://liwa.co/internet-fibra-hogar/)

La empresa reconoce el **50% del valor del plan por persona**, asumiendo que el uso del servicio se divide en partes aproximadamente iguales entre actividad laboral y uso personal del hogar. Esta proporción es más honesta y defendible que un porcentaje calculado sobre las horas del día, porque en la práctica la conexión está activa de forma continua y el uso laboral y personal se alternan a lo largo de la jornada sin una separación nítida.

**Operación por persona:** $69.500 ÷ 2 = **$34.750 COP/mes**

**Operación total para 5 integrantes:** $34.750 × 5 = **$173.750 COP/mes**

Este costo es fijo porque la conectividad debe garantizarse para los cinco integrantes con independencia del número de proyectos activos en el mes.

---

###### 1.1.7.4 Coworking — Regus Medellín

Aunque Software Solutions opera bajo un modelo predominantemente remoto, el trabajo en equipo de alta densidad y la relación cercana con clientes activos requieren encuentros presenciales periódicos. Reuniones como revisiones de arquitectura, sesiones de retroalimentación con clientes o espacios de coordinación interna tienen mayor calidad y eficiencia cuando se realizan en persona: la comunicación no verbal, la posibilidad de trabajar sobre materiales físicos o pantallas compartidas en el mismo espacio y la dinámica de grupo que se genera presencialmente no tienen equivalente completo en formato virtual.

Se establece **una reunión presencial mensual** como práctica estándar de la empresa. Esta frecuencia responde a una lógica de balance entre el modelo remoto predominante y la necesidad de mantener cohesión de equipo y relación directa con los clientes activos. Una reunión mensual es suficiente para sostener esa calidad de comunicación sin incurrir en costos de presencialidad diaria ni en la rigidez de una oficina fija.

Para este propósito se utiliza un espacio de coworking en lugar de una oficina permanente porque el modelo de trabajo de la empresa no justifica presencia física diaria, y arrendar una oficina fija generaría un costo mensual significativamente mayor que no se corresponde con el nivel de uso real que tendría el espacio.

Regus Medellín publica una tarifa de **$95.000 por día** para uso de sala de coworking, con infraestructura de internet, mobiliario y energía incluidos. Regus fue seleccionado por ser una de las redes de espacios de trabajo compartido más consolidadas a nivel global, con presencia en Medellín y condiciones de infraestructura profesional adecuadas para reuniones de trabajo técnico y reuniones con clientes.

Fuente: [regus.com/en-gb/colombia/medellin/coworking](https://www.regus.com/en-gb/colombia/medellin/coworking)

**Operación:** $95.000 × 1 día = **$95.000 COP/mes**

Este costo se clasifica como fijo porque la reunión presencial mensual se planifica como práctica regular del equipo, con independencia del número de clientes activos o proyectos en curso durante ese mes.

---

###### 1.1.7.5 Contabilidad — Grupcont

Toda empresa legalmente constituida en Colombia debe cumplir con obligaciones contables y tributarias periódicas, incluyendo la presentación de declaraciones de renta, IVA y retención en la fuente según corresponda. Gestionar estas obligaciones sin un contador profesional expone a la empresa a errores de registro, sanciones por incumplimiento y sobrecostos futuros que superarían con creces el valor del servicio contable mensual.

Se contrata un servicio contable externo básico orientado a microempresas con Grupcont. Este tipo de servicio permite que la empresa cumpla sus obligaciones legales sin necesidad de vincular un contador de planta, lo que es coherente con el tamaño y la etapa actual del negocio. El plan publicado por Grupcont para este perfil de empresa inicia en **$139.900/mes**.

Fuente: [grupcont.com](https://grupcont.com)

**Operación:** **$139.900 COP/mes**

Este costo es fijo porque las obligaciones contables y tributarias son periódicas y no dependen del volumen de ventas ni del número de clientes activos en el mes.

---

##### Costos Variables

Los costos variables son aquellos que escalan directamente con el número de clientes activos que Software Solutions atiende. A mayor número de clientes incorporados, mayor es el desembolso mensual total por estos conceptos. Su estructura permite proyectar con precisión cuánto cuesta atender a cada cliente adicional, información directamente útil para el análisis del punto de equilibrio de la empresa.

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

Este costo es variable porque el volumen de correos enviados y la cantidad de plataformas activas escalan directamente con el número de clientes que la empresa tiene en producción. A más clientes activos, más plataformas generando transacciones y, por tanto, mayor uso del servicio de correo transaccional.

SendGrid publica su plan Essentials a **$19,95 USD por mes**, aplicando la tasa de conversión interna de $4.000 COP/USD establecida en el presupuesto pre-operacional y mantenida de forma consistente en todos los cálculos.

Fuente: [sendgrid.com/pricing](https://sendgrid.com/pricing)

**Operación:** $19,95 USD × $4.000 COP/USD = **$79.800 COP por cliente activo por mes**

---

###### 1.1.7.7 Soporte técnico

Se define una capacidad mínima de soporte de **una hora mensual por cliente activo** como garantía básica de atención post-entrega. Esta hora cubre ajustes menores, resolución de errores reportados por el cliente y acompañamiento en el uso cotidiano de la plataforma entregada. Ofrecer soporte post-entrega diferencia a Software Solutions de proveedores que entregan un producto y no tienen continuidad en la relación con el cliente, y genera confianza y fidelización que puede traducirse en proyectos adicionales o en referencias comerciales.

El costo de esa hora se calcula con base en el **salario del desarrollador backend**, que es el perfil que asume las tareas de soporte técnico dentro del equipo por ser quien tiene mayor conocimiento de la lógica del servidor, los modelos de datos y las integraciones de la plataforma. Se utiliza el mismo valor salarial definido en el presupuesto pre-operacional para mantener consistencia entre los dos documentos financieros del proyecto.

Salario mensual de referencia: $2.700.000 COP
Fuente: [co.computrabajo.com/salarios/desarrollador-backend](https://co.computrabajo.com/salarios/desarrollador-backend)

**Operación horas laborales al mes:** 22 días hábiles × 8 horas/día = **176 horas**

**Operación costo por hora:** $2.700.000 ÷ 176 horas = **$15.341 COP por hora**

Este costo escala con el número de clientes porque cada cliente activo consume como mínimo una hora de soporte mensual garantizado.

---

##### Conclusión del presupuesto operacional

| **Concepto** | **Periodicidad** | **Valor** |
|---|---|---|
| Hosting corporativo | Mensual | $28.000 |
| Dominio web | Anual | $45.120 |
| Auxilio de conectividad | Mensual | $173.750 |
| Coworking | Mensual | $95.000 |
| Contabilidad | Mensual | $139.900 |
| **Total costos fijos mensuales*** | **Mensual** | **$436.650** |
| Costo variable por cliente activo | Mensual | $95.141 |

*Excluye el dominio porque su pago real es anual.

**Operación de verificación costos fijos mensuales:**
$28.000 + $173.750 + $95.000 + $139.900 = **$436.650 COP/mes**

Los costos fijos mensuales de **$436.650** representan la base mínima que Software Solutions debe sostener cada mes para mantenerse operativa y disponible comercialmente, con independencia de cuántos clientes tenga. A estos se suma el pago anual del dominio de **$45.120**, que ocurre una sola vez al año. Esta cifra mensual es el piso financiero de la empresa: mientras no se supere con ingresos, la operación genera déficit.

Los costos variables de **$95.141 por cliente activo** reflejan el costo real de atender a cada cliente adicional una vez que la estructura fija está cubierta. Esta distinción entre fijo y variable es estratégicamente importante porque permite calcular con precisión el punto de equilibrio de la empresa: el número mínimo de clientes activos que se necesita para que los ingresos cubran los costos totales y la operación comience a generar margen positivo, análisis que se desarrolla en la sección siguiente.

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


