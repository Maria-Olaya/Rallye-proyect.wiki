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
| Isabela Acosta Pareja | iacostap@eafit.edu.co |     |
| Sofia Acosta Pareja  |sofia23pareja@gmail.com|     |
| William Andrés Henao López |wahenaol@eafit.edu.co|     |
|María Mercedes Olaya López|mmolayal@eafit.edu.co|     |
|David Alejandro Ramírez |daramirez9@eafit.edu.co|     |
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

El sistema web de **Rallye Motor’s** define claramente **dos tipos de usuario**, cada uno con un nivel de acceso y responsabilidades diferentes, permitiendo una interacción ordenada y coherente con los procesos reales del negocio.

---

## 1.4.1 Tipos de usuario

### Usuario cliente (sin autenticación)

El **cliente** accede al sistema web sin necesidad de crear una cuenta o iniciar sesión.

---

### Administrador de local (con autenticación)

El **administrador de local** accede al sistema mediante **inicio de sesión**, y es responsable de la gestión operativa y administrativa del taller.

---

## 1.4.2 Flujo general del cliente (usuario externo)

### Paso 1 · Acceso al sistema

El cliente accede a la aplicación web desde un navegador (dispositivo móvil o computador).
Desde la página principal puede navegar libremente entre las secciones disponibles sin autenticarse.

---

## MÓDULO 1 · Mapa de sedes y contexto operativo

El cliente visualiza un **mapa interactivo** con las sedes donde opera Rallye Motor’s.

Desde este módulo, el cliente puede:

* Identificar las sedes mediante delimitaciones visuales en color rojo.
* Seleccionar un local específico para consultar:

  * Dirección.
  * Información de contacto.
  * Servicios disponibles (comercio y/o taller).

Este módulo cumple una función **informativa y de orientación**.

---

## MÓDULO 2 · Repuestos

El cliente accede directamente a la sección **Repuestos** desde el menú principal.

En esta sección:

* El sistema guía al usuario mediante preguntas relacionadas con:

  * Referencia (línea).
  * Modelo/año.
* Se muestran únicamente repuestos originales Yamaha.
* Se indica el precio y la disponibilidad por sede (informativo).

Si el cliente desea continuar la atención, es redirigido al **WhatsApp del local**, y la consulta queda registrada como interés comercial.

---

## MÓDULO 3 · Catálogo de motocicletas y cotización

### Visualización del catálogo

El cliente accede a la sección **Motos**, donde:

* Visualiza el catálogo de motocicletas disponibles.
* Consulta información general, imágenes y especificaciones.

---

### Detalle de motocicleta

Desde el catálogo, el cliente selecciona una motocicleta y accede a la opción **Ver detalles**, donde puede consultar información ampliada del modelo.

---

### Cotización de motocicleta

Desde la vista de detalles, el cliente selecciona la opción **Cotizar motocicleta**.

El sistema:

* Calcula automáticamente el valor total estimado.
* Muestra el desglose de costos.
* Genera un **radicado de cotización**.

Finalmente, el cliente es redirigido al **WhatsApp del local** para continuar el proceso comercial, utilizando el radicado como referencia.

---

## MÓDULO 4 · Servicio técnico

### Agendamiento del servicio técnico

El cliente accede a la sección **Agendamientos** y selecciona la opción **Agendar servicio técnico**.

Para completar el agendamiento:

* Ingresa datos personales.
* Registra información de la motocicleta.
* Selecciona la sede de atención.
* Elige una **categoría de servicio técnico**, la cual define la duración del servicio (ej. mantenimiento general, revisión general, alistamiento, revisión por garantía).
* Selecciona fecha y hora disponibles.

El sistema:

* Muestra únicamente horarios disponibles según la disponibilidad del taller.
* Registra la cita.
* Envía un **correo electrónico de confirmación**.

El cliente puede cancelar la cita hasta un día antes de la fecha programada.

---

### Atención presencial y cierre del servicio

* El servicio técnico se realiza de forma presencial.
* Posteriormente, el administrador registra el diagnóstico del servicio.
* El sistema genera un **radicado** y lo envía al cliente por correo electrónico.

---

## 1.4.3 Flujo del administrador de local

### Acceso al sistema

El administrador de local accede al sistema mediante **inicio de sesión**, ingresando sus credenciales.

---

## MÓDULO 5 · Panel administrativo

Una vez autenticado, el administrador accede al **panel administrativo**, desde el cual puede:

