# Versión final del caso de negocio - Ferv Mayo del 2026

 
## Tabla de contenidos
1. [Descripción del negocio](#1-descripción-del-negocio)
2. [Análisis del mercado](#2-análisis-del-mercado)
3. [Finanzas](#3-finanzas)
4. [Gestión de riesgos](#4-gestión-de-riesgos)
5. [Modelo de negocio](#5-modelo-de-negocio)
6. [Viabilidad del proyecto](#6-viabilidad-del-proyecto)
---
 
## 1. Descripción del negocio
 
Ferv es una plataforma web de descubrimiento urbano diseñada para ayudar a las personas a encontrar espacios de ocio, entretenimiento y terceros espacios alineados con sus gustos e intereses. Mediante un sistema de recomendación impulsado por inteligencia artificial, Ferv permite explorar la ciudad de forma intencional, evitando la saturación de recomendaciones virales y facilitando el descubrimiento de lugares auténticos y afines a cada usuario.
 
> **Misión:** Facilitar el descubrimiento interactivo y personalizado de terceros espacios y lugares de ocio en la ciudad.
 
> **Visión:** Convertirse en una plataforma líder de descubrimiento urbano en Colombia en los próximos 5 años.
 
> **Valores:** Innovación — construir una plataforma donde el descubrimiento se aleje de la saturación de contenido de bajo valor. Empatía — escuchar las necesidades de los usuarios y retroalimentar continuamente el desarrollo. Confiabilidad — garantizar que los datos y recomendaciones sean de valor y enriquezcan la experiencia urbana.
 
### Producto y propuesta de valor
 
Ferv ofrece cuatro componentes principales:
 
- **AI Street Companion** — sistema de recomendación conversacional que sugiere lugares según personalidad, actividades, presupuesto y contexto.
- **Personal City Map** — los usuarios crean y gestionan un mapa propio con sus lugares favoritos representado como un grafo de afinidades.
- **Intent-Based Discovery** — búsqueda de espacios según ambiente, tipo de plan, horario o experiencia deseada.
- **Smart Recommendations Engine** — recomendaciones dinámicas basadas en preferencias reales y lugares previamente guardados.
| Para el usuario | Ferv lo resuelve así |
|---|---|
| Recomendaciones poco alineadas a lo que busca | Construcción activa de perfil de gustos + RAG semántico |
| Lugares fuera de lo viral, difíciles de encontrar | Grafo personal que evoluciona con cada interacción |
| Mapa poco interactivo | Mapa visual propio que el usuario construye y controla |
| Saturación de contenido patrocinado | Curaduría sin algoritmos de viralidad ni contenido pagado |
 
---
 
## 2. Análisis del mercado
 
### Tendencias del mercado
 
El concepto de terceros espacios ha adquirido mayor relevancia en el desarrollo urbano moderno, impulsado por cambios en los hábitos sociales y el uso de la tecnología. Las ciudades promueven modelos como la "Ciudad de 15 minutos", donde los espacios sociales, culturales y de ocio se encuentran a corta distancia de las zonas residenciales, fomentando la interacción comunitaria.
 
Se evidencia además el crecimiento de espacios híbridos y multifuncionales donde cafeterías, restaurantes y establecimientos culturales combinan actividades sociales, laborales y recreativas. Paralelamente, los consumidores muestran una creciente preferencia por establecimientos locales e independientes, buscando experiencias más auténticas y personalizadas.
 
### Segmentación del mercado
 
| Criterio | Descripción |
|---|---|
| Demografía | Personas de estrato 3 en adelante. Adultos independientes de mediana capacidad adquisitiva, familiarizados con medios digitales. |
| Geografía | Área metropolitana del Valle de Aburrá, Antioquia, Colombia. |
| Edad | Entre 16 y 50 años. |
| Intereses | Personas sociales que disfrutan salir con amigos o familia, y compartir en espacios de comida, bebida, música o compañía. |
 
### Perfiles de cliente objetivo
 
**Buyer Persona 1 — Explorador Familiar Activo**
 
Adulto entre 30 y 45 años, profesional, con pareja e hijos, residente en ciudad. Valora su tiempo libre y busca optimizarlo.
 
| Dimensión | Detalle |
|---|---|
| Motivaciones | Encontrar planes distintos para compartir en familia; espacios para actividad física; lugares con buena oferta gastronómica y ambiente seguro. |
| Retos | Recomendaciones genéricas y repetidas; pérdida de tiempo buscando planes adecuados para todos. |
| Objetivos | Curaduría basada en intereses reales; descubrimiento constante; confianza basada en comunidad. |
 
**Buyer Persona 2 — Descubridor Urbano Social**
 
Adulto joven entre 22 y 32 años, profesional o estudiante, sin hijos. Vida social activa y digital.
 
| Dimensión | Detalle |
|---|---|
| Motivaciones | Descubrir bares, cervecerías, música en vivo; probar nuevos restaurantes; espacios para entrenar o hacer actividad física alternativa. |
| Retos | Saturación de opciones sin diferenciación; plataformas que solo muestran "lo popular". |
| Objetivos | Lugares caracterizados por experiencia, no solo por categoría; recomendaciones dinámicas y diversas. |
 
### Análisis de competencia
 
| Plataforma | Fortalezas | Debilidades |
|---|---|---|
| Google Maps | Amplia cobertura; integración con otros servicios; alta confianza. | Recomendaciones por popularidad y cercanía; no construye identidad de gustos. |
| Tripadvisor | Gran volumen de reseñas; posicionamiento en turismo. | Recomendaciones por promedios; usuario pasivo. |
| Yelp | Sistema de reseñas detalladas; filtros por categorías. | Personalización limitada; dependencia de etiquetas. |
| Instagram / TikTok | Alto nivel de descubrimiento; algoritmos efectivos. | No diseñados para recomendar lugares; recomendaciones basadas en viralidad. |
 
El mercado actual se centra en recomendaciones automáticas basadas en popularidad. Ferv se posiciona por profundidad en la experiencia: construcción activa de un mapa personal de gustos, procesamiento semántico del feedback y recomendaciones explicables.
 
---
 
## 3. Finanzas
 
### 3.1 Presupuesto pre-operación
 
Estimación del costo total para desarrollar y llevar el producto al mercado.
 
| Rubro | Unidad | Costo unitario | Cantidad | Subtotal COP | Subtotal USD |
|---|---|---|---|---|---|
| Desarrollador (hora) | Hora | $22.000 / $5.5 USD | 212 hrs | $5.104.000 | $1.276 |
| Product Owner (hora) | Hora | $150.000 / $37.5 USD | 5 hrs | $750.000 | $187.5 |
| Diseñador UX/UI (hora) | Hora | $22.000 / $5.5 USD | 20 hrs | $440.000 | $110 |
| Computadores (disponibles) | Unidad | $0 | 3 | $0 | $0 |
| API LLM (Gemini) | Mes | $200.000 / $50 USD | 3 meses | $600.000 | $150 |
| Servidor AWS EC2 | Mes | $49.000 / $12.26 USD | 3 meses | $147.000 | $36.78 |
| Base de datos RDS | Mes | $368.000 / $91.98 USD | 3 meses | $1.104.000 | $275.94 |
| Almacenamiento S3 | Mes | $1.600 / $0.41 USD | 3 meses | $4.800 | $1.23 |
| Base vectorial (pgvector) | Mes | $100.000 / $25 USD | 3 meses | $300.000 | $75 |
| Refrigerios pruebas | Sesión | $50.000 / $15 USD | 2 sesiones | $100.000 | $100 |
| Registro de marca | Global | $1.500.000 / $375 USD | 1 | $1.500.000 | $375 |
| Marketing inicial | Global | $500.000 / $125 USD | 1 | $500.000 | $125 |
| **TOTAL** | | | | **$10.549.800** | **$2.698** |
 
### 3.2 Presupuesto de operación mensual
 
**Costos fijos**
 
| Rubro | Valor mensual COP | Valor mensual USD |
|---|---|---|
| Servidor AWS EC2 (t3.small) | ~$49.000 | ~$12.26 |
| Base de datos RDS (db.t3.small) | ~$368.000 | ~$91.98 |
| Almacenamiento S3 | ~$1.600 | ~$0.41 |
| API LLM (Gemini — cuota mínima) | ~$200.000 | ~$50 |
| Base de datos vectorial (pgvector) | ~$100.000 | ~$25 |
| Dominio web | ~$12.000 | ~$3 |
| **Total costos fijos** | **~$730.600** | **~$182.65** |
 
**Costos variables (por usuario/mes)**
 
| Rubro | Valor COP/usuario | Valor USD/usuario |
|---|---|---|
| Tokens LLM por sesión (~500 tokens) | ~$80 | ~$0.02 |
| Almacenamiento adicional (vectores + perfil) | ~$20 | ~$0.005 |
| **Total costos variables** | **~$100** | **~$0.025** |
 
### 3.3 Proyecciones financieras
 
| Mes | Usuarios activos | Ingresos COP | Costos COP | Flujo de caja COP |
|---|---|---|---|---|
| 1 | 50 | $0 | ~$735.000 | -$735.000 |
| 2 | 150 | $0 | ~$745.000 | -$745.000 |
| 3 | 300 | $0 | ~$760.000 | -$760.000 |
| 6 | 800 | ~$1.200.000 | ~$810.000 | +$390.000 |
| 12 | 2.000 | ~$3.000.000 | ~$930.000 | +$2.070.000 |
 
**Burn rate:** ~$745.000 COP/mes (~$186 USD) durante los primeros 3 meses.  
**Runway estimado:** con el presupuesto inicial, aproximadamente 14 meses de operación.
 
### 3.4 Necesidades de financiamiento
 
En esta etapa el proyecto opera con recursos propios del equipo de desarrollo. Para una fase de crecimiento posterior al prototipo se evaluará la posibilidad de financiamiento externo mediante convocatorias universitarias, fondos de emprendimiento o capital semilla, tomando como base las métricas de adopción obtenidas durante el despliegue del Sprint 3.
 
---
 
## 4. Gestión de riesgos
 
### 4.1 Inventario de riesgos
 
| Código | Riesgo | Descripción |
|---|---|---|
| R01 | Cold start del sistema | Sin datos previos del usuario las recomendaciones iniciales son genéricas, generando mala primera impresión. |
| R02 | Resistencia a la complejidad | Los usuarios pueden percibir la plataforma como compleja si el onboarding no está suficientemente guiado. |
| R03 | Delimitación incorrecta de la IA | El LLM puede generar recomendaciones fuera del contexto de Ferv si los prompts no están bien acotados. |
| R04 | Cambio en dependencias de software | Actualizaciones incompatibles en librerías clave pueden romper funcionalidades críticas. |
| R05 | Cambio mayor en la interfaz | Rediseños significativos en etapas avanzadas implican alto costo de re-implementación. |
| R06 | Aumento en costos de APIs | Cambios en los precios de Gemini u otras APIs pueden hacer inviable el modelo de costos. |
| R07 | Datos de lugares insuficientes | Un dataset insuficiente limita la capacidad del sistema para generar sugerencias relevantes. |
| R08 | RAG con resultados irrelevantes | Embeddings mal calibrados retornan lugares poco relacionados con la consulta del usuario. |
| R09 | Latencia alta en pgvector | Las búsquedas por similitud presentan tiempos inaceptables a medida que crece el volumen. |
| R10 | Incumplimiento de privacidad | El almacenamiento de preferencias y ubicación puede incumplir la Ley 1581 de Colombia. |
| R11 | Abandono del equipo | La salida de un integrante afecta el ritmo y continuidad dado el equipo de solo 3 personas. |
| R12 | Baja adopción inicial | Los usuarios no regresan si las recomendaciones iniciales no son suficientemente relevantes. |
| R13 | Falla en la API de Gemini | Cambios en disponibilidad de Gemini pueden interrumpir la generación de conexiones del grafo. |
 
### 4.2 Matriz de probabilidad e impacto
 
| Probabilidad / Impacto | Marginal | Moderado | Crítico |
|---|---|---|---|
| Muy probable | | R04 | R05, R08 |
| Posible | R06, R13 | R02, R09 | R07, R12 |
| Poco probable | | R03, R11 | R01, R10 |
 
### 4.3 Estrategias de mitigación
 
| Código | Riesgo | Estrategia |
|---|---|---|
| R01 | Cold start | Onboarding con cuestionario de gustos (HU05) para recopilar preferencias antes de la primera recomendación. Usar preferencias declaradas como filtro inicial del RAG. |
| R02 | Complejidad | Flujo de onboarding guiado y progresivo. Validación con pruebas de usabilidad (Protocolo SUS, Sprint 3). |
| R03 | Delimitación IA | Prompts con restricciones explícitas de dominio. Estructuración y validación de outputs del LLM. |
| R04 | Dependencias | Versionado explícito en `requirements.txt`. Pruebas automáticas en cada PR para detectar incompatibilidades. |
| R05 | Interfaz | Sistema de diseño establecido desde Sprint 1; validación con usuarios antes de cambios grandes. |
| R06 | Costos API | Monitoreo de consumo mensual. Evaluación de alternativas open source si los costos escalan. |
| R07 | Datos | Diversificación de fuentes. Priorizar calidad editorial sobre cantidad en el dataset inicial. |
| R08 | RAG | Evaluación de embeddings con consultas representativas. Considerar cambio de modelo si los resultados son consistentemente pobres. |
| R09 | Latencia | Índice IVFFLAT o HNSW en la columna de embeddings. Limitar `top_k` por defecto y paginar resultados. |
| R10 | Privacidad | Política de privacidad en onboarding. Consentimiento explícito antes de almacenar preferencias. Cumplimiento Ley 1581 y Decreto 1377. |
| R11 | Equipo | Documentación técnica actualizada en la wiki. Distribución del conocimiento mediante revisiones cruzadas de código (pull requests). |
| R12 | Adopción | Recomendaciones iniciales basadas en preferencias del onboarding. Medir tasa de retorno como métrica desde Sprint 3. |
| R13 | Gemini | Manejo de errores con fallback: si Gemini falla, retornar el grafo sin edges en lugar de un error 500. Monitorear estado de la API. |
 
---
 
## 5. Modelo de negocio
 
### Estrategia de monetización
 
En la etapa actual Ferv opera como producto académico sin modelo de ingresos activo. La siguiente tabla proyecta las líneas de monetización para una fase comercial posterior:
 
| Línea de ingreso | Descripción | Timing |
|---|---|---|
| Suscripción Ferv Pro | Funcionalidades premium: mapa de amigos, exportación del mapa, estadísticas avanzadas. | Mes 6+ |
| Partnerships con lugares | Presencia curada (no patrocinada) de establecimientos locales que cumplan estándares de calidad de Ferv. | Mes 9+ |
| Datos agregados (B2B) | Reportes de tendencias de ocio urbano anonimizados para planeadores urbanos e investigadores. | Año 2+ |
 
### Canales de distribución y adquisición
 
- Marketing de contenido en redes sociales orientado a comunidades de ocio urbano en Medellín.
- Referidos de usuario: incentivo para compartir el mapa personal con amigos.
- Alianzas con eventos culturales y gastronómicos de la ciudad.
- Posicionamiento orgánico (SEO) en búsquedas relacionadas con terceros espacios y ocio en Medellín.
### Métricas clave de éxito
 
| Métrica | Objetivo (mes 6) | Descripción |
|---|---|---|
| DAU / MAU | > 20% | Ratio de usuarios activos diarios sobre mensuales — indica retención. |
| Tasa de retorno | > 40% | Porcentaje de usuarios que regresan después de la primera sesión. |
| Nodos por usuario | > 5 nodos | Promedio de lugares agregados al mapa personal. |
| Puntaje SUS | ≥ 68 | Usabilidad percibida en pruebas formales con usuarios reales. |
| Tiempo medio en app | > 4 min/sesión | Indica engagement con el grafo y el sistema de recomendación. |
 
---
 
## 6. Viabilidad del Proyecto
 
### 6.1 Análisis de viabilidad técnica
 
Ferv fue construido sobre un stack maduro y bien documentado que demostró ser adecuado para las necesidades del proyecto. Django 6.0.3 con Django REST Framework proveyó una base sólida para el backend, con autenticación, manejo de sesiones y exposición de APIs sin fricciones significativas. PostgreSQL con pgvector permitió almacenar y consultar embeddings semánticos directamente en la base de datos relacional, evitando la necesidad de una base vectorial externa y reduciendo la complejidad de la infraestructura.
 
La integración con Gemini 1.5 Flash para la generación de conexiones del grafo y con sentence-transformers para los embeddings RAG resultó funcional, aunque con una dependencia crítica identificada: la estabilidad del JSON retornado por Gemini. Este riesgo fue mitigado con un mecanismo de fallback que retorna el grafo sin edges en lugar de un error 500 cuando el LLM falla.
 
El frontend en D3.js v7 con JavaScript vanilla permitió construir la visualización del grafo de forma eficiente sin añadir dependencias de framework. La arquitectura modular adoptada en el Sprint 3 (ocho módulos con responsabilidad única) mejoró significativamente la mantenibilidad del código.
 
**Conclusión técnica:** el proyecto es técnicamente viable. Las decisiones de arquitectura tomadas durante el desarrollo son sostenibles para una escala inicial de hasta 5.000 usuarios, con ajustes de infraestructura identificados y documentados para fases de crecimiento posteriores.
 
### 6.2 Análisis de viabilidad operativa
 
El equipo de tres personas logró construir y entregar un MVP funcional en tres sprints de tres semanas cada uno, cubriendo autenticación, perfil de usuario, mapa interactivo con grafo D3, sistema de recomendación semántica, chat con IA, filtros, favoritos, exportación y estadísticas. Esto demuestra que el proyecto es operable con un equipo pequeño en etapa temprana.
 
Los costos operativos mensuales estimados (~$730.000 COP en costos fijos) son bajos para los estándares de una startup de software, y el modelo de costos variables por usuario (~$100 COP/usuario/mes) es escalable. El runway estimado de 14 meses con el presupuesto inicial da margen suficiente para alcanzar tracción antes de necesitar financiamiento externo.
 
Los principales riesgos operativos identificados — cold start del sistema de recomendación, dependencia de APIs externas y baja adopción inicial — tienen estrategias de mitigación definidas y parcialmente implementadas (onboarding con encuesta de gustos, fallback de Gemini, métricas de retención desde el Sprint 3).
 
**Conclusión operativa:** el proyecto es operativamente viable para una fase de lanzamiento limitado al área metropolitana de Medellín. La estructura de costos, el tamaño del equipo y las decisiones de producto son coherentes con los recursos disponibles y el mercado objetivo definido.
 
### 6.3 Conclusión del caso de negocio
 
Ferv es un proyecto viable técnica y operativamente. El MVP desarrollado en los tres sprints valida que es posible construir una plataforma de descubrimiento urbano personalizado con un equipo pequeño, un stack accesible y un presupuesto acotado, sin sacrificar la calidad de la experiencia de usuario ni la solidez del sistema de recomendación.
 
El análisis de mercado confirma que existe un espacio no ocupado entre las plataformas de recomendación actuales — todas basadas en popularidad y reseñas masivas — y la propuesta de Ferv de construcción activa de un mapa personal de gustos asistido por IA. Esta diferenciación es sostenible en el tiempo porque se apoya en una arquitectura de datos propia (el grafo de usuario) que se vuelve más valiosa con el uso, creando un efecto de retención orgánico.
 
Las proyecciones financieras muestran un punto de equilibrio alcanzable en el mes 6 con 800 usuarios activos, un objetivo conservador dado el mercado objetivo y los canales de distribución planteados. Con las líneas de monetización proyectadas (suscripción Pro, partnerships curados y datos agregados B2B), el modelo de negocio tiene potencial de escalar de forma sostenible sin depender de publicidad ni de la viralización del contenido — principios que son además coherentes con los valores del producto.