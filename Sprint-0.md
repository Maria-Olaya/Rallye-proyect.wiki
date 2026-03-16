##  Sprint 0: Definición del Producto

### Sección 1. Generalidades del Proyecto

#### 1.1 Descripción del problema y solución software
**Breve descripción del problema identificado y del software propuesto como solución, alineado con los retos definidos en clase.**

## Contexto del problema

**Rallye Motor's**, empresa del **Grupo Liscano** dedicada a la venta de motocicletas **Yamaha** y a la prestación de servicio técnico, opera actualmente con procesos de atención al cliente mayoritariamente **manuales y fragmentados**, apoyados en canales informales como **WhatsApp** y la **atención presencial directa**.

Esta situación genera:

- Dificultad para centralizar la información de productos y servicios.
- Procesos de atención poco estandarizados entre sedes.
- Baja eficiencia en la gestión de citas para servicio técnico.
- Pérdida de oportunidades comerciales por falta de un canal digital estructurado.

Adicionalmente, el cliente manifestó que un sistema limitado únicamente a un **catálogo informativo** no aporta suficiente valor **operativo ni comercial** para el negocio.

---

## Solución software propuesta

Se propone el desarrollo de una **solución web** orientada a la digitalización de la atención comercial y operativa de **Rallye Motor's**, enfocada inicialmente en los **locales rojos (Yamaha)**, que permita:

- Visualizar un **catálogo digital de motocicletas Yamaha** con información clara y centralizada.
- Facilitar el **agendamiento de citas** para el servicio técnico.
- Integrar el sistema con el canal de atención por **WhatsApp**.
- Servir como base para la **optimización de procesos internos** y la incorporación de **futuros módulos de gestión**.

La solución busca **mejorar la experiencia del cliente**, **agilizar la atención** y **aportar valor real al negocio** desde el primer **MVP**.


#### 1.2 Personas y roles del proyecto

| Nombre | Correo institucional | Rol |
|------|----------------------|-----|
| Isabela Acosta Pareja | iacostap@eafit.edu.co |  Desarrolladora   |
| Sofia Acosta Pareja  |sacostap@eafit.edu.co|  Desarrolladora   |
| William Andrés Henao López |wahenaol@eafit.edu.co|  Desarrollador   |
|María Mercedes Olaya López|mmolayal@eafit.edu.co|   Desarrolladora  |
|David Alejandro Ramírez |daramirez9@eafit.edu.co|  Desarrollador   |
|DAlexandra Caro| sistemas@rallyemotors.com.co|Product Owner|

#### 1.3 Público objetivo y contexto
- Descripción de los tipos de usuarios que interactuarán con el sistema.
- Sistemas de software y hardware relacionados.

##### 1.3.1 Cliente objetivo 
###### 1.3.1.1 Cliente objetivo principal

Personas adulta interesadas en la compra de motocicletas **Yamaha** o que ya son propietarias de una, en especial que residen en la región de **Urabá y la Costa Atlántica**, y que presentan dificultades para acceder de forma **ágil, clara y centralizada** a información comercial y a la gestión de servicios técnicos.

En particular, se trata de clientes que:

- Necesitan comparar referencias de motocicletas antes de una decisión de compra.
- Requieren agendar servicios técnicos sin depender exclusivamente de atención presencial.
- Utilizan **WhatsApp** como canal principal de comunicación con la empresa.
- Valoran la rapidez, la claridad en la información y la atención directa.

---

####### 1.3.1.1.1 Problema central del cliente

Personas que necesitan comprar o dar mantenimiento a su motocicleta **Yamaha** y que, debido a procesos de atención **manuales y poco estructurados**, sufren demoras, desinformación y fricción al intentar acceder a productos o servicios.

Este problema es **operativo y recurrente**, no ocasional, y afecta directamente la **experiencia del cliente** y la **conversión comercial**.

---

####### 1.3.1.1.2 Segmentación del cliente objetivo

**Demográfica**

- Adultos jóvenes y adultos.
- Clientes económicamente activos.
- Propietarios actuales o potenciales de motocicletas Yamaha.

**Geográfica**

Municipios de operación de **Rallye Motor's**:

- Chigorodó  
- Carepa  
- Turbo  
- Apartadó  
- Necoclí  
- Arboletes  
- Montería  
- Sincelejo  

**Psicográfica**

- Valoran la practicidad y el ahorro de tiempo.
- Prefieren resolver dudas rápidamente.
- Confían en marcas reconocidas y en atención directa.
- Buscan seguridad en la inversión de su motocicleta.

**Conductual**

- Investigan antes de comprar.
- Se comunican principalmente por **WhatsApp**.
- Toman decisiones influenciadas por la claridad de la información y la rapidez en la respuesta.
- Abandonan procesos cuando perciben lentitud o falta de seguimiento.


---

###### 1.3.1.2 Cliente objetivo secundario (usuario interno)

Personal operativo de Rallye Motor's – locales rojos

Incluye:

- Asesores comerciales.
- Personal de servicio técnico.
- Administradores de local.

Este grupo requiere:

- Centralizar información de productos y servicios.
- Reducir reprocesos en la atención al cliente.
- Contar con un canal digital que complemente y ordene el uso de **WhatsApp**.
- Mejorar la trazabilidad de solicitudes y citas.


---

##### 1.3.2 Contexto tecnológico

###### 1.3.2.1 Hardware

- Dispositivos utilizados por clientes y asesores.

###### 1.3.2.2 Software y sistemas relacionados

- Navegadores web modernos.
- **WhatsApp** como canal de atención principal.
- Sistemas internos existentes **no integrados** en la fase inicial del MVP.



incluir un **diagrama de contexto** que represente las relaciones

---
# 1.4 Descripción del proceso de interacción

El sistema web de **Rallye Motor’s** define claramente **dos tipos de usuario**, cada uno con diferentes niveles de acceso y responsabilidades. Esta diferenciación permite estructurar la interacción con el sistema de manera coherente con los procesos reales del negocio, separando las funcionalidades dirigidas a los clientes de aquellas orientadas a la gestión operativa del taller.

---

# 1.4.1 Tipos de usuario

## Usuario cliente (sin autenticación)

El **cliente** accede al sistema web sin necesidad de crear una cuenta o iniciar sesión.  
Desde la página principal puede navegar libremente entre las diferentes secciones de la plataforma para consultar información, cotizar productos o solicitar servicios.

Este tipo de usuario interactúa principalmente con los módulos informativos y comerciales del sistema.

---

## Administrador de local (con autenticación)

El **administrador de local** accede al sistema mediante **inicio de sesión**, utilizando credenciales previamente registradas.