* Gestionar la **disponibilidad del taller por jornadas**.
* Visualizar la **agenda diaria de servicios técnicos**.
* Registrar diagnósticos de servicios realizados.
* Visualizar **gráficos y resúmenes operativos** (consultas, cotizaciones).
* **Agregar, editar o desactivar motocicletas** del catálogo.

Este módulo tiene un enfoque **administrativo, informativo y de control**, y no reemplaza la atención presencial del taller.

---

#### Diagrama de flujo

<img src="https://github.com/user-attachments/assets/6368c23e-3136-4c7f-baab-47baee3f50a1" width="900" alt="Untitled diagram">


<img src="https://github.com/user-attachments/assets/d56ae7e0-5674-4d7e-a8c7-18826af22b91" width="600" alt="Moto WhatsApp Cotización">


#### Diagrama de contexto general
<img src="https://github.com/user-attachments/assets/93978919-ed72-40a1-9e17-549887ece6b9" width="900" alt="Diagrama de contexto general">



#### 1.5 Glosario de términos

| Término                      | Definición |
|-----------------------------|------------|
| **Administrador** | Usuario interno del sistema con permisos para registrar diagnósticos, gestionar catálogos, visualizar indicadores y administrar la información operativa del negocio. |
| **Agendamiento** | Proceso mediante el cual un cliente selecciona una fecha, hora, sede y mecánico para una revisión o servicio técnico. |
| **Aplicación web** | Plataforma digital accesible desde un navegador que centraliza la información, registros y flujos del sistema sin requerir instalación. |
| **Base de datos** | Repositorio estructurado donde se almacena la información del sistema, incluyendo clientes, motocicletas, sedes, mecánicos, revisiones y cotizaciones. |
| **Catálogo de motocicletas** | Módulo del sistema que muestra los modelos disponibles, sus características, precios base y opciones de cotización. |
| **Cliente** | Usuario externo que interactúa con el sistema para consultar información, agendar servicios, cotizar productos o contactar a la empresa. |
| **Cotización** | Cálculo estimado del valor de una motocicleta o producto, generado automáticamente por el sistema a partir de datos registrados. |
| **Diagnóstico** | Resultado técnico de la revisión presencial de una motocicleta, registrado por el administrador en el sistema. |
| **Disponibilidad** | Estado que indica si un recurso (mecánico, horario, producto o sede) puede ser utilizado o consultado en un momento determinado. |
| **Horario disponible** | Franja de tiempo habilitada para agendar una revisión o servicio técnico según la sede y el mecánico seleccionado. |
| **Mapa interactivo** | Representación visual de las sedes del negocio que permite al cliente consultar ubicación e información asociada. |
| **Mecánico** | Recurso humano especializado asignado a la revisión o servicio técnico de una motocicleta. |
| **Módulo** | Componente funcional independiente del sistema que agrupa una serie de funcionalidades relacionadas. |
| **Panel administrativo** | Interfaz exclusiva para administradores que presenta indicadores, registros y estadísticas del sistema. |
| **Proceso presencial** | Actividad que se ejecuta físicamente en una sede y cuya operación no es automatizada por el sistema. |
| **Radicado** | Código único generado por el sistema para identificar y dar seguimiento a revisiones, diagnósticos o cotizaciones. |
| **Revisión técnica** | Evaluación presencial inicial de una motocicleta para identificar su estado y posibles necesidades de servicio. |
| **Servicio técnico** | Proceso posterior a la revisión que implica la ejecución de trabajos mecánicos sobre la motocicleta. |
| **Sede** | Punto físico del negocio donde se prestan servicios, se atienden clientes y se ejecutan procesos presenciales. |
| **Sistema** | Conjunto de módulos, procesos y datos que soportan digitalmente la operación de Rallye Motor's. |
| **Usuario externo** | Persona que interactúa con el sistema sin pertenecer a la organización y sin requerir autenticación. |
| **WhatsApp** | Canal externo de comunicación utilizado para continuar procesos comerciales iniciados en el sistema mediante un radicado. |


---

### Sección 2. Determinación de necesidades

#### 2.1 Requisitos Funcionales

