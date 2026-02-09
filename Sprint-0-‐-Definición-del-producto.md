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
| Salomé Serna Restrepo | ssernar2@eafit.edu.co | FALTA | Desarrollador, CEO |
| Jacobo Giraldo Zuluaga | jgiraldoz@eafit.edu.co | FALTA | Desarrollador, CEO |
| Juan José Baron Osorio | jjbarono@eafit.edu.co | FALTA | Desarrollador, CEO |


### Product Owner 
Juan David Martinez Vargas - jdmartinev@eafit.edu.co

## **Público objetivo y contexto**

**Público objetivo:**

La aplicación está dirigida principalmente a jóvenes y adultos jóvenes entre 18 y 35 años, con alta actividad social, familiarizados con el uso de aplicaciones móviles y abiertos al uso de inteligencia artificial para la toma de decisiones en actividades de ocio.

**Contexto de uso:**

La aplicación se utiliza en contextos de planificación y ejecución de actividades sociales, permitiendo al usuario descubrir lugares, recibir recomendaciones personalizadas mediante IA, interactuar socialmente con amigos y explorar opciones mediante mapas interactivos y búsquedas semánticas basadas en modelos RAG.


**Diagrama de contexto:**


<img width="1080" height="1080" alt="Context_Diagram" src="https://github.com/user-attachments/assets/aa37ff5f-6a47-4ae5-abdc-b77df89c14ee" />



## **Descripción del proceso de interacción**
BARON

## **Glosario de términos**

Este glosario define los conceptos clave utilizados en el proyecto **Ferv**, alineados con su problemática, propuesta de valor y decisiones tecnológicas. Su objetivo es establecer un lenguaje común para el equipo de desarrollo, diseño y evaluación académica.

---

## A

### Agente de IA

Entidad de software que interactúa de manera autónoma con el usuario, interpreta intenciones, consulta información relevante y genera respuestas contextualizadas. En Ferv, el agente actúa como un **"amigo callejero"**, guiando el descubrimiento urbano de forma conversacional.

### Algoritmos de Viralidad

Mecanismos utilizados por plataformas digitales para priorizar contenido con alto potencial de interacción masiva. En el contexto del problema, estos algoritmos contribuyen a la homogeneización y saturación de lugares de ocio.

---

## B

### Base de Datos Vectorial

Sistema de almacenamiento que representa información como vectores numéricos, permitiendo búsquedas semánticas por similitud. En Ferv, se utiliza para almacenar descripciones de lugares, experiencias y preferencias del usuario.

### Búsqueda Semántica

Tipo de búsqueda que prioriza el significado y la intención del usuario por encima de coincidencias literales de texto. Es fundamental para generar recomendaciones relevantes y personalizadas.

---

## C

### Colección de Lugares

Conjunto personal de espacios (bares, cafés, bibliotecas, parques, etc.) que el usuario guarda como parte de su mapa urbano. Esta colección evoluciona con la interacción y define futuras recomendaciones.

### Contexto Urbano

Conjunto de variables relacionadas con la ciudad (ubicación, cultura, horarios, dinámicas sociales) que influyen en la experiencia de ocio y descubrimiento.

---

## D

### Descubrimiento Intencional

Proceso consciente mediante el cual el usuario explora nuevos lugares según intereses reales, estados de ánimo y actividades específicas, en contraposición al consumo pasivo de recomendaciones virales.

### Django

Framework web de alto nivel basado en Python, utilizado en Ferv para estructurar el backend, la lógica del sistema y la integración con el agente de IA.

---

## E

### Experiencia de Usuario (UX)

Conjunto de percepciones, emociones y respuestas que una persona experimenta al interactuar con Ferv. El proyecto prioriza una UX exploratoria, cercana y no comercial.

### Espacios de Ocio

Lugares destinados al entretenimiento, la cultura, el descanso o la socialización, considerados el núcleo del sistema de recomendaciones de Ferv.

---

## I

### Interacción Conversacional

Forma de comunicación entre el usuario y el sistema basada en lenguaje natural. Permite que las recomendaciones surjan del diálogo y no de filtros rígidos.

### Inteligencia Artificial Generativa

Rama de la IA enfocada en la generación de texto u otros contenidos. En Ferv se utiliza para interpretar solicitudes y construir respuestas contextualizadas.

---

## M

### Mapa Urbano Personal

Representación conceptual del conjunto de lugares significativos para un usuario. Se construye progresivamente a partir de experiencias, recomendaciones y elecciones conscientes.

### Modelo Gemma (Google DeepSpace)

Modelo de lenguaje desarrollado por Google, seleccionado en Ferv por su capacidad de razonamiento, generación de lenguaje natural y adaptación a contextos específicos.

---

## P

### Perfil de Usuario

Representación dinámica de gustos, preferencias, hábitos y experiencias del usuario. Este perfil no se basa en vigilancia pasiva, sino en interacción explícita.

### Problema de los Terceros Espacios

Dificultad contemporánea para encontrar lugares de encuentro auténticos debido a la saturación informativa, la comercialización de la atención y la viralización excesiva.

---

## R

### RAG (Retrieval-Augmented Generation)

Arquitectura que combina recuperación de información relevante con generación de lenguaje natural. Permite que el modelo de IA responda basándose en datos concretos y actualizables.

### Recomendación Personalizada

Sugerencia de lugares o actividades adaptada al contexto, intereses y mapa urbano del usuario, evitando resultados genéricos o patrocinados.

---

## T

### Terceros Espacios

Concepto sociológico que describe lugares distintos al hogar y al trabajo donde ocurre la vida social (cafés, bares, bibliotecas, parques, etc.). Son el eje central de Ferv.

### Transparencia Algorítmica

Principio de diseño que busca que el usuario comprenda, al menos conceptualmente, por qué una recomendación fue realizada.

---

## U

### Usuario Explorador

Rol del usuario dentro de Ferv, entendido no como consumidor pasivo, sino como agente activo que construye su experiencia urbana.

---

## V

### Vectorización

Proceso mediante el cual textos o descripciones se transforman en vectores numéricos para su análisis y comparación semántica.

### Viralización Comercial

Fenómeno en el cual lugares o experiencias se difunden masivamente con fines económicos, perdiendo autenticidad y diversidad.

---

## W

### Wiki del Proyecto

Espacio de documentación colaborativa donde se centralizan definiciones, decisiones de diseño, arquitectura y evolución conceptual de Ferv.

---

> **Nota:** Este glosario es un documento vivo y se actualizará conforme avance el desarrollo del proyecto y el Sprint 0.

# **Determinación de las necesidades**
## **Requisitos funcionales**
SALO


## **Análisis de la competencia**
BARON

## **Story Mapping**
JACO

## **Backlog**



## **Sprint 1 planning**


# **Diseño de la arquitectura**

## **Dimensiones del sistema y requisitos no funcionales**
SALO

## **Modelado del dominio**
BARON

## **Descripción de los componentes**
JACO

## **Diagrama de componentes**
JACP

# **Diseño de interfaces**
## **Prototipo**
SALO

## **Prueba de prototipo**