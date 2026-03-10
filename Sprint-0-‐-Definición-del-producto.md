# Definición del producto
## Tabla de contenidos
* [1. Generalidades del proyecto](#generalidades-del-proyecto)
   * [1.1. Descripción](#descripción)
   * [1.2. Personas y roles](#personas-y-roles)
   * [1.3. Público objetivo y contexto](#público-objetivo-y-contexto)
   * [1.4. Descripción del proceso de interacción](#descripción-del-proceso-de-interacción)
   * [1.5. Glosario de términos](#Glosario-de-términos)
* [2. Determinación de las necesidades](#determinación-de-las-necesidades)
   * [2.1. Requisitos funcionales](#requisitos-funcionales)
   * [2.2. Análisis de la competencia](#análisis-de-la-competencia)
   * [2.3. Story Mapping](#story-mapping)
   * [2.4. Backlog](#backlog)
   * [2.5. Sprint 1 planning](#sprint-1-planning)
* [3. Diseño de la arquitectura](#diseño-de-la-arquitectura)
   * [3.1. Dimensiones del sistema y requisitos no funcionales](#dimensiones-del-sistema-y-requisitos-no-funcionales)
   * [3.2. Modelado del dominio](#modelado-del-dominio)
   * [3.3. Descripción de los componentes](#descripción-de-los-componentes)
   * [3.4. Diagrama de componentes](#diagrama-de-componentes)
* [4. Diseño de interfaces](#diseño-de-interfaces)
   * [4.1. Prototipo](#prototipo)
   * [4.2. Prueba de prototipo](#prueba-de-prototipo)

# **Generalidades del proyecto**
## **Descripción**
**Ferv** es un sistema de **descubrimiento interactivo** para terceros espacios, lugares de ocio y entretenimiento; Que se empodera al usuario a conducir una experiencia de descubrimiento personal, y a construir de forma orgánica un panorama propio de los lugares en los que habita la ciudad, expresa sus pasiones y conecta con otros.

### El problema de los terceros espacios
La revolución de la información trajo consigo un escenario social immaterial, algo sin precedentes que nos permite compartir en gran escala, desarrollar perspectivas del mundo amplísimas y conocer de personas, lugares y temas que nunca encontraríamos cara a cara. Las redes sociales por su naturaleza se han convertido en moles de información y por lo tanto en perfiladores implacables; un escenario donde la viralidad se ha vuelto comercializada y donde la atención y la identidad son el precio que pagas por mantenerte conectado al mundo.

En este contexto no es difícil ver por qué a veces es tan retador encontrar lugares en los cuales conectar con ambientes íntimos y personas afines, los bares y restaurantes se viralizan al punto de la saturación antes de desvanecerse, y un esfuerzo por buscar un lugar para hacer una actividad específica o con un ambiente especial usualmente resulta en los mismos 5 resultados patrocinados seguidos de recomendaciones hechas por influencers que parecen todas iguales. Este entorno ha dificultado que podamos practicar el ocio en espacios afines a nuestros gustos y personalidades, recurriendo siempre a los sitios conocidos, que tal vez fuimos afortunados de conocer por azar o al lugar de moda.

### La propuesta Ferv
Ferv te permite interactuar directamente con un modelo de recomendación de inteligencia artificial, construido para ser un "Amigo callejero" que conoce tus gustos, tu personalidad y se conoce la ciudad al derecho y al revés. Ferv te permite explorar intencionalmente la ciudad, creando un mapa en el que colecciones esos locales, restaurantes y espacios que disfrutas y permitiéndote solicitar recomendaciones directamente según actividades, presupuesto, ambientes, tipo de lugar, hora de la actividad, etc; Así como ampliar tu mapa a partir de tu colección existente así siempre sabrás a dónde ir y a quién llevar, y podrás encontrar espacios que tal vez tus algoritmos en redes sociales nunca te hubieran mostrado, de una forma intencional y única.
## **Personas y roles**
### Equipo de desarrollo:

| Integrante (Nombres completos) | Correo institucional | Foto | Rol |
|---|---|---|---|
| Salomé Serna Restrepo | ssernar2@eafit.edu.co | <img src="https://github.com/user-attachments/assets/9266da25-b9c3-43c9-a34e-02d090983bd3" width="60"> | Desarrollador, CEO |
| Jacobo Giraldo Zuluaga | jgiraldoz@eafit.edu.co | FALTA | Desarrollador, CEO |
| Juan José Baron Osorio | jjbarono@eafit.edu.co | FALTA | SCRUM Máster, Desarrollador, CEO |

### Product Owner 
Juan David Martinez Vargas - jdmartinev@eafit.edu.co

## **Público objetivo y contexto**

**Público objetivo:**

La aplicación está dirigida principalmente a jóvenes y adultos jóvenes entre 18 y 35 años, con alta actividad social, familiarizados con el uso de aplicaciones móviles y abiertos al uso de inteligencia artificial para la toma de decisiones en actividades de ocio.

**Contexto de uso:**

La aplicación se utiliza en contextos de planificación y ejecución de actividades sociales, permitiendo al usuario descubrir lugares, recibir recomendaciones personalizadas mediante IA, interactuar socialmente con amigos y explorar opciones mediante mapas interactivos y búsquedas semánticas basadas en modelos RAG.


**Diagrama de contexto:**


<img width="800" height="800" alt="Context_Diagram" src="https://github.com/user-attachments/assets/aa37ff5f-6a47-4ae5-abdc-b77df89c14ee" />



## **Descripción del proceso de interacción**
```mermaid
flowchart TD
    A[Usuario] --> B{¿Tiene cuenta?}

    B -- No --> C[Registro de usuario]
    C --> D[Creación de perfil]
    D --> E[Inicio de sesión]

    B -- Sí --> E[Inicio de sesión]

    E --> F[Acceso a Ferv]

    F --> G[Visualizar mapa interactivo]
    F --> H[Chat con IA]
    F --> I[Búsqueda directa categorica]
    F --> J[Explorar mapa de amigos]

    %% Búsqueda y exploración
    I --> K[Resultados por similitud categorica ]
    K --> L[Añadir lugar al mapa]
    L --> M[Actualizar mapa de gustos]

    %% Chat IA
    H --> N[Consulta contextual del usuario]
    N --> O[IA analiza perfil + mapa + ubicación]
    O --> P[Recomendaciones personalizadas]
    P --> Q[Opciones alternativas]
    P --> L

    %% Mapa
    G --> R[Aplicar filtros]
    G --> S[Zoom / desplazamiento]
    G --> T[Visualización por clusters]
    R --> M
    T --> M

    %% Social
    J --> U[Ver mapa de gustos de amigos]
    J --> V[Enviar solicitud de amistad]
    V --> W[Aceptar / rechazar solicitud]

    %% Acciones adicionales
    M --> X[Marcar como favorito]
    M --> Y[Agregar a lista de descubrimiento]
    M --> Z[Eliminar nodo del mapa]

    %% Persistencia
    M --> AA[Guardar cambios en perfil]
    AA --> F
```

## **Glosario de términos**

Este glosario define los conceptos clave utilizados en el proyecto **Ferv**, alineados con su problemática, propuesta de valor y decisiones tecnológicas. Su objetivo es establecer un lenguaje común para el equipo de desarrollo, diseño y evaluación académica.

**A**

_Agente de IA_

Entidad de software que interactúa de manera autónoma con el usuario, interpreta intenciones, consulta información relevante y genera respuestas contextualizadas. En Ferv, el agente actúa como un **"amigo callejero"**, guiando el descubrimiento urbano de forma conversacional.

_Algoritmos de Viralidad_

Mecanismos utilizados por plataformas digitales para priorizar contenido con alto potencial de interacción masiva. En el contexto del problema, estos algoritmos contribuyen a la homogeneización y saturación de lugares de ocio.

**B**

_Base de Datos Vectorial_

Sistema de almacenamiento que representa información como vectores numéricos, permitiendo búsquedas semánticas por similitud. En Ferv, se utiliza para almacenar descripciones de lugares, experiencias y preferencias del usuario.

_Búsqueda Semántica_

Tipo de búsqueda que prioriza el significado y la intención del usuario por encima de coincidencias literales de texto. Es fundamental para generar recomendaciones relevantes y personalizadas.

**C**

_Colección de Lugares_

Conjunto personal de espacios (bares, cafés, bibliotecas, parques, etc.) que el usuario guarda como parte de su mapa urbano. Esta colección evoluciona con la interacción y define futuras recomendaciones.

_Contexto Urbano_

Conjunto de variables relacionadas con la ciudad (ubicación, cultura, horarios, dinámicas sociales) que influyen en la experiencia de ocio y descubrimiento.


**D**

_Descubrimiento Intencional_

Proceso consciente mediante el cual el usuario explora nuevos lugares según intereses reales, estados de ánimo y actividades específicas, en contraposición al consumo pasivo de recomendaciones virales.

_Django_

Framework web de alto nivel basado en Python, utilizado en Ferv para estructurar el backend, la lógica del sistema y la integración con el agente de IA.


**E**

_Experiencia de Usuario (UX)_

Conjunto de percepciones, emociones y respuestas que una persona experimenta al interactuar con Ferv. El proyecto prioriza una UX exploratoria, cercana y no comercial.

_Espacios de Ocio_

Lugares destinados al entretenimiento, la cultura, el descanso o la socialización, considerados el núcleo del sistema de recomendaciones de Ferv.


**I**

_Interacción Conversacional_

Forma de comunicación entre el usuario y el sistema basada en lenguaje natural. Permite que las recomendaciones surjan del diálogo y no de filtros rígidos.

_Inteligencia Artificial Generativa_

Rama de la IA enfocada en la generación de texto u otros contenidos. En Ferv se utiliza para interpretar solicitudes y construir respuestas contextualizadas.


**M**

_Mapa Urbano Personal_

Representación conceptual del conjunto de lugares significativos para un usuario. Se construye progresivamente a partir de experiencias, recomendaciones y elecciones conscientes.

_Modelo Gemma (Google DeepSpace)_

Modelo de lenguaje desarrollado por Google, seleccionado en Ferv por su capacidad de razonamiento, generación de lenguaje natural y adaptación a contextos específicos.


**P**

_Perfil de Usuario_

Representación dinámica de gustos, preferencias, hábitos y experiencias del usuario. Este perfil no se basa en vigilancia pasiva, sino en interacción explícita.

_Problema de los Terceros Espacios_

Dificultad contemporánea para encontrar lugares de encuentro auténticos debido a la saturación informativa, la comercialización de la atención y la viralización excesiva.


**R**

_RAG (Retrieval-Augmented Generation)_

Arquitectura que combina recuperación de información relevante con generación de lenguaje natural. Permite que el modelo de IA responda basándose en datos concretos y actualizables.

_Recomendación Personalizada_

Sugerencia de lugares o actividades adaptada al contexto, intereses y mapa urbano del usuario, evitando resultados genéricos o patrocinados.


**T**

_Terceros Espacios_

Concepto sociológico que describe lugares distintos al hogar y al trabajo donde ocurre la vida social (cafés, bares, bibliotecas, parques, etc.). Son el eje central de Ferv.

_Transparencia Algorítmica_

Principio de diseño que busca que el usuario comprenda, al menos conceptualmente, por qué una recomendación fue realizada.

**U**

_Usuario Explorador_

Rol del usuario dentro de Ferv, entendido no como consumidor pasivo, sino como agente activo que construye su experiencia urbana.

**V**

_Vectorización_

Proceso mediante el cual textos o descripciones se transforman en vectores numéricos para su análisis y comparación semántica.

_Viralización Comercial_

Fenómeno en el cual lugares o experiencias se difunden masivamente con fines económicos, perdiendo autenticidad y diversidad.

**W**

_Wiki del Proyecto_

Espacio de documentación colaborativa donde se centralizan definiciones, decisiones de diseño, arquitectura y evolución conceptual de Ferv.


> **Nota:** Este glosario es un documento vivo y se actualizará conforme avance el desarrollo del proyecto y el Sprint 0.

# **Determinación de las necesidades**

**Proceso de Elicitación de Requisitos Funcionales**

La elicitación de requisitos funcionales se realizó mediante el uso de técnicas ágiles de levantamiento de información, principalmente a través del análisis de historias de usuario y sesiones de trabajo colaborativas.

**Técnicas utilizadas:**

* Análisis de Historias de Usuario
* Entrevista grupal mediante videollamada
* Brainstorming colaborativo

**Participantes:**

* Equipo de desarrollo
* Scrum Master / Líder del proyecto



**Fecha de realización:**

Sábado 7 de febrero de 2026

**Medio utilizado:**

Videollamada virtual por teams


**Evidencia:**

<img width="1000" height="558" alt="Screenshot 2026-02-07 170339" src="https://github.com/user-attachments/assets/aff9f2a2-6cef-43ef-a213-4694d9b6a1f3" />



## **Requisitos funcionales**

* **RF-01 Búsqueda por Similitud Semántica**

El sistema debe permitir realizar búsquedas mediante similitud semántica utilizando un modelo RAG.

Entrada:

Texto de búsqueda del usuario

Resultado esperado:

Lista de resultados relevantes según similitud semántica

* **RF-02 Visualización de Mapa Interactivo**

El sistema debe mostrar un mapa interactivo que permita navegación, desplazamiento y zoom.

Entrada:

Interacciones del usuario sobre el mapa

Resultado esperado:

Visualización dinámica del mapa

* **RF-03 Construcción de Perfil de Usuario**

El sistema debe construir y actualizar el perfil del usuario basado en su actividad dentro del sistema.

Entradas:

Historial de búsquedas. interacciones del usuario

Resultado esperado:

Perfil actualizado automáticamente

* **RF-04 Recomendaciones Mediante Chat IA**

El sistema debe ofrecer recomendaciones mediante un chat basado en inteligencia artificial.

Entrada:

Consultas del usuario en el chat

Resultado esperado:

Respuestas y recomendaciones personalizadas

* **RF-05 Registro de Usuarios**

El sistema debe permitir el registro de nuevos usuarios mediante un formulario.

Entradas:

Nombre, correo electrónico, contraseña

Resultado esperado:

Creación exitosa de la cuenta

* **RF-06 Autenticación de Usuarios**

El sistema debe autenticar usuarios mediante credenciales seguras.

Entradas:

Correo electrónico, contraseña

Resultado esperado:

Acceso autorizado al sistema

* **RF-07 Gestión de Sesiones**

El sistema debe mantener sesiones activas persistentes para usuarios autenticados.

Resultado esperado:

Usuario mantiene sesión activa sin reiniciar sesión constantemente

* **RF-08 Exportación del Mapa**

El sistema debe permitir exportar el mapa en formato descargable.

Entrada:

Solicitud de exportación

Resultado esperado:

Archivo descargable generado

* **RF-09 Eliminación de Nodos del Grafo**

El sistema debe permitir eliminar nodos del grafo de datos.

Entrada:

Selección del nodo

Resultado esperado:

Nodo eliminado del sistema

* **RF-10 Filtros en Visualización del Mapa**

El sistema debe permitir aplicar filtros en la visualización del mapa.

Entrada:

Parámetros de filtrado

Resultado esperado:

Mapa filtrado según selección

* **RF-11 Recomendaciones Alternativas**

El sistema debe generar recomendaciones alternativas al usuario.

Resultado esperado:

Lista de opciones adicionales recomendadas

* **RF-12 Estadísticas del Usuario**

El sistema debe mostrar estadísticas básicas del comportamiento del usuario.

Resultado esperado:

Visualización de métricas básicas

*  **RF-13 Favoritos**
El sistema debe permitir marcar lugares como favoritos.

Entrada:

Selección de lugar

Resultado esperado:

Lugar guardado en favoritos

* **RF-14 Solicitudes de Amistad**

El sistema debe permitir enviar solicitudes de amistad.

Entrada:

Usuario destino

Resultado esperado:

Solicitud enviada correctamente

* **RF-15 Búsqueda de Usuarios**

El sistema debe permitir buscar usuarios por nombre o alias.

Entrada:

Texto de búsqueda

Resultado esperado:

Lista de usuarios coincidentes

* **RF-16 Gestión de Solicitudes de Amistad**

El sistema debe permitir aceptar o rechazar solicitudes de amistad.

Entrada:

Acción del usuario

Resultado esperado:

Estado de solicitud actualizado

* **RF-17 Visualización de Gustos de Amigos**

El sistema debe permitir ver el mapa de gustos de amigos.

Resultado esperado:

Visualización de información social

* **RF-18 Invitaciones Personalizadas**

El sistema debe permitir enviar invitaciones personalizadas a lugares.

Entradas:

Lugar, usuario destino

Resultado esperado:

Invitación enviada

* **RF-19 Notificaciones**

El sistema debe enviar notificaciones al usuario.

Resultado esperado:

Notificación visible en el sistema

* **RF-20 Uso de Ubicación**

El sistema debe obtener y usar la ubicación del usuario para generar recomendaciones.

Entrada:

Ubicación del dispositivo

Resultado esperado:

Recomendaciones basadas en ubicación

* **RF-21 Filtros de Búsqueda y Recomendación**

El sistema debe permitir filtrar búsquedas y recomendaciones.

Entrada:

Parámetros de filtro

Resultado esperado:

Resultados filtrados

* **RF-22 Eliminación de Amigos**

El sistema debe permitir eliminar amigos del perfil.

Entrada:

Selección del amigo

Resultado esperado:

Amigo eliminado de la lista

* **RF-23 Lista de Descubrimiento**

El sistema debe permitir agregar lugares a la lista de descubrimiento del usuario.

Entrada:

Selección de lugar

Resultado esperado:

Lugar agregado a la lista



## **Análisis de la competencia**

Con el fin de identificar el posicionamiento estratégico de **Ferv** dentro del ecosistema de aplicaciones de descubrimiento urbano y recomendación de lugares, se realizó un análisis comparativo de plataformas que presentan funcionalidades similares en términos de:

- Descubrimiento de espacios de ocio
- Recomendaciones personalizadas
- Uso de mapas interactivos
- Componentes sociales
- Sistemas de recomendación basados en datos

A continuación, se presentan tres aplicaciones relevantes del mercado y su comparación con Ferv.

## 1. Google Maps

### Empresa proveedora
**Google LLC**

### Costo
Gratuito para usuarios finales.

### Descripción

Google Maps es una plataforma global de navegación y descubrimiento de lugares que permite:

- Búsqueda de restaurantes, bares, parques y comercios.
- Visualización de mapas interactivos con zoom y navegación.
- Sistema de reseñas y calificaciones.
- Recomendaciones basadas en ubicación, historial y popularidad.
- Información en tiempo real (horarios, tráfico, afluencia).

### Uso de tecnología

Google Maps utiliza inteligencia artificial principalmente para:

- Ranking de resultados según popularidad.
- Predicción de tráfico y tiempos de llegada.
- Sugerencias basadas en comportamiento masivo.

### Diferencias frente a Ferv

| Aspecto | Google Maps | Ferv |
|----------|-------------|------|
| Enfoque | Navegación y eficiencia | Exploración intencional |
| Personalización | Basada en datos masivos | Basada en mapa subjetivo |
| IA conversacional | No | Sí (RAG + Gemma) |
| Representación visual de gustos | No | Sí (grafo dinámico) |

### Factor diferenciador

Ferv prioriza la afinidad individual construida progresivamente mediante un mapa personal de gustos, mientras Google Maps prioriza popularidad y eficiencia de navegación.

## 2. Yelp

### Empresa proveedora
**Yelp Inc.**

### Costo
Gratuito para usuarios. Modelo de ingresos basado en publicidad y promoción de negocios.

### Descripción

Yelp es una plataforma de reseñas y descubrimiento de negocios locales que permite:

- Consultar opiniones de otros usuarios.
- Filtrar por categoría, precio y ubicación.
- Visualizar calificaciones promedio.
- Obtener recomendaciones basadas en historial de búsquedas.

### Uso de tecnología

Utiliza algoritmos de recomendación basados en:

- Comportamiento previo del usuario.
- Popularidad del establecimiento.
- Relevancia por categoría.

### Diferencias frente a Ferv

| Aspecto | Yelp | Ferv |
|----------|------|------|
| Base de recomendación | Reseñas públicas | Afinidad semántica |
| Mapa personalizado | No | Sí |
| Clustering de gustos | No | Sí |
| IA conversacional | No | Sí |

### Factor diferenciador

Ferv no depende de reseñas masivas ni reputación pública, sino que construye un modelo de afinidad personalizado apoyado en RAG y base de datos vectorial.

## 3. Foursquare (Swarm)

### Empresa proveedora
**Foursquare Labs Inc.**

### Costo
Gratuito para usuarios. Monetización basada en análisis de datos y servicios empresariales.

### Descripción

Foursquare es una plataforma de descubrimiento urbano que permite:

- Recomendaciones basadas en historial de visitas.
- Check-ins sociales.
- Sugerencias según patrones de movilidad.
- Exploración por categorías.

### Uso de tecnología

Emplea análisis de datos de ubicación y comportamiento para generar recomendaciones estadísticas basadas en tendencias.

### Diferencias frente a Ferv

| Aspecto | Foursquare | Ferv |
|----------|-------------|------|
| Enfoque | Movilidad y tendencias | Identidad urbana personal |
| Representación del gusto | Implícita | Explícita (grafo) |
| IA explicable | No | Sí |
| Expansión guiada del mapa | No | Sí |

### Factor diferenciador

Ferv propone una construcción consciente y visual del mapa personal, no únicamente recomendaciones basadas en patrones agregados de comportamiento.

## Comparación General

| Plataforma | IA Conversacional | Mapa Personal | Clustering Visual | Base Semántica (RAG) | Enfoque Principal |
|------------|------------------|---------------|-------------------|----------------------|-------------------|
| Google Maps | No | No | No | No | Navegación |
| Yelp | No | No | No | No | Reseñas |
| Foursquare | No | Parcial | No | No | Tendencias |
| **Ferv** | Sí | Sí | Sí | Sí | Exploración intencional |

## Conclusión

Aunque existen múltiples aplicaciones que permiten descubrir lugares de ocio y entretenimiento, ninguna integra de manera conjunta:

- Un agente conversacional basado en IA (RAG + modelo generativo).
- Un mapa dinámico que represente explícitamente los gustos del usuario.
- Clustering visual de afinidades.
- Expansión guiada del mapa personal.
- Construcción de identidad urbana mediante interacción consciente.

Ferv se posiciona como:

Un sistema de exploración urbana asistido por inteligencia artificial que construye un mapa subjetivo y evolutivo de afinidades personales.

## **Story Mapping**
[Story mapping](https://lucid.app/lucidchart/1881160b-d718-4925-90f8-c059993bbd69/edit?viewport_loc=-1396%2C-667%2C5364%2C2818%2C0_0&invitationId=inv_0a91a4f0-5cf2-42d2-a8c2-1cf4e80d0187)


# Actividades principales del usuario

El flujo de uso del sistema se organiza en seis actividades principales:

1. Mapa de gustos
2. Recomendaciones
3. Cuenta de usuario y persistencia
4. Compartir mapa
5. Amigos e invitaciones
6. Salir ya

Estas actividades representan las funcionalidades principales que el usuario
puede realizar dentro del sistema.

---

# Historias de usuario por actividad

## 1. Mapa de gustos

Permite al usuario construir su propio mapa de lugares favoritos.

Historias de usuario:

- HU01 Agregar lugares
- HU03 Descubrir ampliando mapa
- HU09 Eliminar lugares
- HU10 Filtros de mapa
- HU13 Favoritos

Requerimientos funcionales relacionados:

- RF02 Mapa interactivo
- RF09 Eliminar nodos del grafo
- RF10 Filtros de visualización del mapa
- RF13 Marcar lugares como favoritos

---

## 2. Recomendaciones

Permite al usuario descubrir nuevos lugares mediante inteligencia artificial.

Historias de usuario:

- HU02 Solicitar recomendación por chat
- HU11 Recomendaciones exploratorias
- HU04 Lista de descubrimiento

Requerimientos funcionales:

- RF01 Búsqueda semántica con RAG
- RF04 Chat IA de recomendaciones
- RF23 Lista de descubrimiento
- RF11 Recomendaciones alternativas

---

## 3. Cuenta de usuario y persistencia

Gestiona la autenticación y la personalización del usuario.

Historias de usuario:

- HU05 Crear perfil de usuario
- HU06 Registro e inicio de sesión
- HU07 Mantener sesión
- HU12 Estadísticas de usuario

Requerimientos funcionales:

- RF03 Perfilado de usuario
- RF05 Registro de usuario
- RF06 Login de usuario
- RF07 Sesión persistente
- RF12 Estadísticas básicas de usuario

---

## 4. Compartir mapa

Permite compartir o exportar el mapa personal.

Historias de usuario:

- HU08 Exportar mapa

Requerimientos funcionales:

- RF08 Exportar mapa
- RF17 Ver mapa de amigos

---

## 5. Amigos e invitaciones

Permite interacción social entre usuarios.

Historias de usuario:

- HU14 Solicitudes de amistad
- HU15 Ver mapa de amigos
- HU16 Invitaciones a amigos
- HU19 Notificaciones de actividad de amigos
- HU20 Eliminar amigos

Requerimientos funcionales:

- RF14 Enviar solicitudes de amistad
- RF15 Buscar usuarios por nombre o alias
- RF16 Gestionar solicitudes de amistad
- RF18 Enviar invitaciones personalizadas
- RF19 Notificaciones al usuario
- RF22 Eliminar amigos

---

## 6. Salir ya

Permite al usuario recibir recomendaciones inmediatas según su contexto.

Historias de usuario:

- HU17 Salir ya
- HU18 Tipos de solicitud salir ya

Requerimientos funcionales:

- RF20 Contexto geográfico del usuario


![Ferv Story Mapping](https://github.com/user-attachments/assets/f3c220ea-350f-4054-9036-9a1a6666bd58)


## **Backlog**
[Backlog](https://github.com/users/JBaronOsorio/projects/2/views/1)

## **Sprint 1 planning**
[Sprint 1](https://github.com/users/JBaronOsorio/projects/2/views/3)

El primer sprint de desarrollo se enfocará en construir los cimientos sobre los que se desarrollarán las historias de usuario (Solo contiene requisitos funcionales). Estos son:
- El renderizado y actualización del mapa interactivo. (RF02)
- El modelo tipo RAG con su módulo de preprocesamiento de solicitudes. (RF01)
- La estructura de la data estructurada + embeddings, así como la obtención de la data misma (RF01, RF03)

# **Diseño de la arquitectura**

## **Dimensiones del sistema y requisitos no funcionales**

**Dimensiones del Sistema**

El sistema ha sido diseñado para soportar un entorno de uso concurrente moderado, considerando un crecimiento progresivo en la cantidad de usuarios y en la cantidad de información procesada. Estas dimensiones permiten estimar el tamaño del sistema, su capacidad operativa y los escenarios de uso esperados.

**Cantidad de usuarios esperados:**

* Usuarios registrados esperados durante el primer año: 1.000 – 5.000 usuarios
* Usuarios concurrentes estimados: 50 – 200 usuarios simultáneos

**Peticiones promedio al sistema:**

* Peticiones promedio estimadas: 50 – 100 solicitudes por segundo
* Picos máximos estimados: Hasta 200 solicitudes por segundo

**Tiempos de respuesta esperados:**

**Búsquedas semánticas mediante modelo RAG: ≤ 3 segundos**
**Carga del mapa interactivo: ≤ 2 segundos**
**Procesos de autenticación: ≤ 1 segundo**
**Respuestas del chat basado en IA: 2 – 5 segundos**

**Disponibilidad del Sistema**

* Disponibilidad esperada: 90% de tiempo activo (uptime)
* Tiempo máximo de indisponibilidad mensual permitido: ≤ 7 horas

**Almacenamiento de Datos**

* Crecimiento estimado de datos: 5 – 20 GB por año
* Tipos de datos almacenados:
* Perfiles de usuario
* Historial de búsquedas
* Datos del grafo de gustos
* Interacciones sociales
* Preferencias y recomendaciones


**Requisitos No Funcionales**

Los requisitos no funcionales definen los atributos de calidad del sistema, incluyendo aspectos de seguridad, rendimiento, accesibilidad, usabilidad y escalabilidad.

**RNF-01 Seguridad**

* El sistema debe cifrar las credenciales de los usuarios mediante algoritmos seguros.
* El sistema debe proteger las sesiones activas mediante mecanismos seguros.
* El sistema debe proteger la información de ubicación del usuario.
* El sistema debe garantizar la confidencialidad de los datos personales.

**RNF-02 Rendimiento**

* El sistema debe soportar al menos 100 peticiones por segundo.
* El sistema debe mantener tiempos de respuesta menores a 3 segundos en operaciones principales.
* El sistema debe optimizar la carga del mapa y consultas semánticas.

**RNF-03 Accesibilidad**

* El sistema debe ser accesible desde dispositivos móviles y computadores.
* El sistema debe mantener interfaces claras y legibles.
* El sistema debe permitir navegación intuitiva.

**RNF-04 Usabilidad**

* La interfaz debe ser intuitiva para nuevos usuarios.
* Un usuario nuevo debe poder aprender el uso básico del sistema en menos de 10 minutos.
* El sistema debe minimizar pasos para acciones principales.

**RNF-05 Escalabilidad**

* El sistema debe permitir el incremento de usuarios sin afectar el rendimiento.
* El sistema debe permitir la integración futura con nuevos servicios de inteligencia artificial.
* El sistema debe soportar ampliaciones en la base de datos.

**RNF-06 Mantenibilidad**

* El sistema debe tener código documentado.
* El sistema debe utilizar arquitectura modular.
* El sistema debe permitir actualizaciones sin afectar la operación principal.

**RNF-07 Compatibilidad**

* El sistema debe ser compatible con navegadores web modernos.
* El sistema debe adaptarse a diferentes tamaños de pantalla.

**RNF-08 Monitoreo**

* El sistema debe registrar logs de errores.
* El sistema debe permitir monitoreo del rendimiento.
* El sistema debe permitir análisis de uso del sistema.



## **Modelado del dominio**
```mermaid
classDiagram

%% =========================
%% USUARIO Y PERFIL
%% =========================

class Usuario {
    +id: UUID
    +nombre: String
    +email: String
    +passwordHash: String
    +fechaRegistro: DateTime
    +autenticado: Boolean
    +registrar()
    +autenticar()
    +cerrarSesion()
}

class Perfil {
    +id: UUID
    +preferencias: JSON
    +historialBusquedas: List
    +actualizarPerfil()
    +calcularEstadisticas()
}

Usuario "1" --> "1" Perfil

%% =========================
%% LUGARES Y MAPA
%% =========================

class Lugar {
    +id: UUID
    +nombre: String
    +descripcion: Text
    +categoria: String
    +presupuesto: String
    +latitud: Float
    +longitud: Float
    +horario: String
    +vectorEmbedding: Vector
}

class MapaGustos {
    +id: UUID
    +visualizacionTipo: String
    +agregarLugar()
    +eliminarLugar()
    +filtrar()
    +exportar()
}

Usuario "1" --> "1" MapaGustos
MapaGustos "1" --> "*" Lugar

%% =========================
%% SOCIAL
%% =========================

class Amistad {
    +id: UUID
    +estado: String
    +fechaSolicitud: DateTime
    +aceptar()
    +rechazar()
}

class Invitacion {
    +id: UUID
    +mensaje: String
    +fechaEnvio: DateTime
    +enviar()
}

Usuario "1" --> "*" Amistad
Usuario "1" --> "*" Invitacion

%% =========================
%% RECOMENDACIONES
%% =========================

class Recomendacion {
    +id: UUID
    +tipo: String
    +score: Float
    +generar()
}

class ServicioRecomendacion {
    +generarPorMapa()
    +generarPorChat()
    +generarAlternativas()
}

Usuario "1" --> "*" Recomendacion
ServicioRecomendacion --> Recomendacion

%% =========================
%% MOTOR RAG
%% =========================

class OrquestadorRAG {
    +procesarConsulta()
}

class GeneradorEmbeddings {
    +generarEmbedding(texto)
}

class BaseVectorial {
    +buscarSimilares()
    +guardarVector()
}

class LLM {
    +generarRespuesta()
}

ServicioRecomendacion --> OrquestadorRAG
OrquestadorRAG --> GeneradorEmbeddings
OrquestadorRAG --> BaseVectorial
OrquestadorRAG --> LLM
```


## **Descripción de los componentes**
- **Servicio de Usuarios**: Gestiona identidad, autenticación, perfilación y señales de comportamiento del usuario.
Es la fuente de verdad sobre preferencias explícitas e implícitas que alimentan el sistema de recomendación.
- **Servicio de Lugares**: Administra la base canónica de lugares (metadatos, categorías, ubicación, atributos).
Provee datos estructurados y normalizados para búsquedas, grafo y generación de embeddings.
- **Generador de embeddings**: Convierte lugares, perfiles y consultas en representaciones vectoriales semánticas.
Permite realizar búsquedas por similitud y es la base técnica del Retrieval en RAG.
- **Servicio de Grafos**: Gestiona el mapa de gustos del usuario como estructura relacional (nodos y aristas).
Expone contexto estructural que complementa la búsqueda semántica.
- **Servicio de Recomendaciones**: Construye candidatos relevantes combinando: similitud semántica (embeddings), señales del grafo, preferencias del usuario, contexto temporal/geográfico. No genera texto, solo ranking estructurado.
- **Constructor de prompts**: Traduce el contexto estructurado (usuario + lugares + intención) en instrucciones óptimas para el modelo de lenguaje.
Estandariza el formato de entrada para el Orquestador RAG.
- **Orquestador RAG**: Coordina el flujo completo: Recupera documentos relevantes (vector search), Consolida contexto, Invoca el modelo de lenguaje, y Devuelve respuesta estructurada + explicación.
Es la capa de integración entre base de datos y modelo IA.
- **BD embeddings/Indexador**: Almacena y consulta vectores semánticos, Permite búsquedas eficientes por similitud (k-NN / cosine similarity).
Debe estar optimizada para consultas rápidas y escalabilidad.

## **Diagrama de componentes**

<img width="2025" height="810" alt="Ferv Componentes" src="https://github.com/user-attachments/assets/bb612ac8-6b80-4a74-b77a-a62133a8e17f" />

# **Diseño de interfaces**
## **Prototipo**
Para el desarrollo del prototipo usamos figma
https://www.figma.com/make/uR9yajd40A13v70ev5yjiG/Ferv?fullscreen=1&t=LAAAlMhiswnAxiEw-1 

## **Prueba de prototipo**

Con el fin de validar el diseño inicial del sistema, se realizó una sesión de pruebas utilizando el mockup interactivo desarrollado en Figma. Esta prueba permitió evaluar la navegación, comprensión de la interfaz y aceptación general del diseño por parte de usuarios potenciales.

**Participantes**

* Usuario 1 – Adolescente (18 años)
* Usuario 2 – Estudiante universitario (20 años)
* Usuario 3 – Joven tecólogo (20 años)
* Usuario 4 – Estudiante universitario (24 años)
* Usuario 5 – Estudiante universitario (21 años)
* Usuario 6 – Estudiante universitario (22 años)

**Herramienta Utilizada**

Figma – Prototipo interactivo

**Casos de Prueba Realizados**

Durante la sesión de validación se evaluaron principalmente aspectos relacionados con la navegación y comprensión general del sistema, ya que el prototipo no contaba con funcionalidades reales implementadas.

* Navegación inicial de la aplicación
* Acceso a la pantalla principal desde el inicio de sesión
* Exploración visual del mapa interactivo
* Visualización del módulo de chat de recomendaciones
* Acceso a la sección de favoritos

**Resultados**

En términos generales, los usuarios percibieron la interfaz como clara, intuitiva y fácil de comprender.
Todos los participantes lograron navegar entre las diferentes pantallas sin requerir instrucciones previas, lo que indica una buena estructura de flujo de usuario.

Adicionalmente, los usuarios identificaron correctamente las funciones principales del sistema y manifestaron que el diseño visual resulta atractivo, moderno y coherente con el tipo de aplicación.

**Aceptación del Usuario**

La mayoría de los participantes indicaron que el diseño cumple con las expectativas iniciales del sistema en términos de experiencia de usuario y navegación.

Con base en estos resultados, se considera que el prototipo es adecuado para avanzar hacia la fase de desarrollo e implementación de funcionalidades reales.