| ID | Requisito | Descripción |
|----|----------|-------------|
| RF-01 | Visualizar sedes en el mapa | **Como** usuario, **quiero** visualizar las sedes (ciudades) donde se encuentra Rallye Motor’s, **para** conocer las zonas donde opera la empresa. |
| RF-02 | Consultar información de un local | **Como** usuario, **quiero** consultar la información de un local desde el mapa, **para** conocer su dirección y los servicios que ofrece. |
| RF-03 | Agendar servicio técnico | **Como** usuario, **quiero** agendar un servicio técnico seleccionando una categoría, **para** que mi motocicleta sea atendida según su necesidad. |
| RF-04 | Cancelar cita de servicio técnico | **Como** usuario, **quiero** cancelar una cita de servicio técnico, **para** desistir del proceso antes de la atención presencial. |
| RF-05 | Recibir confirmación del servicio técnico | **Como** usuario, **quiero** recibir un correo de confirmación del servicio técnico, **para** tener constancia de mi cita agendada. |
| RF-06 | Gestionar disponibilidad de atención | **Como** administrador del local, **quiero** gestionar la disponibilidad del taller por jornadas, **para** garantizar una agenda organizada y realista. |
| RF-07 | Visualizar agenda de atención | **Como** administrador del local, **quiero** visualizar la agenda de servicios técnicos, **para** organizar la operación del taller. |
| RF-08 | Registrar diagnóstico del servicio | **Como** administrador del local, **quiero** registrar el diagnóstico del servicio técnico realizado, **para** dejar evidencia del trabajo efectuado y generar un radicado. |
| RF-09 | Enviar radicado por correo | **Como** administrador del local, **quiero** enviar el radicado al correo electrónico, **para** que el usuario tenga soporte del servicio realizado. |
| RF-10 | Recibir notificación de cancelación | **Como** administrador del local, **quiero** recibir una notificación por correo cuando se cancele una cita, **para** reorganizar la agenda de atención. |
| RF-11 | Consultar repuestos | **Como** usuario, **quiero** consultar repuestos mediante preguntas guiadas, **para** encontrar el repuesto adecuado para mi motocicleta. |
| RF-12 | Registrar interés en repuestos | **Como** sistema, **quiero** registrar las consultas de repuestos realizadas, **para** generar información comercial y estadística. |
| RF-13 | Visualizar resumen comercial | **Como** administrador del local, **quiero** visualizar un resumen de consultas y cotizaciones, **para** apoyar la toma de decisiones comerciales. |
| RF-14 | Cotizar motocicleta | **Como** usuario, **quiero** cotizar una motocicleta, **para** conocer su valor total estimado. |
| RF-15 | Visualizar catálogo de motocicletas | **Como** usuario, **quiero** visualizar el catálogo de motocicletas, **para** conocer las motocicletas que maneja Rallye Motor’s. |
| RF-16 | Filtrar catálogo de motocicletas | **Como** usuario, **quiero** filtrar el catálogo de motocicletas, **para** encontrar modelos según mis intereses. |
| RF-17 | Agregar motocicleta al catálogo | **Como** administrador del local, **quiero** agregar una motocicleta al catálogo, **para** ampliar las ofertas. |
| RF-18 | Editar motocicleta del catálogo | **Como** administrador del local, **quiero** editar una motocicleta del catálogo, **para** actualizar su información. |
| RF-19 | Desactivar motocicleta del catálogo | **Como** administrador del local, **quiero** desactivar una motocicleta del catálogo, **para** controlar su visibilidad. |
| RF-20 | Iniciar sesión | **Como** administrador del local, **quiero** iniciar sesión en el sistema, **para** acceder al panel administrativo. |

#### 2.2 Requisitos No Funcionales

| ID | Requisito | Descripción |
|----|----------|-------------|
| RNF-01 | Usabilidad | **El sistema debe** ofrecer una interfaz clara, intuitiva y coherente para los diferentes tipos de usuario, permitiendo completar los procesos principales sin necesidad de capacitación previa. |
| RNF-02 | Rendimiento | **El sistema debe** responder a las acciones del usuario en tiempos adecuados, garantizando una experiencia fluida durante la navegación y el uso de las funcionalidades principales. |
| RNF-03 | Disponibilidad | **El sistema debe** estar disponible de forma continua para la interacción de los usuarios, permitiendo el acceso a la información y funcionalidades en cualquier momento. |
| RNF-04 | Seguridad | **El sistema debe** garantizar el acceso seguro a las funcionalidades según el rol del usuario y proteger la información registrada. |
| RNF-05 | Escalabilidad | **El sistema debe** permitir el crecimiento progresivo de la información gestionada sin requerir cambios estructurales significativos en su diseño. |
| RNF-06 | Mantenibilidad | **El sistema debe** ser fácil de mantener y evolucionar, permitiendo la corrección de errores y la incorporación de mejoras sin afectar la operación general. |
| RNF-07 | Compatibilidad | **El sistema debe** ser accesible desde los principales navegadores web modernos y dispositivos comunes, sin requerir la instalación de software adicional. |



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

