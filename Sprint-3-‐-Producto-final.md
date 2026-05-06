

**Equipo 6:** Jacobo Giraldo · Juan José Barón · Salomé Serna  
**Product Owner:** Juan David Martínez  
**Fecha de inicio:** 22/04/2026  
**Fecha de cierre:** 12/05/2026

---

## Tabla de contenidos

1. [[Sprint Goal](https://github.com/JBaronOsorio/Ferv/wiki/_new#1-sprint-goal)](#1-sprint-goal)
2. [[Sprint Planning](https://github.com/JBaronOsorio/Ferv/wiki/_new#2-sprint-planning)](#2-sprint-planning)
3. [[Infraestructura técnica](https://github.com/JBaronOsorio/Ferv/wiki/_new#3-infraestructura-t%C3%A9cnica)](#3-infraestructura-técnica)
4. [[Caso de Negocio — Tercera versión](https://github.com/JBaronOsorio/Ferv/wiki/_new#4-caso-de-negocio--tercera-versi%C3%B3n)](#4-caso-de-negocio--tercera-versión)
5. [[Calidad del Software](https://github.com/JBaronOsorio/Ferv/wiki/_new#5-calidad-del-software)](#5-calidad-del-software)
6. [[Pruebas Automáticas de Software](https://github.com/JBaronOsorio/Ferv/wiki/_new#6-pruebas-autom%C3%A1ticas-de-software)](#6-pruebas-automáticas-de-software)
7. [[Protocolo de Pruebas de Usabilidad](https://github.com/JBaronOsorio/Ferv/wiki/_new#7-protocolo-de-pruebas-de-usabilidad)](#7-protocolo-de-pruebas-de-usabilidad)
8. [[Resultados de Pruebas de Usabilidad](https://github.com/JBaronOsorio/Ferv/wiki/_new#8-resultados-de-pruebas-de-usabilidad)](#8-resultados-de-pruebas-de-usabilidad)

---

## 1. Sprint Goal

Al finalizar el Sprint 3, un usuario puede visualizar su mapa de nodos, agregar lugares directamente en él, solicitar recomendaciones por chat, descubrir lugares ampliando el mapa, gestionar una lista de descubrimiento, configurar y editar su perfil de gustos, eliminar nodos no deseados y marcar lugares como favoritos.

| Campo | Valor |
|-------|-------|
| Duración | 3 semanas |
| Equipo | Jacobo Giraldo, Juan José Barón, Salomé Serna |
| Product Owner | Juan David Martínez |
| Fecha de inicio | 22/04/2026 |
| Fecha de cierre | 12/05/2026 |

---

## 2. Sprint Planning

### Deuda técnica del Sprint 2

| HU | Título | Responsable | Estimación |
|----|--------|-------------|------------|
| HU02 | Solicitar recomendación por chat | Jacobo | [SP] |
| HU03 | Descubrir ampliando mapa | Jacobo | [SP] |
| HU11 | Recomendaciones exploratorias | Jacobo / Juan José | [SP] |

### Historias comprometidas Sprint 3

| HU | Título | Responsable | Estimación (SP) |
|----|--------|-------------|-----------------|
| HU08 | Exportar mapa | [Responsable] | [SP] |
| HU12 | Estadísticas de usuario | [Responsable] | [SP] |
| HU13 | Favoritos | Salomé | [SP] |


### Definición de Listo

Una historia de usuario se considera terminada cuando:

- [ ] El código fue mergeado a `develop` mediante Pull Request aprobado
- [ ] El PR pasó el pipeline de CI sin errores
- [ ] Los criterios de aceptación fueron verificados manualmente
- [ ] Los casos de prueba fueron ejecutados y documentados
- [ ] No hay bugs abiertos bloqueantes asociados a la HU

---

## 3. Infraestructura técnica

[Descripción de la infraestructura técnica del Sprint 3]

### Pipeline de CI/CD

[Descripción del pipeline y evidencia de ejecución]

### Entornos

[Descripción de entornos: desarrollo, staging, producción]

---

## 4. Caso de Negocio — Tercera versión

### 4.1 Finanzas

#### Presupuesto Pre-Operación

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal COP | Subtotal USD |
|-------|--------|----------------|----------|-------------|-------------|
| **Personal** | | | | | |
| Desarrollador (hora) | Hora | $22.000 / $5.5 USD | 212 hrs | $5.104.000 | $1.276 |
| Product Owner (hora) | Hora | $150.000 / $37.5 USD | 5 hrs | $750.000 | $187.5 |
| Diseñador UX/UI (hora) | Hora | $22.000 / $5.5 USD | 20 hrs | $440.000 | $110 |
| **Licencias y activos digitales** | | | | | |
| API LLM (Gemini) | Mes | $200.000 / $50 USD | 3 meses | $600.000 | $150 |
| **Infraestructura cloud** | | | | | |
| Servidor AWS EC2 | Mes | $49.000 / $12.26 USD | 3 meses | $147.000 | $36.78 |
| Base de datos RDS MySQL | Mes | $368.000 / $91.98 USD | 3 meses | $1.104.000 | $275.94 |
| Almacenamiento S3 | Mes | $1.600 / $0.41 USD | 3 meses | $4.800 | $1.23 |
| BD vectorial (Pinecone) | Mes | $100.000 / $25 USD | 3 meses | $300.000 | $75 |
| **Pruebas con usuarios** | | | | | |
| Refrigerios sesiones de prueba | Sesión | $50.000 / $15 USD | 2 sesiones | $100.000 | $100 |
| **Registro de propiedad intelectual** | | | | | |
| Registro de marca | Global | $1.500.000 / $375 USD | 1 | $1.500.000 | $375 |
| **Publicidad** | | | | | |
| Marketing inicial | Global | $500.000 / $125 USD | 1 | $500.000 | $125 |
| **TOTAL** | | | | **$10.549.800 COP** | **$2.698 USD** |

> 📌 Referencia: [[AWS Pricing Calculator](https://calculator.aws/#/)](https://calculator.aws/#/)

#### Presupuesto de Operación

##### Costos Fijos (mensuales)

| Rubro | Valor mensual COP | Valor mensual USD |
|-------|------------------|------------------|
| Servidor AWS EC2 (t3.small) | ~$49.000 | ~$12.26 |
| Base de datos RDS MySQL (db.t3.small) | ~$368.000 | ~$91.98 |
| Almacenamiento S3 | ~$1.600 | ~$0.41 |
| API LLM (cuota mínima) | ~$200.000 | ~$50 |
| BD vectorial (Pinecone) | ~$100.000 | ~$25 |
| Dominio web | ~$12.000 | ~$3 |
| **Total costos fijos** | **~$730.600** | **~$182.65** |

##### Costos Variables (por usuario/mes)

| Rubro | Valor COP/usuario | Valor USD/usuario |
|-------|------------------|------------------|
| Tokens LLM por sesión (~500 tokens) | ~$80 | ~$0.02 |
| Almacenamiento por usuario (vectores + perfil) | ~$20 | ~$0.005 |
| **Total costos variables** | **~$100** | **~$0.025** |

#### Proyecciones Financieras

| Mes | Usuarios activos | Ingresos COP | Costos COP | Flujo de caja COP |
|-----|-----------------|-------------|-----------|------------------|
| 1 | 50 | $0 | ~$735.000 | -$735.000 |
| 2 | 150 | $0 | ~$745.000 | -$745.000 |
| 3 | 300 | $0 | ~$760.000 | -$760.000 |
| 6 | 800 | ~$1.200.000 | ~$810.000 | +$390.000 |
| 12 | 2.000 | ~$3.000.000 | ~$930.000 | +$2.070.000 |

**Burn rate:** ~$745.000 COP/mes durante los primeros 3 meses  
**Runway:** Con $10.849.800 COP del presupuesto inicial → ~14 meses de operación

#### Necesidades de financiamiento

[Por definir — identificar si se requiere inversión externa, préstamos o se opera con recursos propios]

---

### 4.2 Riesgos

#### Inventario de Riesgos

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R01 | Cold start del sistema de recomendación | Sin datos previos del usuario, las recomendaciones iniciales son genéricas y poco personalizadas. |
| R02 | Resistencia del usuario a la complejidad | Los usuarios pueden percibir la plataforma como compleja si el onboarding no es suficientemente guiado. |
| R03 | Delimitación incorrecta de la IA | El LLM puede generar recomendaciones fuera del contexto de Ferv si los prompts no están bien acotados. |
| R04 | Cambio drástico en dependencias de software | Actualizaciones incompatibles en librerías clave pueden romper funcionalidades críticas. |
| R05 | Cambio mayor en la interfaz | Rediseños significativos en etapas avanzadas implican alto costo de re-implementación. |
| R06 | Aumento drástico en costos de APIs | Cambios en los precios de Gemini u otras APIs pueden hacer inviable el modelo de costos. |
| R07 | Falta de datos de lugares suficientes | Un dataset insuficiente limita la capacidad del sistema de recomendación. |
| R08 | Resultados irrelevantes del motor RAG | Embeddings mal calibrados retornan lugares poco relacionados con la consulta del usuario. |
| R09 | Latencia alta en consultas con pgvector | Las búsquedas por similitud semántica presentan tiempos inaceptables al crecer el volumen de datos. |
| R10 | Incumplimiento de normativa de privacidad | El almacenamiento de preferencias puede incumplir la Ley 1581 de Colombia. |
| R11 | Abandono del equipo | La salida de un integrante afecta el ritmo del proyecto dado el tamaño del equipo. |
| R12 | Baja adopción inicial | Los usuarios no regresan si las recomendaciones iniciales no son suficientemente relevantes. |
| R13 | Falla o cambio en la API de Gemini | Cambios en la disponibilidad de Gemini pueden interrumpir la generación de edges del grafo. |

#### Matriz de Probabilidad e Impacto

|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|--|-------------|---------|---------|---------|-------------|
| **Muy probable** | | | R04 | R05, R08 | |
| **Posible** | | R06, R13 | R02, R09 | R07, R12 | |
| **Poco probable** | | | R03, R11 | R01, R10 | |

#### Estrategias de Mitigación

| Código | Riesgo | Estrategia |
|--------|--------|-----------|
| R01 | Cold start | Usar preferencias del onboarding (HU05) como filtro inicial del RAG hasta acumular historial. |
| R02 | Resistencia a la complejidad | Flujo de onboarding guiado y progresivo. Validar con pruebas de usabilidad en Sprint 3. |
| R03 | Delimitación de la IA | Prompts con restricciones explícitas de dominio. Usar DSPy y Pydantic para validar outputs. |
| R04 | Dependencias de software | Versionado explícito en `requirements.txt`. Pruebas automáticas en cada PR. |
| R05 | Cambio mayor en interfaz | Sistema de diseño desde Sprint 1 y validación con usuarios antes de cambios grandes. |
| R06 | Costos de APIs | Monitorear consumo mensual. Evaluar alternativas open source si los costos escalan. |
| R07 | Datos insuficientes | Diversificar fuentes de datos. Priorizar calidad editorial sobre cantidad. |
| R08 | RAG irrelevante | Evaluar calidad de embeddings con consultas de prueba. Considerar fine-tuning si los resultados son pobres. |
| R09 | Latencia en pgvector | Índice IVFFLAT o HNSW en columna de embeddings. Limitar `top_k` por defecto. |
| R10 | Normativa de privacidad | Política de privacidad en el onboarding. Consentimiento explícito. Consultar Ley 1581 y Decreto 1377. |
| R11 | Abandono del equipo | Documentación técnica actualizada en la wiki. Revisiones cruzadas de código en PRs. |
| R12 | Baja adopción inicial | Priorizar relevancia con preferencias del onboarding. Medir tasa de retorno como métrica de éxito. |
| R13 | Falla en API de Gemini | Fallback: si Gemini falla, retornar grafo sin edges en lugar de error 500. |

---

### 4.3 Modelo de negocio — Actualización

[Actualización del modelo de negocio, propuesta de valor, segmento de clientes, canales de distribución, etc.]

---

## 5. Calidad del Software

### Casos de prueba

| ID | HU | Criterio asociado | Precondición | Resultado esperado | Estado |
|----|----|--------------------|--------------|-------------------|--------|
| CP-HU01-01 | HU01 | Agregar lugar exitosamente | Usuario autenticado, lugar existe en BD | Nodo nuevo aparece en el mapa y se guarda en BD | Pendiente |
| CP-HU01-02 | HU01 | Búsqueda sin resultados | Usuario autenticado | Mensaje de notificación, no se genera nodo | Pendiente |
| CP-HU01-03 | HU01 | Lugar duplicado en mapa | Lugar ya existe como UserNode del usuario | Notificación de duplicado, no se crea registro nuevo | Pendiente |
| CP-HU02-01 | HU02 | Recomendación exitosa por chat | Usuario con perfil configurado, IA disponible | Lista de lugares relevantes con opción de agregar | Pendiente |
| CP-HU02-02 | HU02 | Mensaje vacío o muy corto | Usuario autenticado | Solicitud de más información, no se llama a la IA | Pendiente |
| CP-HU02-03 | HU02 | Servicio de IA no disponible | Gemini simulado como caído | Mensaje de error amigable y opción de reintentar | Pendiente |
| CP-HU09-01 | HU09 | Eliminar nodo exitosamente | Usuario con al menos un nodo en el mapa | Nodo y edges eliminados de BD y del mapa visual | Pendiente |
| CP-HU09-02 | HU09 | Cancelar eliminación | Usuario con al menos un nodo en el mapa | Nodo permanece sin cambios, no se llama al backend | Pendiente |
| CP-HU05-01 | HU05 | Editar perfil exitosamente | Usuario con `profile_completed = True` | Preferencias actualizadas correctamente en BD | Pendiente |
| CP-HU05-02 | HU05 | Editar perfil con campos vacíos | Usuario con `profile_completed = True` | Advertencia de validación, perfil no se guarda vacío | Pendiente |
| CP-HU13-01 | HU13 | Marcar favorito exitosamente | Usuario con al menos un nodo en el mapa | Nodo marcado como favorito, persiste en BD | Pendiente |
| CP-HU13-02 | HU13 | Desmarcar favorito | Nodo ya marcado como favorito | Nodo vuelve a estado normal, persiste en BD | Pendiente |

### Reporte de errores

Los bugs encontrados se registran como issues en el Project Board con la etiqueta `bug`.

| ID Bug | Caso de prueba | Descripción | Severidad | Estado |
|--------|---------------|-------------|-----------|--------|
| BUG-04-HU05 | HU05 | Guarda usuario con campos de preferencia vacíos | Baja | Pendiente |
| BUG-05-HU01 | HU01 | HTTP 500 al confirmar agregar un lugar al mapa | Media | En progreso |

---

## 6. Pruebas Automáticas de Software

### Estrategia de pruebas

| Funcionalidad | Tipo de prueba | Justificación |
|--------------|----------------|---------------|
| HU09 — Eliminar nodo (happy path) | Unitaria | Verifica que el endpoint elimina el UserNode correcto y no afecta otros nodos del usuario |
| HU09 — Eliminar nodo (flujo alternativo) | Unitaria | Verifica que un nodo inexistente retorna 404 sin romper el estado del mapa |
| HU05 — Editar perfil (happy path) | Unitaria | Verifica que FervUser actualiza correctamente las preferencias |
| HU05 — Editar perfil (flujo alternativo) | Unitaria | Verifica que el sistema rechaza una actualización con preferencias vacías |
| HU13 — Favoritos (happy path) | Unitaria | Verifica que `is_favorite` se persiste correctamente en el UserNode |
| HU13 — Favoritos (flujo alternativo) | Unitaria | Verifica que desmarcar favorito actualiza correctamente el estado en BD |
| HU02 — Chat de recomendación (happy path) | Integración | Verifica el flujo completo desde la consulta hasta la respuesta del RAG con Gemini |
| HU02 — Chat de recomendación (flujo alternativo) | Integración | Verifica que el sistema responde correctamente cuando Gemini no está disponible |
| Registro → perfil → agregar lugar → recomendación | E2E | Verifica que el flujo principal del usuario funciona de extremo a extremo |

### Evidencia de ejecución






> Todas las funcionalidades entregadas tienen al menos dos pruebas automáticas: una para el happy path y otra para un flujo alternativo.

---

## 7. Protocolo de Pruebas de Usabilidad

### Nombre del proyecto
Ferv — Plataforma web de descubrimiento urbano personalizado

### Objetivo principal
Evaluar la usabilidad de la aplicación web Ferv para garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales, validando que el flujo de descubrimiento y recomendación de lugares sea intuitivo y alineado con las expectativas de los usuarios objetivo.

---

### Logística de la prueba

**Lugar:** Universidad EAFIT — sala de cómputo o sala de reuniones  
**Fecha:** Primera semana de mayo de 2026 (antes del cierre del Sprint 3 el 12 de mayo)  
**Duración estimada:** 35 minutos por sesión (5 contextualización · 15 tareas · 10 cuestionario SUS · 5 preguntas abiertas)

**Personas:**
- 1 moderador: guía la prueba, proporciona instrucciones y toma notas
- 1 observador: registra métricas y comportamientos del usuario
- 10 usuarios de prueba: perfiles del círculo social y académico del equipo

**Equipos:**
- 1 computador con la aplicación desplegada y acceso a internet
- Cronómetro
- OBS Studio para grabación de pantalla y audio
- Hoja de registro de observaciones por sesión

---

### Flujo de actividades de una sesión

1. Adecuación del equipo para la prueba
2. Contextualización del usuario: explicación del propósito e instrucciones generales
3. Firma del consentimiento informado
4. Ejecución de la sesión (tareas y preguntas)
5. Aplicación del cuestionario SUS
6. Agradecimiento al usuario

---

### Muestra

- 2 usuarios — perfil **Descubridor Urbano Social** (22–32 años, vida social activa, interés en restaurantes, bares y planes en la ciudad)
- 2 usuarios — perfil **Explorador Familiar Activo** (30–45 años, busca planes en familia o grupos, valora recomendaciones curadas)
- 1 usuario con perfil técnico (profesor o conocido del área)

---

### Hipótesis, tareas y preguntas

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
- 6 de 8 usuarios califican la recomendación como relevante

---

#### Hipótesis #4 — Percepción de los elementos clave de navegación

Si los botones y accesos principales tienen una jerarquía visual clara, los usuarios los identificarán sin necesidad de exploración extensa, reduciéndose los errores de navegación.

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

> Un puntaje SUS ≥ 68 indica una experiencia de usabilidad aceptable. El puntaje máximo es 100.

---

## 8. Resultados de Pruebas de Usabilidad

### Resumen de sesiones

<!-- Llenar después de realizar las pruebas -->

| Usuario | Perfil | Tarea 1 ✓ | Tarea 2 ✓ | Tarea 3 ✓ | Tarea 4 ✓ | SUS |
|---------|--------|-----------|-----------|-----------|-----------|-----|
| U1 | [Perfil] | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [X] |
| U2 | [Perfil] | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [X] |
| U3 | [Perfil] | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [X] |
| U4 | [Perfil] | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [X] |
| U5 | [Perfil] | [Sí/No] | [Sí/No] | [Sí/No] | [Sí/No] | [X] |
| **Promedio** | — | — | — | — | — | **[X]** |

### Puntajes SUS

| Usuario | Perfil | Puntaje SUS | Observaciones |
|---------|--------|-------------|---------------|
| U1 | [Perfil] | [X] | [Observación] |
| U2 | [Perfil] | [X] | [Observación] |
| U3 | [Perfil] | [X] | [Observación] |
| U4 | [Perfil] | [X] | [Observación] |
| U5 | [Perfil] | [X] | [Observación] |
| **Promedio** | — | **[X]** | — |

### Métricas por hipótesis

| Hipótesis | Criterio | Resultado | ¿Cumplido? |
|-----------|----------|-----------|------------|
| H1 — Onboarding | 6/8 completan perfil sin asistencia | [X/8] | [Sí/No] |
| H1 — Onboarding | 6/8 completan en menos de 3 min | [X/8] | [Sí/No] |
| H2 — Agregar lugar | 6/8 completan tarea sin asistencia | [X/8] | [Sí/No] |
| H2 — Agregar lugar | 6/8 en menos de 60 seg | [X/8] | [Sí/No] |
| H3 — Chat | 6/8 obtienen recomendación sin abandonar | [X/8] | [Sí/No] |
| H3 — Chat | 6/8 califican recomendación como relevante | [X/8] | [Sí/No] |
| H4 — Navegación | 6/8 acceden sin clics incorrectos | [X/8] | [Sí/No] |
| H4 — Navegación | Tiempo promedio < 60 seg para 3 accesos | [X seg] | [Sí/No] |
| H5 — Satisfacción | SUS promedio ≥ 68 | [X] | [Sí/No] |
| H5 — Satisfacción | Ningún SUS individual < 50 | [X mín] | [Sí/No] |

### Hallazgos principales

[Descripción de los problemas de usabilidad detectados con mayor frecuencia y patrones observados]

### Recomendaciones de mejora

[Lista de ajustes sugeridos a partir de los resultados de las sesiones]

### Evidencias