Este usuario tiene acceso al **panel administrativo**, desde donde puede gestionar información del local, visualizar la agenda de servicios técnicos, registrar diagnósticos de atención y consultar información comercial relevante para la operación del negocio.

---

# 1.4.2 Flujo general del cliente (usuario externo)

## Paso 1 · Acceso al sistema

El cliente accede a la aplicación web. Desde la página principal puede navegar libremente entre las secciones disponibles del sistema sin necesidad de autenticarse.

---

# MÓDULO 1 · Mapa de sedes y contexto operativo

El cliente puede visualizar un **mapa interactivo** que muestra las sedes donde opera Rallye Motor’s.

Desde este módulo el usuario puede:

- Identificar las sedes mediante marcadores visuales en el mapa.
- Seleccionar un local específico para consultar:

  - Dirección  
  - Información de contacto y horarios
  - Servicios disponibles (comercio y/o taller)

Este módulo cumple una función **informativa y de orientación**, permitiendo al usuario conocer las ubicaciones físicas donde se prestan los servicios de la empresa.

---

# MÓDULO 2 · Repuestos

El cliente accede a la sección **Repuestos** desde el menú principal del sistema.

En esta sección el sistema guía al usuario mediante un flujo de preguntas relacionadas con:

- Referencia o línea de motocicleta  
- Modelo o año  

A partir de esta información, el sistema consulta la base de datos y muestra únicamente **repuestos originales Yamaha** compatibles con la motocicleta seleccionada.

Para cada repuesto se presenta información como:

- nombre del repuesto  
- referencia  
- precio estimado  
- disponibilidad informativa por sede  

Si el cliente desea continuar con el proceso de compra o solicitar mayor información, puede comunicarse directamente con el local mediante **WhatsApp**.

La consulta realizada queda registrada en el sistema como **interés comercial** para análisis posterior.

---

# MÓDULO 3 · Catálogo de motocicletas y cotización

## Visualización del catálogo

El cliente accede a la sección **Motocicletas**, donde puede:

- Visualizar el catálogo de motocicletas disponibles.
- Consultar información general, imágenes y características básicas de cada modelo.

---

## Detalle de motocicleta

Desde el catálogo el cliente puede seleccionar una motocicleta específica y acceder a la opción **Ver detalles**, donde se muestra información ampliada del modelo, incluyendo especificaciones y características relevantes.

---

## Cotización de motocicleta

Desde la vista de detalles el cliente puede seleccionar la opción **Cotizar motocicleta**.

El sistema:

- Calcula automáticamente el valor total estimado de la motocicleta.
- Presenta un desglose de costos asociados.
- Genera un **radicado de cotización**.

Finalmente, el cliente es redirigido al **WhatsApp del local** para continuar el proceso comercial utilizando el radicado como referencia.

---

# MÓDULO 4 · Servicio técnico

## Agendamiento del servicio técnico

El cliente accede a la sección **Agendamientos** y selecciona la opción **Agendar servicio técnico**.

Para completar el proceso de agendamiento el usuario debe registrar tres tipos de información.

### Datos personales del cliente

El usuario ingresa información básica de contacto.

Estos datos permiten identificar al cliente y asociar la cita con la persona que solicita el servicio.

---

### Datos de la motocicleta

El sistema solicita información básica de la motocicleta que será atendida, como:

- Referencia de la motocicleta
- Modelo o año

Esta información permite registrar correctamente el vehículo que será atendido en el taller.

---

### Datos del servicio técnico

El usuario debe seleccionar la información relacionada con la atención del taller:

- **Sede de atención**
- **Categoría de servicio técnico**
- **Fecha del servicio**
- **Franja horaria disponible**

La disponibilidad de horarios se calcula automáticamente a partir de:

- la **hora de apertura y cierre del local**
- el **número de mecánicos disponibles**
- las **citas previamente registradas**

El sistema divide la jornada del taller en **franjas horarias de atención de dos horas**.

Cada franja horaria permite un número máximo de citas igual al número de mecánicos disponibles en el local.

Con base en esta información el sistema:

- muestra únicamente **horarios con cupos disponibles**
- evita sobrecargar la agenda del taller

---

## Categorías de servicio técnico

Para facilitar el agendamiento, el sistema permite al cliente seleccionar una **categoría de servicio técnico** según la necesidad de su motocicleta. Estas categorías orientan la atención del taller y ayudan a clasificar el tipo de revisión solicitada.

### Mantenimiento general

Se enfoca en conservar la motocicleta en buen estado y prevenir fallas, con el fin de alargar su vida útil y mantener su rendimiento en el uso diario.

**Ejemplos:**

- Cambio de aceite de motor
- Limpieza o cambio de filtro de aire
- Ajuste y lubricación de cadena
- Revisión y ajuste de frenos
- Revisión de luces, pito y tablero
- Ajustes básicos de tornillería

### Revisión general

Se enfoca en una inspección completa del estado mecánico y eléctrico de la motocicleta, con el fin de detectar fallas actuales o futuras y recomendar mantenimientos o reparaciones antes de que el problema sea mayor.

**Ejemplos:**

- Revisión de motor (ruidos, fugas o vibraciones)
- Revisión del sistema de frenos
- Revisión de suspensión delantera y trasera
- Revisión del sistema eléctrico y de batería
- Revisión de llantas y rines
- Revisión de dirección y chasis

### Alistamientos

Se enfoca en preparar la motocicleta para una entrega, un uso específico o una situación puntual, asegurando que la moto esté lista, segura y en condiciones adecuadas para rodar.

**Ejemplos:**

- Ajustes generales
- Revisión de niveles
- Calibración de llantas
- Pruebas de funcionamiento
- Limpieza básica o detallada

Este tipo de servicio puede aplicar, por ejemplo, en la entrega de una motocicleta nueva o de una motocicleta recién reparada.

### Revisión por garantía

Se enfoca en evaluar fallas cubiertas por la garantía del fabricante o distribuidor, determinando si el problema corresponde a una condición de fabricación para realizar el trámite correspondiente sin costo para el cliente.

**Ejemplos:**

- Diagnóstico técnico del problema
- Verificación de condiciones de garantía
- Revisión de historial de mantenimientos
- Elaboración de reporte técnico y soporte fotográfico
- Gestión con la marca o el proveedor

---

## Confirmación del agendamiento

Una vez el usuario completa la información del formulario y confirma la solicitud:

- el sistema registra la cita en la base de datos
- envía un **correo electrónico de confirmación** al cliente con los detalles de la cita

El cliente puede **cancelar la cita hasta un día antes de la fecha programada**.

---

## Atención presencial y cierre del servicio

El servicio técnico se realiza de forma **presencial en el taller**.

Una vez finalizada la atención:

- el administrador registra el **diagnóstico del servicio realizado**
- el sistema genera un **radicado del servicio**
- el radicado se envía al cliente por **correo electrónico**

---

# 1.4.3 Flujo del administrador de local

## Acceso al sistema

El administrador accede al sistema mediante **inicio de sesión**, ingresando sus credenciales en la plataforma.

Una vez autenticado, el sistema permite el acceso a las funcionalidades administrativas del local.

---

# MÓDULO 5 · Panel administrativo

Una vez autenticado, el administrador accede al **panel administrativo**, desde el cual puede realizar diversas tareas relacionadas con la operación del taller y la gestión comercial.

Entre las funcionalidades disponibles se encuentran:

- Visualizar la **agenda de servicios técnicos**, consultando las citas registradas por **fecha y franja horaria**
- Registrar diagnósticos de servicios realizados
- Visualizar **resúmenes y estadísticas comerciales** (consultas de repuestos y cotizaciones)
- **Agregar, editar o desactivar motocicletas** dentro del catálogo
- Actualizar la **información general del local** (dirección, teléfono, servicios, horarios de atención y número de mecánicos)

Este módulo tiene un enfoque **administrativo, informativo y de control**, apoyando la gestión del taller sin reemplazar la atención presencial que se realiza en el local.

---

---

#### Diagrama de flujo