| Historia | Tareas | Criterios de aceptación | Estimación | Responsable |
|--------|--------|------------------------|------------|-------------|
|        |        |                        |            |             |

| Historia | Tareas | Criterios de aceptación | Estimación | Responsable |
|--------|--------|------------------------|------------|-------------|
| Agendar servicio técnico | Diseñar formulario de agendamiento<br>Implementar captura de datos personales<br>Implementar captura de datos de la motocicleta<br>Configurar selección de categoría de servicio<br>Configurar selección de sede, fecha y hora<br>Validar disponibilidad de horarios | ☐ El usuario antes de agendar ingresa datos personales (Tipo de documento, número de identificación, número de teléfono, correo electrónico)<br><br>☐ El usuario ingresa datos de la motocicleta (referencia, modelo/año) y la sede donde se encuentra<br><br>☐ El sistema permite al usuario seleccionar una categoría de servicio técnico y programar el servicio eligiendo sede, fecha y hora, con una duración previamente definida.<br><br>☐ El sistema muestra únicamente horarios disponibles | 5 | hola |
| Cancelar cita de servicio técnico | Implementar búsqueda de cita por placa<br>Mostrar información de la cita encontrada<br>Habilitar opción de cancelación<br>Validar restricción de tiempo para cancelar<br>Actualizar estado de la cita<br>Registrar cancelación en el sistema | ☐ La cancelación solo es posible hasta un día antes de la cita<br><br>☐ El usuario cancela la cita usando la placa de la motocicleta<br><br>☐ Se mostrará los resultados de la cita (categoría de la cita, fecha, hora, sede)<br><br>☐ El estado de la cita se actualiza correctamente<br><br>☐ La cancelación queda registrada en el sistema | 2 | hola |
| Recibir confirmación del servicio técnico | Configurar servicio de envío de correos<br>Diseñar plantilla de correo de confirmación<br>Incluir datos del servicio técnico<br>Disparar envío automático tras el agendamiento | ☐ El correo se envía automáticamente<br><br>☐ Incluye fecha, hora, sede, categoría y duración estimada<br><br>☐ El envío es exitoso | 2 | hola |
| Gestionar disponibilidad de atención | Diseñar interfaz de gestión de jornadas<br>Configurar jornadas predefinidas<br>Implementar asignación de mecánicos por jornada<br>Persistir horarios en base de datos<br>Bloquear horarios no disponibles para el usuario | ☐ El sistema maneja jornadas de atención predefinidas (mañana / tarde-noche)<br><br>☐ El administrador asigna mecánicos a cada jornada<br><br>☐ Se muestra los mecánicos y sus jornadas en una tabla<br><br>☐ Los horarios no disponibles no pueden ser seleccionados por el usuario | 3 | hola |
| Registrar diagnóstico del servicio | Diseñar formulario de diagnóstico<br>Implementar búsqueda por placa de motocicleta<br>Asociar diagnóstico al servicio técnico<br>Generar radicado único<br>Guardar diagnóstico en base de datos | ☐ El administrador ingresa la información del diagnóstico, recuperando los datos del cliente seleccionando la placa de la moto.<br><br>☐ Al guardar el diagnóstico se genera un radicado único<br><br>☐ El radicado queda asociado al servicio técnico<br><br>☐ La información queda almacenada en la base de datos | 5 | hola |
| Enviar radicado por correo | Generar documento PDF del diagnóstico<br>Configurar envío automático de correo<br>Adjuntar radicado en el correo<br>Validar envío exitoso | ☐ El correo se envía automáticamente<br><br>☐ Dentro del radicado se encuentra el diagnóstico en formato PDF<br><br>☐ El envío es exitoso | 3 | hola |
| Recibir notificación de cancelación | Configurar evento de cancelación de cita<br>Diseñar plantilla de correo de notificación<br>Incluir información de la cita cancelada<br>Enviar notificación automáticamente al administrador | ☐ El sistema envía una notificación automática<br><br>☐ El correo indica fecha, hora y categoría del servicio cancelado | 2 | hola |
| Iniciar sesión | Diseñar formulario de inicio de sesión<br>Implementar validación de credenciales<br>Configurar control de acceso por rol<br>Redirigir al panel administrativo | ☐ El administrador puede ingresar sus credenciales<br><br>☐ El sistema valida las credenciales ingresadas<br><br>☐ El acceso solo se permite a cuentas registradas<br><br>☐ Al iniciar sesión correctamente se accede al panel administrativo | 2 | hola |
| Seguridad | Implementar autenticación de usuarios<br>Configurar control de acceso por roles<br>Proteger almacenamiento de datos sensibles<br>Validar información ingresada en formularios | • El acceso a funcionalidades administrativas está restringido a cuentas autenticadas.<br><br>• Cada usuario solo puede acceder a las funcionalidades correspondientes a su rol.<br><br>• Los datos personales, información de motocicletas, servicios técnicos y diagnósticos se almacenan de forma segura.<br><br>• El sistema valida la información ingresada en los formularios antes de su almacenamiento. | 5 | hola |
| Disponibilidad | Configurar disponibilidad continua del sistema web<br>Definir manejo de mantenimientos programados<br>Separar disponibilidad del sistema y atención presencial | • El sistema web permite el acceso a sus funcionalidades las 24 horas del día, 7 días a la semana.<br><br>• Los mantenimientos programados del sistema son informados previamente.<br><br>• La atención presencial del taller y la atención vía WhatsApp se realizan dentro de los horarios operativos definidos por cada sede. | 2 | hola |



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

