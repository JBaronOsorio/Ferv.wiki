## Tabla de contenidos
1. [Sprint Goal](#1-sprint-goal)
2. [Sprint Planning](#2-sprint-planning)
3. [Infraestructura técnica](#3-infraestructura-técnica)
4. [Caso de Negocio — Segunda versión](#4-caso-de-negocio--segunda-versión)
5. [Calidad del Software](#5-calidad-del-software)
6. [Pruebas Automáticas de Software](#6-pruebas-automáticas-de-software)
7. [Protocolo de Pruebas de Usabilidad](#7-protocolo-de-pruebas-de-usabilidad)

---

## 1. Sprint Goal

Al finalizar el Sprint 2, un usuario puede visualizar su mapa de nodos, agregar lugares directamente en él, solicitar recomendaciones por chat, descubrir lugares ampliando el mapa, gestionar una lista de descubrimiento, configurar su perfil de gustos y eliminar nodos no deseados. Adicionalmente, puede marcar lugares como favoritos y consultar estadísticas de su actividad en la plataforma.

**Duración:**
**Equipo:** Jacobo Giraldo, Juan José Barón, Salomé Serna
**Fecha de inicio:** 27/03/2026
**Fecha de cierre:** 21/04/2026

---

## 2. Sprint Planning

### Deuda técnica del Sprint 1

| HU | Título | Responsable | Estimación |
|----|--------|-------------|------------|
| HU01 | Agregar lugares directamente al mapa (pendiente visual) | Salomé | 13 |

### Historias comprometidas

| HU | Título | Responsable | Estimación (Story Points) |
|----|--------|-------------|------------|
| HU02 | Solicitar recomendación por chat | Jacobo | 21 |
| HU03 | Descubrir ampliando mapa | Por definir | 21 |
| HU04 | Lista de descubrimiento | Por definir | 13 |
| HU05 | Crear perfil de gustos | Salomé | 8 |
| HU09 | Eliminar nodos | Por definir | 3 |
| HU10 | Filtros de mapa | Por definir | 8 |
| HU11 | Recomendaciones exploratorias | Por definir | 8 |
| HU12 | Estadísticas de usuario | Por definir | 8 |
| HU13 | Favoritos | Por definir | 3 |

### Spikes

| ID | Título | Responsable | Estimación |
|----|--------|-------------|------------|
| SPK-02 | Integración con API de LLM | Jacobo | 8 |
| SPK-03 | Investigación DSPy y Pydantic para estructuración de prompts | Salomé y Juan José | 8 |

### Definición de Listo

Una historia de usuario se considera terminada cuando:
- [ ] El código fue mergeado a `develop` mediante Pull Request aprobado
- [ ] El PR pasó el pipeline de CI sin errores
- [ ] Los criterios de aceptación fueron verificados manualmente
- [ ] Los casos de prueba fueron ejecutados y documentados
- [ ] No hay bugs abiertos bloqueantes asociados a la HU

---


## 3. Infraestructura técnica

### SPK-02 · Integración con API de LLM

**Objetivo:** Evaluar e integrar una API de modelo de lenguaje para generar respuestas dentro del chat del sistema de recomendaciones.

#### Tareas
- [ ] Probar conexión con API
- [ ] Enviar prompts y recibir respuestas
- [ ] Diseñar estructura básica de prompts
- [ ] Evaluar costos y limitaciones

#### Criterios de aceptación
- [ ] Script funcional que consulte el modelo
- [ ] Definición de cómo se usará en el proyecto



### SPK-03 · Investigación DSPy y Pydantic para estructuración de prompts

**Objetivo:** Explorar el uso de DSPy y Pydantic como herramientas para estructurar, optimizar y validar los prompts del sistema de recomendación de Ferv, garantizando respuestas más consistentes y tipadas del LLM.

#### Tareas
- [ ] Investigar qué es DSPy y en qué casos se usa
- [ ] Investigar el rol de Pydantic en la validación de outputs de LLMs
- [ ] Evaluar si aplica al flujo actual de Ferv
- [ ] Probar un ejemplo simple de prompt estructurado con estas herramientas

#### Criterios de aceptación
- [ ] Documento con conclusiones sobre si adoptar o no estas herramientas
- [ ] Ejemplo funcional o justificación de descarte

---

## 4. Caso de Negocio — Segunda versión

### 4.1 Finanzas

#### Presupuesto Pre-Operación

Estimación del costo total para desarrollar y llevar el producto al mercado.

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal COP | Subtotal USD |
|-------|--------|---------------|----------|-------------|-------------|
| **Personal** | | | | | |
| Desarrollador (hora) | Hora | $22.000 COP / $5.5 USD | 212 hrs | $5.104.000 | $1.276 |
| Product Owner (hora) | Hora | $150.000 COP / $37.5 USD | 5 hrs | $750.000 | $187.5 |
| Diseñador UX/UI (hora) | Hora | $22.000 COP / $5.5 USD | 20 hrs | $440.000 | $110 |
| **Equipos** | | | | | |
| Computadores (ya disponibles) | Unidad | $0 | 3 | $0 | $0 |
| **Licencias y activos digitales** | | | | | |
| API LLM (Gemini/OpenAI) | Mes | $200.000 COP / $50 USD | 3 meses | $600.000 | $150 |
| **Infraestructura cloud** | | | | | |
| Servidor AWS EC2 | Mes | $49.000 COP / $12.26 USD | 3 meses | $147.000 | $36.78 |
| Base de datos RDS MySQL | Mes | $368.000 COP / $91.98 USD | 3 meses | $1.104.000 | $275.94 |
| Almacenamiento S3 | Mes | $1.600 COP / $0.41 USD | 3 meses | $4.800 | $1.23 |
| Base de datos vectorial (Pinecone) | Mes | $100.000 COP / $25 USD | 3 meses | $300.000 | $75 |
| **Pruebas con usuarios** | | | | | |
| Refrigerios sesiones de prueba | Sesión | $200.000 COP / $50 USD | 2 sesiones | $400.000 | $100 |
| **Registro de propiedad intelectual** | | | | | |
| Registro de marca | Global | $1.500.000 COP / $375 USD | 1 | $1.500.000 | $375 |
| **Publicidad** | | | | | |
| Marketing inicial (redes, lanzamiento) | Global | $500.000 COP / $125 USD | 1 | $500.000 | $125 |
| **TOTAL** | | | | **$10.849.800 COP** | **$2.712 USD** |

> 📌 Referencia para costos de infraestructura: [[AWS Pricing Calculator](https://calculator.aws/#/)](https://calculator.aws/#/)

#### Presupuesto de Operación

##### Costos Fijos (mensuales)


| Rubro | Valor mensual COP | Valor mensual USD |
|-------|------------------|------------------|
| Servidor AWS EC2 (t3.small) | ~$49.000 | ~$12.26 |
| Base de datos RDS MySQL (db.t3.small) | ~$368.000 | ~$91.98 |
| Almacenamiento S3 | ~$1.600 | ~$0.41 |
| API LLM (Gemini/OpenAI cuota mínima) | ~$200.000 | ~$50 |
| Base de datos vectorial (Pinecone) | ~$100.000 | ~$25 |
| Dominio web | ~$12.000 | ~$3 |
| **Total costos fijos** | **~$730.600** | **~$182.65** |


##### Costos Variables (por usuario o transacción)


| Rubro | Valor por usuario/mes COP | Valor por usuario/mes USD |
|-------|--------------------------|--------------------------|
| Tokens LLM por sesión de chat (~500 tokens promedio) | ~$80 COP | ~$0.02 |
| Almacenamiento adicional por usuario (vectores + perfil) | ~$20 COP | ~$0.005 |
| **Total costos variables** | **~$100 COP/usuario** | **~$0.025/usuario** |


#### Proyecciones Financieras

| Mes | Usuarios activos | Ingresos COP | Ingresos USD | Costos COP | Costos USD | Flujo de caja COP | Flujo de caja USD |
|-----|-----------------|-------------|-------------|-----------|-----------|------------------|------------------|
| 1 | 50 | $0 | $0 | ~$735.000 | ~$183.75 | -$735.000 | -$183.75 |
| 2 | 150 | $0 | $0 | ~$745.000 | ~$186.25 | -$745.000 | -$186.25 |
| 3 | 300 | $0 | $0 | ~$760.000 | ~$190 | -$760.000 | -$190 |
| 6 | 800 | ~$1.200.000 | ~$300 | ~$810.000 | ~$202.50 | +$390.000 | +$97.50 |
| 12 | 2.000 | ~$3.000.000 | ~$750 | ~$930.000 | ~$232.50 | +$2.070.000 | +$517.50 |

**Burn rate:** ~$745.000 COP/mes (~$186 USD) durante los primeros 3 meses
**Runway:** Con $10.849.800 COP del presupuesto inicial → ~14 meses de operación


#### Necesidades de financiamiento

[Por definir — identificar si se requiere inversión externa, préstamos o se opera con recursos propios del equipo]

---

### 4.2 Riesgos

#### Inventario de Riesgos

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R01 | Cold start del sistema de recomendación | Sin datos previos del usuario, las recomendaciones iniciales son genéricas y poco personalizadas, lo que puede generar una mala primera impresión. |
| R02 | Resistencia del usuario a la complejidad de la app | Los usuarios pueden percibir la plataforma como compleja si el onboarding no es suficientemente guiado, resultando en abandono temprano. |
| R03 | Delimitación incorrecta de la IA | El LLM puede generar recomendaciones fuera del contexto de Ferv o respuestas inapropiadas si los prompts no están bien acotados. |
| R04 | Cambio drástico en las dependencias de software | Actualizaciones incompatibles en librerías clave (LLM API, pgvector, sentence-transformers, D3.js) pueden romper funcionalidades críticas. |
| R05 | Cambio mayor en la interfaz | Rediseños significativos de la UI en etapas avanzadas implican alto costo de re-implementación y re-pruebas. |
| R06 | Aumento drástico en costos de APIs externas | Cambios en los modelos de precios de Gemini u otras APIs pueden hacer inviable el modelo de costos actual. |
| R07 | Falta de datos de lugares suficientes | Un dataset insuficiente o de baja calidad limita la capacidad del sistema de recomendación para generar sugerencias relevantes. |
| R08 | Resultados irrelevantes del motor RAG | Los embeddings mal calibrados retornan lugares poco relacionados con la consulta del usuario, degradando la experiencia de recomendación. |
| R09 | Latencia alta en consultas con pgvector | Las búsquedas por similitud semántica presentan tiempos de respuesta inaceptables a medida que crece el volumen de datos. |
| R10 | Incumplimiento de normativa de privacidad | El almacenamiento de preferencias y ubicación de usuarios puede incumplir la Ley 1581 de Colombia (habeas data y protección de datos personales). |
| R11 | Abandono del equipo | La salida de un integrante durante el desarrollo afecta el ritmo y la continuidad del proyecto, dado que el equipo es de solo 3 personas. |
| R12 | Baja adopción inicial | Los usuarios no completan el onboarding o no regresan tras la primera sesión si las recomendaciones iniciales no son suficientemente relevantes. |
| R13 | Falla o cambio en la API de Gemini | Cambios en la disponibilidad o en los modelos de Gemini 1.5 Flash pueden interrumpir la generación de conexiones (edges) del grafo de recomendación. |

---

#### Matriz de Probabilidad e Impacto

|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|--|-------------|---------|---------|---------|-------------|
| **Seguro** | | | | | |
| **Muy probable** | | | R04 | R05, R08 | |
| **Posible** | | R06, R13 | R02, R09 | R07, R12 | |
| **Poco probable** | | | R03, R11 | R01, R10 | |
| **Raro** | | | | | |

---

#### Matriz RACI — Gestión de Riesgos

| Actividad | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|-----------|-------------------|------------------|---------------|------------|
| 1. Identificar riesgos | A | R | C | I |
| 2. Analizar probabilidad e impacto | A | C | R | I |
| 3. Definir estrategias de mitigación | A | C | R | I |
| 4. Monitorear riesgos en cada sprint | I | R | C | I |
| 5. Ejecutar estrategias de mitigación | A | R | R | I |

---

#### Estrategias de Mitigación

| Código | Riesgo | Estrategia |
|--------|--------|-----------|
| R01 | Cold start | Implementar onboarding con cuestionario de gustos (HU05) para recopilar preferencias antes de la primera recomendación. Usar las preferencias declaradas como filtro inicial del RAG hasta acumular historial. |
| R02 | Resistencia a la complejidad | Diseñar un flujo de onboarding guiado y progresivo. Validar con pruebas de usabilidad en Sprint 3 (ver Protocolo). |
| R03 | Delimitación de la IA | Definir prompts con restricciones explícitas de dominio. Investigar DSPy y Pydantic (SPK-03) para estructurar y validar outputs del LLM. |
| R04 | Dependencias de software | Usar versionado explícito en `requirements.txt`. Ejecutar pruebas automáticas en cada PR para detectar incompatibilidades temprano. |
| R05 | Cambio mayor en interfaz | Establecer un sistema de diseño desde el Sprint 1 y validar con usuarios antes de implementar cambios grandes. |
| R06 | Costos de APIs | Monitorear consumo mensual. Evaluar alternativas open source o modelos locales si los costos escalan. |
| R07 | Datos insuficientes | Diversificar fuentes de datos (scripts de recolección, APIs públicas). Priorizar calidad editorial sobre cantidad en el dataset inicial. |
| R08 | RAG irrelevante | Evaluar la calidad de los embeddings con consultas de prueba representativas. Considerar fine-tuning del modelo de embeddings o cambio de modelo si los resultados son consistentemente pobres. |
| R09 | Latencia en pgvector | Crear índice IVFFLAT o HNSW en la columna de embeddings. Limitar `top_k` por defecto y paginar resultados si el dataset crece. |
| R10 | Normativa de privacidad | Incluir política de privacidad en el onboarding. Solicitar consentimiento explícito antes de almacenar preferencias. Consultar la Ley 1581 y el Decreto 1377 de Colombia. |
| R11 | Abandono del equipo | Mantener documentación técnica actualizada en la wiki. Distribuir el conocimiento entre los integrantes mediante revisiones cruzadas de código (pull requests). |
| R12 | Baja adopción inicial | Priorizar la relevancia de las primeras recomendaciones usando las preferencias del onboarding (HU05). Medir tasa de retorno como métrica de éxito desde el Sprint 3. |
| R13 | Falla en API de Gemini | Implementar manejo de errores con fallback: si Gemini falla, retornar el grafo sin edges en lugar de un error 500. Monitorear el estado de la API. |

---

## 5. Calidad del Software

### Casos de prueba

| ID | Criterio asociado | Precondición | Resultado esperado | Estado |
|----|-------------------|--------------|--------------------|--------|
| [CP-HU01-01](#https://github.com/JBaronOsorio/Ferv/issues/61) | Agregar lugar exitosamente | Usuario autenticado, lugar existe en BD | Nodo nuevo aparece en el mapa y se guarda en BD | Pendiente |
| [CP-HU01-02](#https://github.com/JBaronOsorio/Ferv/issues/6) | Búsqueda sin resultados | Usuario autenticado | Mensaje de notificación, no se genera nodo | Pendiente |
| [CP-HU01-03](#https://github.com/JBaronOsorio/Ferv/issues/63) | Lugar duplicado en mapa | Lugar ya existe como UserNode del usuario | Notificación de duplicado, no se crea registro nuevo | Pendiente |
| [CP-HU02-01](#https://github.com/JBaronOsorio/Ferv/issues/64) | Recomendación exitosa por chat | Usuario con perfil configurado, IA disponible | Lista de lugares relevantes con opción de agregar | Pendiente |
| [CP-HU02-02](#https://github.com/JBaronOsorio/Ferv/issues/65) | Mensaje vacío o muy corto | Usuario autenticado | Solicitud de más información, no se llama a la IA | Pendiente |
| [CP-HU02-03](#https://github.com/JBaronOsorio/Ferv/issues/66) | Servicio de IA no disponible | Gemini simulado como caído | Mensaje de error amigable y opción de reintentar | Pendiente |
| [CP-HU03-01](#https://github.com/JBaronOsorio/Ferv/issues/67) | Explorar sugerencias desde un nodo | Usuario con al menos un nodo en el mapa | Lista de lugares relacionados con opción de agregar | Pendiente |
| [CP-HU03-02](#https://github.com/JBaronOsorio/Ferv/issues/68) | Nodo no agregado al mapa e intentar explorar | Usuario intenta explorar nodo de recomendación | Mensaje indicando que se debe agregar el lugar primero | Pendiente |
| [CP-HU04-01](#https://github.com/JBaronOsorio/Ferv/issues/69) | Agregar lugar a lista exitosamente | Usuario autenticado, lugar existe en BD | Lugar aparece en lista con estado "pendiente" | Pendiente |
| [CP-HU04-02](#https://github.com/JBaronOsorio/Ferv/issues/70) | Marcar lugar como visitado | Lugar en lista con estado "pendiente" | Estado cambia a "visitado" y se persiste en BD | Pendiente |
| [CP-HU04-03](#https://github.com/JBaronOsorio/Ferv/issues/71) | Lugar duplicado en lista | Lugar ya existe en la lista del usuario | Notificación de duplicado, no se crea registro nuevo | Pendiente |
| [CP-HU05-01](#https://github.com/JBaronOsorio/Ferv/issues/72) | Configurar perfil exitosamente | Usuario con profile_completed = False | Preferencias guardadas, profile_completed = True | Completado |
| [CP-HU05-02](#https://github.com/JBaronOsorio/Ferv/issues/73) | Guardar perfil sin preferencias | Usuario con profile_completed = False | Advertencia de validación, perfil no se guarda vacío | Completado con BUG |
| [CP-HU05-03](#https://github.com/JBaronOsorio/Ferv/issues/74) | Editar perfil existente | Usuario con profile_completed = True | Preferencias actualizadas correctamente en BD | Completado |
| [CP-HU09-01](#https://github.com/JBaronOsorio/Ferv/issues/75) | Eliminar nodo exitosamente | Usuario con al menos un nodo en el mapa | Nodo y edges eliminados de BD y del mapa visual | Pendiente |
| [CP-HU09-02](#https://github.com/JBaronOsorio/Ferv/issues/76) | Cancelar eliminación | Usuario con al menos un nodo en el mapa | Nodo permanece sin cambios, no se llama al backend | Pendiente |
| [CP-HU10-01](#https://github.com/JBaronOsorio/Ferv/issues/77) | Aplicar filtro por categoría | Usuario con nodos de distintas categorías | Solo los nodos que coinciden con el filtro son visibles | Pendiente |
| [CP-HU10-02](#https://github.com/JBaronOsorio/Ferv/issues/78) | Combinación de filtros sin resultados | Ningún nodo coincide con el filtro aplicado | Mensaje informativo y sugerencia de ajustar filtros | Pendiente |



---

### Reporte de errores

Los bugs encontrados durante la ejecución de pruebas se registran como issues en el Project Board con la etiqueta `bug`, asociados a la HU y al caso de prueba correspondiente.

| ID Bug | Caso de prueba | Descripción | Severidad | Estado |
|--------|---------------|-------------|-----------|--------|
| BUG-04-HU05 | HU05 | Guarda usuario con campos de preferencia vacios | Baja | Pendiente |
| BUG-05-HU01 | HU01 | Al intentar agregar un lugar al mapa, el sistema presenta un error interno del servidor (HTTP 500) al momento de confirmar la acción | Media | En progreso |


---

## 6. Pruebas Automáticas de Software

### Estrategia de pruebas

| Funcionalidad | Tipo de prueba | Justificación |
|--------------|----------------|---------------|
| HU05 — Perfil de gustos (happy path) | Unitaria | Verifica que el modelo FervUser guarda correctamente las preferencias sin depender de otros componentes |
| HU05 — Perfil de gustos (flujo alternativo) | Unitaria | Verifica que el sistema rechaza un perfil sin preferencias seleccionadas |
| HU09 — Eliminar nodo (happy path) | Unitaria | Verifica que el endpoint elimina el UserNode correcto y no afecta otros nodos del usuario |
| HU09 — Eliminar nodo (flujo alternativo) | Unitaria | Verifica que un nodo inexistente retorna 404 sin romper el estado del mapa |
| HU02 — Chat de recomendación (happy path) | Integración | Verifica el flujo completo desde la consulta hasta la respuesta del RAG con Gemini |
| HU02 — Chat de recomendación (flujo alternativo) | Integración | Verifica que el sistema responde correctamente cuando Gemini no está disponible |
| Flujo completo: registro → perfil → agregar lugar → recomendación | E2E | Verifica que el flujo principal del usuario funciona de extremo a extremo sin interrupciones |


**Evidencia:**

<img width="1350" height="691" alt="imagen" src="https://github.com/user-attachments/assets/71d873dd-5157-4fea-ba74-4f3259b50826" />



> Todas las funcionalidades entregadas tienen al menos dos pruebas automáticas: una para el happy path y otra para un flujo alternativo.

---

## 7. Protocolo de Pruebas de Usabilidad

### Nombre del proyecto
Ferv — Plataforma web de descubrimiento urbano personalizado

### Objetivo principal
Evaluar la usabilidad de la aplicación web Ferv para garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales, validando que el flujo de descubrimiento y recomendación de lugares sea intuitivo y alineado con las expectativas de los usuarios objetivo.

---

### Logística de la prueba

**Lugar:** Universidad EAFIT — sala de cómputo o sala de reuniones disponible para el equipo  
**Fecha:** Primera semana de mayo de 2026 (antes del cierre del Sprint 3 el 12 de mayo)  
**Duración estimada:** 45 minutos por sesión (5 minutos de contextualización, 25 minutos de tareas, 10 minutos de cuestionario SUS, 5 minutos de preguntas abiertas finales)

**Personas:**
- 1 moderador: guía la prueba, proporciona instrucciones y toma notas
- 1 observador: registra métricas y comportamientos del usuario
- 10 usuarios de prueba: perfiles del círculo social y académico del equipo (amigos, familiares, conocidos y potencialmente un profesor)

**Equipos:**
- 1 computador con la aplicación desplegada y acceso a internet
- Cronómetro (puede ser el del celular)
- OBS Studio para grabación de pantalla y audio (gratuito, sin límite de tiempo)
- Hoja de registro de observaciones por sesión

---

### Flujo de actividades de una sesión

1. Adecuación del equipo para la prueba
2. Contextualización del usuario: explicación del propósito del estudio e instrucciones generales
3. Firma del consentimiento informado
4. Ejecución de la sesión (realización de tareas y preguntas)
5. Aplicación del cuestionario SUS
6. Agradecimiento al usuario por su participación

---

### Muestra

- 2 usuarios del perfil **Descubridor Urbano Social** (22–32 años, vida social activa, interés en restaurantes, bares y planes en la ciudad)
- 2 usuarios del perfil **Explorador Familiar Activo** (30–45 años, busca planes en familia o grupos, valora recomendaciones curadas)
- 1 usuario con perfil técnico (profesor o conocido del área, puede detectar problemas de flujo más técnicos)

---

### Hipótesis, tareas y preguntas

---

#### Hipótesis #1 — Onboarding y creación de perfil de gustos

Si el flujo de creación de perfil de gustos es claro e intuitivo, los usuarios podrán completarlo sin asistencia externa y en menos de 3 minutos, estableciendo una base para recomendaciones personalizadas desde el primer uso.

**Preguntas previas**
1. ¿Cómo describes tus gustos cuando buscas un lugar para salir?
2. ¿Qué información esperarías que te pidiera una app para recomendarte lugares?

**Tarea #1**  
*Escenario:* Acabas de entrar a Ferv por primera vez. La app te pide que configures tu perfil de gustos antes de empezar a explorar.  
*Instrucción:* Completa la configuración de tu perfil de gustos con tu información real.

**Preguntas posteriores**
1. ¿Encontraste las opciones claras y representativas de tus gustos?
2. ¿Hubo algún paso que te generó confusión o que sentiste innecesario?

**Criterios de evaluación**
- 6 de 8 usuarios completan el perfil sin asistencia
- 6 de 8 usuarios lo completan en menos de 3 minutos

---

#### Hipótesis #2 — Agregar lugares al mapa

Si el flujo para agregar un lugar al mapa personal es directo y visible, los usuarios podrán completarlo sin errores en menos de 1 minuto.

**Preguntas previas**
1. ¿Tienes lugares favoritos en la ciudad que visites con frecuencia?

**Tarea #2**  
*Escenario:* Quieres agregar uno de tus lugares favoritos de Medellín a tu mapa personal en Ferv.  
*Instrucción:* Agrega el lugar "Pergamino Café" a tu mapa personal.

**Preguntas posteriores**
1. ¿Fue fácil encontrar cómo agregar el lugar?
2. ¿El mapa refleja lo que esperabas ver después de agregar el lugar?

**Criterios de evaluación**
- 6 de 8 usuarios completan la tarea sin asistencia
- 6 de 8 usuarios la completan en menos de 60 segundos

---

#### Hipótesis #3 — Solicitar recomendación por chat

Si el chat de recomendaciones es accesible y las respuestas son relevantes, los usuarios podrán obtener una sugerencia útil en menos de 2 minutos y sin errores de navegación.

**Preguntas previas**
1. ¿Has usado alguna vez un chat o asistente para buscar lugares o recomendaciones?
2. ¿Qué esperarías recibir si le dices a una app "quiero un lugar tranquilo para trabajar con café"?

**Tarea #3**  
*Escenario:* Tienes un plan para esta tarde y no sabes a dónde ir.  
*Instrucción:* Usa el chat de Ferv para pedirle una recomendación de lugar para pasar la tarde con amigos.

**Preguntas posteriores**
1. ¿La recomendación que recibiste te pareció útil y relevante?
2. ¿Sentiste que el chat entendió lo que buscabas?

**Criterios de evaluación**
- 6 de 8 usuarios obtienen una recomendación sin abandonar el flujo
- 6 de 8 usuarios califican la recomendación como relevante (pregunta directa post-tarea)

---

#### Hipótesis #4 — Percepción de los elementos clave de navegación

Si los botones y accesos principales (agregar lugar, abrir chat, ver mapa) tienen una jerarquía visual clara, los usuarios los identificarán sin necesidad de exploración extensa, reduciéndose los errores de navegación.

**Preguntas previas**
1. Cuando entras a una app nueva, ¿qué es lo primero que haces para orientarte?
2. ¿Qué esperas encontrar en la pantalla principal de una app de recomendación de lugares?

**Tarea #4**  
*Escenario:* Acabas de entrar al mapa de Ferv por primera vez.  
*Instrucción:* Sin que te expliquemos nada, explora la pantalla principal e identifica en voz alta qué crees que hace cada botón o sección que ves.

**Preguntas posteriores**
1. ¿Hubo algún elemento cuya función no fue evidente a primera vista?
2. ¿Faltó algo que esperabas encontrar en la pantalla principal?

**Criterios de evaluación**
- 6 de 8 usuarios acceden a las funciones principales sin hacer clic en elementos incorrectos
- 6 de 8 usuarios identifican el botón de agregar lugar y el acceso al chat dentro de los primeros 5 elementos con los que interactúan
- El tiempo promedio para identificar los tres accesos principales (mapa, chat, agregar) es menor a 60 segundos

---

#### Hipótesis #5 — Satisfacción general con la experiencia

Si la usabilidad general de Ferv es adecuada, los usuarios reportarán una experiencia sin incomodidades mayores, obteniendo un puntaje SUS ≥ 68.

**Criterios de evaluación**
- El puntaje promedio del cuestionario SUS es ≥ 68
- Ningún usuario individual obtiene un puntaje SUS menor a 50

---

### Cuestionario SUS (System Usability Scale)

Aplicado al finalizar la sesión. Los participantes califican cada afirmación en una escala de 1 (Totalmente en desacuerdo) a 5 (Totalmente de acuerdo):

1. Me gustaría usar esta aplicación con frecuencia.
2. Encontré la aplicación innecesariamente compleja. *(Inversa)*
3. Consideré que la aplicación era fácil de usar.
4. Necesité ayuda de alguien para usar la aplicación. *(Inversa)*
5. Las funciones de la aplicación estaban bien integradas.
6. Me pareció que la aplicación tenía demasiada inconsistencia. *(Inversa)*
7. Aprendí a usar la aplicación rápidamente.
8. Encontré la aplicación engorrosa de usar. *(Inversa)*
9. Me sentí seguro usando la aplicación.
10. Necesité aprender muchas cosas nuevas antes de poder usar la aplicación. *(Inversa)*

> Un puntaje SUS ≥ 68 indica una experiencia de usabilidad aceptable. El puntaje máximo es 100. experiencia positiva.