🔗 [Ver diagrama de flujo del admi](https://github.com/SoFia1023/experimentado-flujos/blob/main/README%20(2).md)

<img src="https://github.com/SoFia1023/experimentado-flujos/blob/main/WhatsApp%20Image%202026-03-15%20at%203.55.36%20PM.jpeg" 
     width="600" 
     alt="Flujo del administrador">


<img src="https://github.com/user-attachments/assets/b556e953-50be-40c8-b444-4de36a444e55" width="600" alt="Moto WhatsApp Cotización">



#### Diagrama de contexto general
<img src="https://github.com/user-attachments/assets/93978919-ed72-40a1-9e17-549887ece6b9" width="900" alt="Diagrama de contexto general">


#### 1.5 Glosario de términos

| Término | Definición |
|--------|-----------|
| **Administrador de local** | Usuario interno del sistema responsable de gestionar la operación del taller en un local específico, incluyendo la disponibilidad del taller por jornadas, la agenda de servicios técnicos, el registro de diagnósticos, la gestión del catálogo y la visualización de indicadores. |
| **Agendamiento** | Proceso mediante el cual un cliente selecciona una sede, categoría de servicio técnico, una fecha y hora del taller para la atención presencial de su motocicleta. |
| **Aplicación web** | Plataforma digital accesible desde un navegador que centraliza la información, registros y flujos del sistema sin requerir instalación. |
| **Base de datos** | Repositorio estructurado donde se almacena la información del sistema, incluyendo clientes, motocicletas, sedes, locales, servicios técnicos, diagnósticos, cotizaciones y registros operativos. |
| **Catálogo de motocicletas** | Módulo del sistema que presenta las motocicletas disponibles, sus especificaciones técnicas y opciones de cotización. |
| **Cliente** | Usuario externo que interactúa con el sistema para consultar información, agendar servicios técnicos, cotizar motocicletas o contactar a la empresa. |
| **Cotización** | Cálculo estimado del valor de una motocicleta, generado automáticamente por el sistema a partir de la información registrada y los costos asociados. |
| **Diagnóstico** | Resultado técnico del servicio técnico realizado a una motocicleta, registrado por el administrador del local y asociado a un radicado. |
| **Disponibilidad** | Indica en qué jornadas y horarios el taller se encuentra abierto y habilitado para prestar servicios técnicos. |
| **Jornada de atención** | Intervalo de tiempo predefinido en el que el taller presta servicios técnicos (por ejemplo, jornada de mañana o jornada de tarde-noche). |
| **Sede** | Ciudad o zona geográfica donde Rallye Motor’s tiene presencia operativa. |
| **Local** | Punto físico específico ubicado dentro de una sede, donde se prestan servicios de comercio y/o servicio técnico, y desde el cual se gestiona la atención presencial a los clientes. |
| **Mapa interactivo** | Representación visual de las sedes y locales del negocio que permite al cliente consultar su ubicación e información asociada. |
| **Mecánico** | Recurso humano especializado encargado de ejecutar los servicios técnicos sobre las motocicletas dentro del taller. |
| **Módulo** | Componente funcional independiente del sistema que agrupa funcionalidades relacionadas. |
| **Panel administrativo** | Interfaz exclusiva para el administrador del local que permite gestionar la operación del taller, el catálogo de motocicletas y consultar indicadores del sistema. |
| **Proceso presencial** | Actividad que se ejecuta físicamente en un local y cuya operación no es automatizada completamente por el sistema. |
| **Radicado** | Código único generado por el sistema para identificar y dar seguimiento a un servicio técnico o a una cotización. |
| **Servicio técnico** | Proceso presencial mediante el cual se realizan trabajos mecánicos, eléctricos o de mantenimiento sobre una motocicleta, clasificado por categorías según la necesidad del cliente. |
| **Mantenimiento General** | Categoría de servicio técnico orientada a conservar la motocicleta en buen estado y prevenir fallas, con el objetivo de prolongar su vida útil y mantener un rendimiento óptimo durante su uso diario. |
| **Revisión General** | Categoría de servicio técnico enfocada en la inspección integral del estado mecánico y eléctrico de la motocicleta, con el fin de identificar fallas actuales o potenciales y recomendar acciones de mantenimiento o reparación preventiva. |
| **Alistamientos** | Categoría de servicio técnico destinada a preparar la motocicleta para su entrega, uso específico o una situación puntual, garantizando que se encuentre en condiciones seguras y óptimas para su operación. |
| **Revisión por Garantía** | Categoría de servicio técnico orientada a evaluar fallas cubiertas por la garantía del fabricante o distribuidor, determinando si corresponden a defectos de fabricación y gestionando el trámite correspondiente sin costo para el cliente. |
| **Sistema** | Conjunto de módulos, procesos y datos que soportan digitalmente la operación de Rallye Motor’s. |
| **Usuario externo** | Persona que interactúa con el sistema sin pertenecer a la organización y sin requerir autenticación. |
| **WhatsApp** | Canal externo de comunicación utilizado para continuar procesos comerciales o de atención iniciados en el sistema. |

---

### Sección 2. Determinación de necesidades

#### 2.1 Requisitos Funcionales


| ID   | Requisito | Descripción | Tareas |
|------|----------|------------|--------|
| RF-01 | Agendar servicio técnico | **Como** usuario, **quiero** agendar un servicio técnico seleccionando una categoría, **para** que mi motocicleta sea atendida según su necesidad. | • Diseñar formulario de agendamiento<br>• Configurar selección de categoría de servicio<br>• Configurar selección de sede, fecha y hora<br>• Validar disponibilidad de horarios<br>• Guardar cita en base de datos |
| RF-02 | Cancelar cita de servicio técnico | **Como** usuario, **quiero** cancelar una cita de servicio técnico, **para** desistir del proceso antes de la atención presencial. | • Implementar búsqueda de cita por placa<br>• Mostrar información de la cita encontrada<br>• Habilitar opción de cancelación<br>• Validar restricción de tiempo (máximo un día antes)<br>• Actualizar estado de cita en base de datos |
| RF-03 | Recibir confirmación del servicio técnico | **Como** usuario, **quiero** recibir un correo de confirmación del servicio técnico, **para** tener constancia de mi cita agendada. | • Configurar servicio de envío de correos (SMTP o API)<br>• Diseñar plantilla de confirmación<br>• Incluir fecha, hora, sede y categoría<br>• Enviar correo automáticamente tras agendamiento<br>• Registrar estado de envío |
| RF-04 | Registrar diagnóstico del servicio | **Como** administrador del local, **quiero** registrar el diagnóstico del servicio técnico realizado, **para** dejar evidencia del trabajo efectuado y generar un radicado. | • Diseñar formulario de diagnóstico<br>• Implementar búsqueda del servicio por placa<br>• Asociar diagnóstico al servicio técnico<br>• Generar radicado único automático<br>• Guardar diagnóstico en la base de datos |
| RF-05 | Enviar radicado por correo | **Como** administrador del local, **quiero** enviar el radicado al correo electrónico, **para** que el usuario tenga soporte del servicio realizado. | • Generar documento PDF del diagnóstico<br>• Configurar envío automático de correo<br>• Adjuntar radicado en PDF<br>• Validar envío correcto<br>• Registrar confirmación de envío |
| RF-06 | Recibir notificación de cancelación | **Como** administrador del local, **quiero** recibir una notificación por correo cuando se cancele una cita, **para** reorganizar la agenda de atención. | • Detectar evento de cancelación de cita<br>• Diseñar plantilla de notificación por correo<br>• Incluir información relevante de la cita cancelada<br>• Enviar notificación automáticamente al administrador<br>• Registrar evento en el sistema |
| RF-07 | Iniciar sesión | **Como** administrador del local, **quiero** iniciar sesión en el sistema, **para** acceder al panel administrativo. | • Diseñar formulario de inicio de sesión<br>• Implementar validación de credenciales<br>• Restringir acceso a cuentas registradas<br>• Gestionar sesión segura<br>• Redirigir al panel administrativo |
| RF-08 | Registrar interés en repuestos | **Como** sistema, **quiero** registrar las consultas de repuestos realizadas, **para** generar información comercial y estadística. | • Capturar datos de consulta realizada<br>• Guardar modelo y repuesto consultado<br>• Registrar fecha y sede asociada<br>• Almacenar datos en tabla estadística<br>• Validar integridad de registros |
| RF-09 | Consultar repuestos | **Como** usuario, **quiero** consultar repuestos mediante preguntas guiadas, **para** encontrar el repuesto adecuado para mi motocicleta. | • Diseñar flujo de preguntas guiadas (modelo, año, referencia)<br>• Implementar lógica condicional de filtrado<br>• Consultar base de datos de repuestos<br>• Mostrar resultados coincidentes<br>• Permitir reiniciar búsqueda |
| RF-10 | Cotizar motocicleta | **Como** usuario, **quiero** cotizar una motocicleta, **para** conocer su valor total estimado. | • Diseñar formulario de cotización<br>• Calcular precio base + adicionales<br>• Aplicar impuestos y costos estimados<br>• Mostrar resumen detallado<br>• Permitir envío de cotización por correo |
| RF-11 | Visualizar catálogo de motocicletas | **Como** usuario, **quiero** visualizar el catálogo de motocicletas, **para** conocer las motocicletas que maneja Rallye Motor's. | • Diseñar vista de catálogo (grid o lista)<br>• Mostrar imagen, referencia y precio<br>• Consultar datos desde base de datos<br>• Optimizar carga de imágenes<br>• Validar correcta visualización en dispositivos móviles |
| RF-12 | Filtrar catálogo de motocicletas | **Como** usuario, **quiero** filtrar el catálogo de motocicletas, **para** encontrar modelos según mis intereses. | • Implementar filtros por precio, referencia o categoría<br>• Aplicar lógica dinámica de filtrado<br>• Actualizar resultados en tiempo real<br>• Validar combinación de filtros múltiples |
| RF-13 | Agregar motocicleta al catálogo | **Como** administrador del local, **quiero** agregar una motocicleta al catálogo, **para** ampliar las ofertas. | • Diseñar formulario de creación<br>• Validar campos obligatorios<br>• Subir imagen del modelo<br>• Guardar en base de datos<br>• Reflejar en catálogo público |
| RF-14 | Editar motocicleta del catálogo | **Como** administrador del local, **quiero** editar una motocicleta del catálogo, **para** actualizar su información. | • Implementar opción de edición<br>• Cargar datos actuales en formulario<br>• Validar cambios<br>• Actualizar registro en base de datos<br>• Refrescar vista pública |
| RF-15 | Desactivar motocicleta del catálogo | **Como** administrador del local, **quiero** desactivar una motocicleta del catálogo, **para** controlar su visibilidad. | • Implementar campo de estado (activo/inactivo)<br>• Habilitar opción de desactivación<br>• Ocultar motocicleta del catálogo público<br>• Mantener registro en base de datos |
| RF-16 | Gestionar información del local | **Como** administrador del local, **quiero** actualizar la información general y los servicios ofrecidos por mi local, **para** mantener la información correcta y actualizada para los usuarios. | • Diseñar interfaz de edición de información<br>• Implementar formulario de actualización (teléfono, dirección, descripción, servicios, horarios de atención)<br>• Validar permisos de administrador autenticado<br>• Guardar cambios en base de datos<br>• Reflejar cambios en vista pública del mapa |
| RF-17 | Visualizar sedes en el mapa | **Como** usuario, **quiero** visualizar las sedes (municipios) donde se encuentra Rallye Motor's, **para** conocer las zonas donde opera la empresa. | • Integrar API de mapas (Google Maps o Leaflet)<br>• Configurar marcadores por municipio<br>• Obtener coordenadas geográficas de cada sede<br>• Mostrar nombre del municipio en cada marcador<br>• Validar correcta visualización en distintos dispositivos |
| RF-18 | Consultar información de un local | **Como** usuario, **quiero** consultar la información de un local desde el mapa, **para** conocer su dirección y los servicios que ofrece. | • Implementar evento clic sobre marcador del mapa<br>• Diseñar ventana emergente (modal o popup)<br>• Mostrar dirección, teléfono y servicios ofrecidos<br>• Conectar información con base de datos<br>• Validar actualización dinámica de datos |
| RF-19 | Visualizar agenda de atención | **Como** administrador del local, **quiero** visualizar la agenda de servicios técnicos, **para** organizar la operación del taller. | • Diseñar vista tipo calendario o lista<br>• Filtrar citas por fecha y sede<br>• Mostrar estado de cada cita<br>• Ordenar por horario<br>• Permitir actualización automática tras cambios |
| RF-20 | Visualizar resumen comercial | **Como** administrador del local, **quiero** visualizar un resumen de consultas y cotizaciones, **para** apoyar la toma de decisiones comerciales. | • Diseñar dashboard comercial<br>• Consultar estadísticas de consultas y cotizaciones<br>• Generar métricas (cantidad, tipo, fecha)<br>• Mostrar gráficos resumidos<br>• Permitir filtrado por período |
| RF-21 | Calcular disponibilidad de citas de un local | **Como** sistema, **quiero** calcular automáticamente las citas disponibles de un local a partir de su horario de apertura, cierre y número de mecánicos, **para** garantizar que solo se ofrezcan horarios reales al momento de agendar. | • Implementar `citas_por_dia(local)` en `scheduling/services.py`<br>• Implementar `generar_citas_para_local(local, fecha)` en `scheduling/services.py`<br>• Calcular slots de 2 horas fijos: `(cierre - apertura) / 2 × num_mecánicos`<br>• Ignorar horas sobrantes que no completan un slot<br>• Evitar generación de citas duplicadas para el mismo local y fecha |


#### 2.2 Requisitos No Funcionales

| ID | Requisito | Descripción | Tareas |
|----|----------|-------------|--------|
| RNF-01 | Usabilidad | **El sistema debe** ofrecer una interfaz clara, intuitiva y coherente para los diferentes tipos de usuario, permitiendo completar los procesos principales sin necesidad de capacitación previa. | • Diseñar interfaz con principios de diseño centrado en el usuario<br>• Mantener coherencia visual en formularios y botones<br>• Implementar validaciones claras con mensajes comprensibles<br>• Diseñar flujos simples para procesos críticos (agendar, cancelar, cotizar)<br>• Realizar pruebas de usabilidad básicas con usuarios de prueba |
| RNF-02 | Rendimiento | **El sistema debe** responder a las acciones del usuario en tiempos adecuados, garantizando una experiencia fluida durante la navegación y el uso de las funcionalidades principales. | • Optimizar consultas a base de datos<br>• Implementar índices en campos frecuentes (placa, fecha, modelo)<br>• Optimizar carga de imágenes del catálogo<br>• Medir tiempos de respuesta en funcionalidades críticas<br>• Configurar compresión y caché en el servidor |
| RNF-03 | Disponibilidad | **El sistema debe** estar disponible de forma continua para la interacción de los usuarios, permitiendo el acceso a la información y funcionalidades en cualquier momento. | • Configurar monitoreo básico del servicio<br>• Implementar manejo de errores y mensajes de indisponibilidad controlados<br>• Realizar copias de seguridad periódicas de la base de datos<br>• Documentar procedimiento de recuperación ante fallos |
| RNF-04 | Seguridad | **El sistema debe** garantizar el acceso seguro a las funcionalidades según el rol del usuario y proteger la información registrada. | • Implementar autenticación para administradores<br>• Configurar control de acceso basado en roles<br>• Encriptar contraseñas almacenadas<br>• Validar entradas del usuario para prevenir inyecciones<br>• Configurar uso de HTTPS en el despliegue |
| RNF-05 | Escalabilidad | **El sistema debe** permitir el crecimiento progresivo de la información gestionada sin requerir cambios estructurales significativos en su diseño. | • Separar lógica de negocio, presentación y datos<br>• Normalizar estructura de base de datos<br>• Implementar paginación en consultas grandes (catálogo, historial)<br>• Documentar estructura para futuras ampliaciones |
| RNF-06 | Mantenibilidad | **El sistema debe** ser fácil de mantener y evolucionar, permitiendo la corrección de errores y la incorporación de mejoras sin afectar la operación general. | • Aplicar estándar de nombramiento PEP 8<br>• Integrar análisis estático con Ruff<br>• Implementar estrategia de ramas (GitHub Flow)<br>• Documentar código y módulos principales<br>• Configurar integración continua para validación automática |
| RNF-07 | Compatibilidad | **El sistema debe** ser accesible desde los principales navegadores web modernos y dispositivos comunes, sin requerir la instalación de software adicional. | • Implementar diseño responsive (CSS adaptable)<br>• Probar funcionamiento en Chrome, Edge y Firefox<br>• Validar correcta visualización en dispositivos móviles<br>• Evitar dependencias de plugins externos<br>• Realizar pruebas de interfaz en diferentes resoluciones |


#### 2.3 Exploración de antecedentes
Identificar al menos **3 aplicaciones similares**.

| Aplicación | URL | Diferenciador |
|-----------|-----|---------------|
| Incolmotos Yamaha Colombia | https://www.incolmotos-yamaha.com.co/home/ | Plataforma corporativa de marca con catálogo, agendamiento y servicios informativos, pero sin cotización aproximada ni asignación de mecánicos que apoye la operación local del concesionario. |
| Mundo Yamaha | https://yamaha-mundoyamaha.com/ | Vitrina digital de un concesionario local enfocada en catálogo y contacto, sin flujos digitales estructurados para revisión, diagnóstico ni continuidad del servicio técnico. |
| Auteco Mobility | https://www.auteco.com.co/ | Portal comercial y corporativo multimarca orientado a difusión y red de distribuidores, sin gestión operativa de citas, selección de mecánicos ni trazabilidad del proceso de servicio. |



---

##### Antecedente 1: Incolmotos Yamaha Colombia

**Aplicación:** Incolmotos Yamaha – Sitio web oficial Colombia  
**URL:** https://www.incolmotos-yamaha.com.co/home/

###### Descripción general

El sitio web de **Incolmotos Yamaha** funciona como la plataforma corporativa oficial de la marca en Colombia. Su enfoque principal es **informativo y comercial**, orientado a la promoción de motocicletas, servicios de marca y la red nacional de distribuidores autorizados.

###### Funcionalidades observablesLocal 1 -turbo

- Catálogo de motocicletas Yamaha.
- Información sobre tecnologías y servicios de la marca.
- Visualización de puntos de atención y distribuidores autorizados.
- Agendamiento de citas de servicio técnico.
- Tienda en línea de repuestos, accesorios y productos oficiales.
- Canales de contacto (WhatsApp, correo electrónico y línea telefónica).
- Información financiera y simulación de crédito.
- Noticias y contenido institucional.

###### Limitaciones frente a la solución propuesta

- No se realiza una cotización aproximada del costo de la motocicleta y sus accesorios, lo que impide agilizar el proceso comercial y obliga al asesor a volver a solicitar información al cliente.
- El agendamiento de citas no muestra asignación explícita de mecánicos ni control de tiempos estándar.

###### Capturas
<img src="https://github.com/user-attachments/assets/36d1e6d2-8fca-4001-9903-ac0edfee5149" width="900" alt="Imagen 1">

<img src="https://github.com/user-attachments/assets/49c7fb97-c0e2-46b9-95f6-0ee731e629f0" width="900" alt="Imagen 2">

<img src="https://github.com/user-attachments/assets/d48db2e1-3105-4c9b-8259-9ea485ac0a85" width="900" alt="Imagen 3">

<img src="https://github.com/user-attachments/assets/3f4fb8cd-4464-4dcd-a5ec-213c2caae60e" width="900" alt="Imagen 4">

---

##### Antecedente 2: Mundo Yamaha

**Aplicación:** Mundo Yamaha  
**URL:** https://yamaha-mundoyamaha.com/

###### Descripción general

**Mundo Yamaha** es la plataforma web de un concesionario local Yamaha. El sitio funciona como una **vitrina digital** para la presentación de motocicletas, productos y servicios, además de servir como canal de contacto con los clientes.

###### Funcionalidades observables

- Catálogo de motocicletas organizado por categorías.
- Información de productos, accesorios y tienda.
- Información general sobre servicio técnico.
- Listado de sucursales y puntos de atención.
- Canales de contacto directos (WhatsApp, teléfono y correo).
- Contenido informativo y noticias relacionadas con la marca.

###### Limitaciones frente a la solución propuesta

- No se evidencia un flujo digital estructurado para la gestión de revisiones y servicios técnicos.
- No se observa asignación de mecánicos ni control de horarios desde el sistema.
- No existe trazabilidad mediante **radicados**.
- No se visualiza continuidad entre consulta, diagnóstico y servicio.

###### Diferenciador frente a la solución Rallye Motor's

Mundo Yamaha ofrece **presencia digital, catálogo y contacto**, mientras que **Rallye Motor's** propone una **plataforma operativa** que organiza citas, diagnósticos, servicios técnicos e intereses comerciales bajo un **flujo controlado y trazable**.

###### Capturas sugeridas

<img src="https://github.com/user-attachments/assets/a7b866d1-bcd0-4bb2-9036-9d8f4bb8b1de" width="900" alt="Imagen 1">

<img src="https://github.com/user-attachments/assets/1a026db4-e13b-4f96-8d0a-3ea31653508f" width="900" alt="Imagen 2">

<img src="https://github.com/user-attachments/assets/16a10f1a-b0b7-4d9f-af33-7a698ac6f7af" width="900" alt="Imagen 3">

<img src="https://github.com/user-attachments/assets/957f4d14-6fa6-41a3-8048-ef5c5fda99ca" width="900" alt="Imagen 4">

<img src="https://github.com/user-attachments/assets/a233b59f-13b5-4eb6-8715-7efd51982f14" width="900" alt="Imagen 5">


---

##### Antecedente 3: Auteco Mobility

**Aplicación:** Auteco Mobility – Sitio web oficial  
**URL:** https://www.auteco.com.co/

###### Descripción general

El sitio web de **Auteco Mobility** funciona como una plataforma **corporativa y comercial** para la promoción de motocicletas, soluciones de movilidad eléctrica y servicios asociados a múltiples marcas. Su enfoque principal es **informativo, comercial y de posicionamiento de marca**, orientado a presentar productos y facilitar el contacto con la red de distribuidores.

###### Funcionalidades observables

- Catálogo de motocicletas organizado por marca y categoría.
- Información general de modelos, características y precios de referencia.
- Visualización de concesionarios y puntos de atención.
- Información sobre servicios, posventa y mantenimiento.
- Canales de contacto (formularios web, WhatsApp y líneas telefónicas).
- Contenido institucional, campañas y noticias.
- Opciones de financiamiento e información comercial.
- Tienda de repuestos.

###### Limitaciones frente a la solución propuesta

- No se realiza una **cotización aproximada del costo total** de la motocicleta, incluyendo posibles costos asociados, lo que limita la preparación previa del proceso comercial.
- No se permite la **selección de mecánico** ni la gestión estructurada de **citas de servicio técnico**, reduciendo el control operativo desde el sistema.

###### Diferenciador frente a la solución Rallye Motor's

**Auteco Mobility** se enfoca en la **difusión de productos, marca y red comercial**, mientras que **Rallye Motor's** plantea una **plataforma operativa y transaccional**, orientada a organizar revisiones, servicios técnicos, cotizaciones y seguimiento mediante **flujos controlados y radicados**.

<img src="https://github.com/user-attachments/assets/7943d187-c954-4d74-a47b-6ed8ef700174" width="900" alt="Imagen 1">

<img src="https://github.com/user-attachments/assets/b9579e33-072f-419d-bcf1-46caa3fa44b1" width="900" alt="Imagen 2">

<img src="https://github.com/user-attachments/assets/2b53cf63-2395-4a91-bda0-f3939c24beac" width="900" alt="Imagen 3">

<img src="https://github.com/user-attachments/assets/54e0e1ea-3b88-4ac8-8e8b-9009f58c355e" width="900" alt="Imagen 4">

<img src="https://github.com/user-attachments/assets/6e87ff71-86cf-4196-803d-547781af4215" width="900" alt="Imagen 5">


---

### Sección 3. User Story Mapping y Backlog

#### 3.1 Story Mapping

**URL:** https://miro.com/app/board/uXjVGGRO-nI=/

#### 3.2 Backlog del Producto

**URL:** https://github.com/users/Maria-Olaya/projects/7/views/8

#### 3.3 Sprint 1 Planning
#### 3.3 Sprint 1 Planning

| Historia | Tareas | Criterios de aceptación | Estimación | Responsable |
|--------|--------|------------------------|------------|-------------|
| HU-01 · Agendar servicio técnico (#15) | • Diseñar formulario de agendamiento<br>• Configurar selección de categoría de servicio<br>• Configurar selección de sede, fecha y hora<br>• Validar disponibilidad de horarios<br>• Guardar cita en base de datos | • El usuario ingresa datos personales (tipo de documento, número de identificación, teléfono y correo electrónico)<br>• El usuario ingresa datos de la motocicleta (referencia, modelo/año) y la sede donde se encuentra<br>• El sistema permite seleccionar una categoría de servicio técnico y programar el servicio con sede, fecha y hora<br>• El sistema muestra únicamente horarios disponibles<br>• La cita queda registrada correctamente en la base de datos | 5 | Isabela Acosta Pareja |
| HU-02 · Cancelar cita de servicio técnico (#16) | • Implementar búsqueda de cita por placa<br>• Mostrar información de la cita encontrada<br>• Habilitar opción de cancelación<br>• Validar restricción de tiempo para cancelar<br>• Actualizar estado de cita en base de datos | • La cancelación solo es posible hasta un día antes de la cita<br>• El usuario cancela la cita usando la placa de la motocicleta<br>• Se muestran los datos de la cita (categoría, fecha, hora y sede)<br>• El estado de la cita se actualiza correctamente en la base de datos | 2 | David Alejandro Ramírez |
| HU-03 · Recibir confirmación del servicio técnico (#18) | • Configurar servicio de envío de correos (SMTP o API)<br>• Diseñar plantilla del correo de confirmación<br>• Incluir información del servicio técnico<br>• Enviar correo automáticamente tras el agendamiento<br>• Registrar estado de envío | • El correo se envía automáticamente tras el agendamiento<br>• Incluye fecha, hora, sede, categoría y duración estimada<br>• El envío del correo es exitoso<br>• El estado del envío queda registrado en el sistema | 2 | Sofia Acosta Pareja |
| HU-04 · Registrar diagnóstico del servicio (#19) | • Diseñar formulario de diagnóstico<br>• Implementar búsqueda del servicio por placa<br>• Asociar diagnóstico al servicio técnico<br>• Generar radicado único automático<br>• Guardar diagnóstico en la base de datos | • El administrador ingresa el diagnóstico seleccionando la placa de la motocicleta<br>• Al guardar el diagnóstico se genera un radicado único<br>• El radicado queda asociado al servicio técnico<br>• La información queda almacenada correctamente en la base de datos | 5 | William Andrés Henao López |
| HU-05 · Enviar radicado por correo (#20) | • Generar documento PDF del diagnóstico<br>• Configurar envío automático de correo<br>• Adjuntar radicado en PDF al correo<br>• Validar envío correcto<br>• Registrar confirmación de envío | • El correo se envía automáticamente tras registrar el diagnóstico<br>• El radicado incluye el diagnóstico en formato PDF<br>• El envío del correo es exitoso<br>• El sistema registra la confirmación del envío | 3 | Sofia Acosta Pareja |
| HU-06 · Recibir notificación de cancelación (#13) | • Detectar evento de cancelación de cita<br>• Diseñar plantilla de notificación por correo<br>• Incluir información relevante de la cita cancelada<br>• Enviar notificación automáticamente al administrador<br>• Registrar evento en el sistema | • El sistema envía una notificación automática al administrador del local<br>• El correo indica fecha, hora y categoría del servicio cancelado<br>• La notificación llega al correo registrado en el local<br>• El evento queda registrado en el sistema | 2 | Isabela Acosta Pareja |
| HU-07 · Iniciar sesión (#25) | • Diseñar formulario de inicio de sesión<br>• Implementar validación de credenciales<br>• Restringir acceso a cuentas registradas<br>• Gestionar sesión segura con JWT<br>• Redirigir al panel administrativo | • El administrador puede ingresar sus credenciales<br>• El sistema valida las credenciales ingresadas<br>• El acceso solo se permite a cuentas registradas y activas<br>• Al iniciar sesión correctamente se accede al panel administrativo<br>• Se generan tokens JWT de acceso y refresco | 2 | María Mercedes Olaya López |
| HU-21 · Calcular disponibilidad de citas (#32) | • Implementar `citas_por_dia(local)` en `scheduling/services.py`<br>• Implementar `generar_citas_para_local(local, fecha)` en `scheduling/services.py`<br>• Calcular slots de 2 horas fijos: `(cierre - apertura) / 2 × num_mecánicos`<br>• Escribir 23 casos de prueba cubriendo cálculo y generación de slots<br>• Ejecutar `ruff check` y `ruff format` sobre el backend | • El sistema calcula correctamente el número de citas diarias según horario y mecánicos<br>• Los slots son siempre de 2 horas fijas sin importar el tipo de servicio<br>• La hora sobrante que no completa un slot se ignora<br>• No se generan citas duplicadas para el mismo local y fecha<br>• Cada mecánico representa una cita disponible por slot<br>• 23 tests pasan en verde | 3 | María Mercedes Olaya López|

---

## 4  Diseño de la Arquitectura

### 4.1 Alcance del MVP

El Producto Mínimo Viable (MVP) del sistema tiene como objetivo proporcionar una solución funcional que permita a los usuarios interactuar con la plataforma de manera segura y eficiente, cubriendo las necesidades básicas del proyecto.

El alcance del MVP incluye:
- Registro, autenticación e inicio de sesión de usuarios.
- Gestión básica de la información principal del sistema.
- Interfaz web funcional y adaptable a diferentes dispositivos.
- Persistencia de datos mediante una base de datos relacional.
- Comunicación entre el frontend y el backend a través de peticiones HTTP.

Quedan fuera del alcance del MVP:
- Funcionalidades avanzadas de análisis y automatización.
- Integraciones complejas con servicios externos.
- Escalabilidad avanzada y balanceo de carga.
- Optimización de rendimiento a gran escala.

---

### 4.2 Dimensiones del sistema y requisitos no funcionales

- **Usuarios esperados**  
  El sistema está diseñado para un número bajo a moderado de usuarios concurrentes, adecuado para un entorno académico o de pruebas iniciales.

- **Tiempo de respuesta**  
  Las operaciones principales del sistema deben presentar un tiempo de respuesta inferior a 2 segundos en condiciones normales de uso.

- **Peticiones por segundo**  
  El sistema debe ser capaz de manejar múltiples solicitudes simultáneas sin afectar de forma significativa la experiencia del usuario.

- **Seguridad**  
  El sistema implementa medidas básicas de seguridad como:
  - Encriptación de contraseñas.
  - Validación de entradas del usuario.
  - Control de acceso mediante autenticación.
  - Protección contra accesos no autorizados.

- **Accesibilidad**  
  La aplicación es accesible desde navegadores web modernos y cuenta con un diseño responsivo que permite su uso en dispositivos de escritorio y móviles.

- **Usabilidad**  
  Se prioriza una interfaz clara, intuitiva y fácil de usar, minimizando la curva de aprendizaje para el usuario.

---

### 4.3 Modelado del dominio

<img width="800" height="650" alt="image" src="https://github.com/user-attachments/assets/5ce0017c-32d2-4d41-a73d-700be18863f2" />




#### 4.4 Descripción de los Componentes

| Componente           | Descripción                                                                 | Tecnologías |
|---------------------|------------------------------------------------------------------------------|-------------|
| Frontend Web        | Interfaz visual del sistema. Permite al usuario navegar, consultar el catálogo de motos y repuestos, visualizar el mapa de sedes y acceder a la información de contacto. | HTML, CSS, JavaScript, Bootstrap o Tailwind |
| Backend del Sistema | Encargado de la lógica de negocio. Gestiona productos, sedes y usuarios administrativos, procesa la información y se comunica con la base de datos. | Django (Python), API REST |
| Base de Datos       | Almacena la información del sistema como motos, repuestos, sedes, usuarios y configuraciones generales. | PostgreSQL o MySQL |
| Servicio de Mapas   | Permite la visualización interactiva de las sedes del sistema mediante mapas y marcadores. | Google Maps API o Leaflet |


#### 4.5 Diagrama de componentes

<img width="719" height="320" alt="Diagrama _de_Componentes" src="https://github.com/user-attachments/assets/50206373-e6d8-460a-9d84-765390c947c7" />

- Link: https://drive.google.com/file/d/1s1JTC6na8QIaXAheWbEbf_Brt3RWQ4em/view?usp=sharing

---

# 5. Diseño de Interfaces

## 5.1 Prototipo

El sistema web de **Rallye Motor’s** cuenta con un **prototipo visual interactivo** que representa los principales flujos definidos para el MVP, diferenciando claramente los dos tipos de usuario del sistema:

* **Cliente externo** (sin autenticación).
* **Administrador del local** (con autenticación).

El prototipo permite validar de forma anticipada la navegación, la distribución de la información y la coherencia de los procesos antes de iniciar la implementación.


[**Enlace al prototipo (Figma):**](https://www.figma.com/proto/FFCZJXlHMtApdjmN9t6X2U/Pagina-Web-motocicletas--Community-?node-id=2047-119&p=f&t=d7HUKHdBF9uI9Ros-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1)

---

## 5.2 Prueba del prototipo

### Objetivo de la prueba

Validar que el prototipo del sistema web:

* Represente de forma clara los flujos definidos para el MVP de Rallye Motor’s.
* Sea comprensible para los usuarios objetivo sin necesidad de capacitación previa.
* Mantenga coherencia con los procesos reales del negocio.
* Permita identificar ajustes funcionales antes de la fase de implementación.

La prueba se centra en:

* Claridad de navegación.
* Comprensión de los flujos principales.
* Uso correcto del concepto de **radicado**.
* Separación clara entre procesos informativos, comerciales y operativos.

---

### Casos de prueba iniciales

---

### Caso de prueba 1 · Consulta de sedes en el mapa

**Usuario:** Cliente externo

**Flujo:**

1. El cliente accede al sistema web desde su navegador.
2. Visualiza el **mapa interactivo de sedes**, representadas como áreas delimitadas.
3. Dentro de cada sede, identifica los **locales** mediante marcadores geográficos.
4. Selecciona un marcador correspondiente a un local.
5. Consulta la información del local.

**Resultado esperado:**
El cliente identifica fácilmente la sede y el local, y comprende la dirección y los servicios disponibles (comercio y taller).

---

### Caso de prueba 2 · Agendamiento de servicio técnico

**Usuario:** Cliente externo

**Flujo:**

1. El cliente accede a la sección de **Agendamientos**.
2. Ingresa sus datos personales.
3. Ingresa los datos de la motocicleta.
4. Selecciona una **categoría de servicio técnico**:

   * Mantenimiento general
   * Revisión general
   * Alistamiento
   * Revisión por garantía
5. Selecciona la sede donde desea ser atendido.
6. El sistema muestra únicamente los **horarios disponibles del taller**.
7. El cliente selecciona fecha y hora.
8. Confirma el agendamiento.

**Resultado esperado:**
El cliente comprende el proceso de agendamiento y solo puede seleccionar horarios válidos según la disponibilidad del taller.

---

### Caso de prueba 3 · Cotización de motocicleta

**Usuario:** Cliente externo

**Flujo:**

1. El cliente accede al **catálogo de motocicletas**.
2. Selecciona una motocicleta.
3. Visualiza la información detallada del modelo.
4. Selecciona la opción **“Cotizar motocicleta”**.
5. El sistema calcula y muestra la cotización estimada.
6. Se genera un **radicado de cotización**.
7. El cliente es redirigido a **WhatsApp del local** para continuar el proceso comercial.

**Resultado esperado:**
El cliente entiende el valor estimado, el desglose de costos y el uso del radicado como referencia del proceso comercial.

---

### Caso de prueba 4 · Registro de diagnóstico del servicio técnico

**Usuario:** Administrador del local

**Flujo:**

1. El administrador inicia sesión en el sistema.
2. Accede al **panel administrativo**.
3. Ingresa al módulo **Diagnóstico**.
4. Selecciona la **placa de la motocicleta**.
5. El sistema recupera automáticamente los datos del cliente y del servicio técnico.
6. El administrador ingresa el **diagnóstico del servicio técnico realizado**.
7. Guarda la información.

**Resultado esperado:**

* El diagnóstico queda registrado correctamente.
* El sistema genera un **radicado único**.
* El radicado queda asociado al servicio técnico.
* La información queda almacenada en la base de datos.

---

### Caso de prueba 5 · Visualización del panel administrativo

**Usuario:** Administrador del local

**Flujo:**

1. El administrador inicia sesión.
2. Accede al **panel administrativo**.
3. Visualiza las diferentes opciones disponibles:

   * Gestión de disponibilidad del taller por jornadas.
   * Visualización de la agenda diaria.
   * Registro de diagnósticos.
   * Consulta de gráficos e indicadores.
   * Gestión del catálogo de motocicletas.

**Resultado esperado:**
El administrador accede de forma clara a la información operativa y comercial necesaria para apoyar la toma de decisiones del local.

---

### Resultados de la prueba

* Los flujos del prototipo son comprensibles sin necesidad de capacitación previa.
* La navegación es intuitiva tanto para clientes externos como para administradores.
* El uso del **radicado** es entendido como mecanismo de trazabilidad.
* La separación entre procesos informativos, comerciales y operativos es clara.
* Se identifican ajustes menores en textos y etiquetas, a refinar en etapas posteriores.

---

### Validación del usuario

El prototipo fue revisado por el **Product Owner**, quien confirmó que:

* El sistema representa adecuadamente la operación real de Rallye Motor’s.
* La solución va más allá de un sitio informativo.
* Los flujos son coherentes con la atención actual del negocio.
* El prototipo constituye una base sólida para la implementación del MVP.

---