## 5 Diseño de Interfaces

#### 5.1 Prototipo
- Mockup interactivo
- Enlace al prototipo


#### 5.2 Prueba del prototipo

##### Objetivo de la prueba
Validar que el prototipo del sistema web represente de forma clara los flujos definidos para el MVP de Rallye Motor's y que estos sean comprensibles para los usuarios objetivo, antes de iniciar la implementación.

La prueba se centra en:
- Claridad de navegación.
- Comprensión de los flujos principales.
- Coherencia con los procesos reales del negocio.
- Identificación temprana de ajustes funcionales.

---

##### Casos de prueba iniciales

**Caso de prueba 1 · Consulta de sedes en el mapa**  
**Usuario:** Cliente externo  

**Flujo:**
- Acceso al sistema web.
- Visualización del mapa de sedes.
- Selección de una sede.
- Consulta de información básica de la sede.

**Resultado esperado:**  
El usuario identifica fácilmente la sede y comprende los servicios disponibles.

---

**Caso de prueba 2 · Agendamiento de revisión técnica**  
**Usuario:** Cliente externo  

**Flujo:**
- Selección de la opción de agendamiento.
- Ingreso de datos personales y de la motocicleta.
- Selección de sede, fecha, hora y mecánico.
- Confirmación de la cita.

**Resultado esperado:**  
El usuario comprende el proceso y percibe control sobre la selección de horarios y la atención.

---

**Caso de prueba 3 · Cotización de motocicleta**  
**Usuario:** Cliente externo  

**Flujo:**
- Acceso al catálogo de motocicletas.
- Selección de una motocicleta.
- Ingreso de la información requerida.
- Visualización de la cotización estimada y del radicado.

**Resultado esperado:**  
El usuario entiende el valor estimado, el desglose de costos y el uso del radicado para continuar el proceso comercial.

---

**Caso de prueba 4 · Registro de diagnóstico**  
**Usuario:** Administrador  

**Flujo:**
- Acceso al panel administrativo.
- Registro del diagnóstico de la revisión.
- Generación del radicado.
- Envío de la información al cliente.

**Resultado esperado:**  
El administrador identifica claramente la información a registrar y el propósito del diagnóstico dentro del proceso.

---

**Caso de prueba 5 · Visualización del panel administrativo**  
**Usuario:** Administrador  

**Flujo:**
- Ingreso al panel administrativo.
- Consulta de intereses comerciales, cotizaciones y actividad por sede.
- Visualización de indicadores básicos.

**Resultado esperado:**  
La información se presenta de forma clara y útil para apoyar la toma de decisiones.

---

##### Resultados
- Los flujos del prototipo son comprensibles sin necesidad de capacitación previa.
- La navegación es intuitiva para clientes externos y administradores.
- El uso de radicados es entendido como mecanismo de trazabilidad.
- Se identifican ajustes menores en textos y mensajes, a refinar en etapas posteriores.

---

##### Validación del usuario
El prototipo fue revisado por el Product Owner, quien confirmó que:
- El sistema representa adecuadamente la operación real de Rallye Motor's.
- La solución aporta valor más allá de un catálogo informativo.
- Los flujos propuestos son coherentes con la atención actual del negocio.
- El prototipo es una base válida para avanzar a la implementación del MVP.
