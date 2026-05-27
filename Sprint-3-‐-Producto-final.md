

**Equipo 6:** Jacobo Giraldo · Juan José Barón · Salomé Serna  
**Product Owner:** Juan David Martínez  
**Fecha de inicio:** 22/04/2026  
**Fecha de cierre:** 12/05/2026

---

## Tabla de contenidos
 
1. [Sprint Goal](#1-sprint-goal)
2. [Sprint Planning](#2-sprint-planning)
3. [Infraestructura técnica](#3-infraestructura-técnica)
4. [Caso de Negocio — Versión final](#4-caso-de-negocio--versión-final)
5. [Calidad del Software](#5-calidad-del-software)
6. [Pruebas Automáticas de Software](#6-pruebas-automáticas-de-software)
7. [Protocolo de Pruebas de Usabilidad](#7-protocolo-de-pruebas-de-usabilidad)
8. [Resultados de Pruebas de Usabilidad](#8-resultados-de-pruebas-de-usabilidad)
---
 
## 1. Sprint Goal
 
Al finalizar el Sprint 3, un usuario puede visualizar su mapa de nodos, agregar lugares directamente en él, solicitar recomendaciones por chat, descubrir lugares ampliando el mapa, gestionar una lista de descubrimiento, configurar y editar su perfil de gustos, eliminar nodos no deseados y marcar lugares como favoritos.
 
| Campo | Valor |
|-------|-------|
| Duración | 3 semanas |
| Equipo | Jacobo Giraldo, Juan José Barón, Salomé Serna |
| Product Owner | Juan David Martínez |
| Fecha de inicio | 22/04/2026 |
| Fecha de cierre | 26/05/2026 |
 
---
 
## 2. Sprint Planning
 
### Deuda técnica del Sprint 2
 
| HU | Título | Responsable | Estimación (SP) |
|----|--------|-------------|-----------------|
| HU02 | Solicitar recomendación por chat | Jacobo | 21 |
| HU03 | Descubrir ampliando mapa | Jacobo | 8 |
| HU11 | Recomendaciones exploratorias | Jacobo / Juan José | 21 |
 
### Historias comprometidas Sprint 3
 
| HU | Título | Responsable | Estimación (SP) |
|----|--------|-------------|-----------------|
| HU08 | Exportar mapa | Salomé | 13 |
| HU12 | Estadísticas de usuario | Salomé | 5 |
| HU13 | Favoritos | Salomé | 3 |
 
### Definición de Listo
 
Una historia de usuario se considera terminada cuando:
 
- [ ] El código fue mergeado a `develop` mediante Pull Request aprobado
- [ ] El PR pasó el pipeline de CI sin errores
- [ ] Los criterios de aceptación fueron verificados manualmente
- [ ] Los casos de prueba fueron ejecutados y documentados
- [ ] No hay bugs abiertos bloqueantes asociados a la HU
---
 
## 3. Infraestructura técnica
 
### Stack desplegado
 
| Capa | Tecnología |
|------|------------|
| Backend | Django 6.0.3 + Django REST Framework |
| Frontend | Django Templates + CSS vanilla + D3.js v7 |
| Base de datos | PostgreSQL 16 + pgvector |
| IA | Gemini 1.5 Flash (graph builder) + sentence-transformers (embeddings RAG) |
| Contenedores | Docker + Docker Compose |
| CI | GitHub Actions |
 
### Pipeline de CI/CD
 
El pipeline se ejecuta automáticamente en cada Pull Request hacia `develop` y `main`. Los pasos en orden son:
 
1. Instalación de dependencias (`pip install -r requirements.txt`)
2. Verificación de formato con Black
3. Análisis estático con Flake8
4. Ejecución de pruebas automáticas con pytest-django
Un PR no puede mergearse si el pipeline no está en verde.
 
```yaml
name: CI
 
on:
  pull_request:
    branches: [develop, main]
 
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Check formatting with Black
        run: black --check .
      - name: Lint with Flake8
        run: flake8 .
      - name: Run tests
        run: pytest
```
 
### Entornos
 
| Entorno | Descripción | Estado |
|---------|-------------|--------|
| Desarrollo local | Docker Compose con PostgreSQL + pgvector en puerto 65432. Variables de entorno en `.env` en la raíz del repositorio. | ✅ Activo |
| Producción (nube pública) | Despliegue en nube pública pendiente de configuración. | ⏳ Pendiente |
 
> **Nota:** La URL de producción y los detalles del proveedor cloud se actualizarán en esta sección una vez completado el despliegue.
 
---
 
## 4. Caso de Negocio — Versión final
 
Para facilitar la lectura y mantener este documento enfocado, el caso de negocio tiene su propia página dedicada con todas las secciones: descripción del negocio, análisis de mercado, finanzas, gestión de riesgos y modelo de negocio.
 
[Ver Caso de Negocio →](https://github.com/JBaronOsorio/Ferv/wiki/Caso-de-negocio)
 
---
 
## 5. Calidad del Software
 
### Casos de prueba
 
| ID | HU | Criterio asociado | Precondición | Resultado esperado | Estado |
|----|----|-------------------|--------------|-------------------|--------|
| CP-HU01-01 | HU01 | Agregar lugar exitosamente | Usuario autenticado, lugar existe en BD | Nodo nuevo aparece en el mapa y se guarda en BD | ✅ Realizado |
| CP-HU01-02 | HU01 | Búsqueda sin resultados | Usuario autenticado | Mensaje de notificación, no se genera nodo | ✅ Realizado |
| CP-HU01-03 | HU01 | Lugar duplicado en mapa | Lugar ya existe como UserNode del usuario | Notificación de duplicado, no se crea registro nuevo | ✅ Realizado |
| CP-HU02-01 | HU02 | Recomendación exitosa por chat | Usuario con perfil configurado, IA disponible | Lista de lugares relevantes con opción de agregar | ✅ Realizado |
| CP-HU02-02 | HU02 | Mensaje vacío o muy corto | Usuario autenticado | Solicitud de más información, no se llama a la IA | ✅ Realizado |
| CP-HU02-03 | HU02 | Servicio de IA no disponible | Gemini simulado como caído | Mensaje de error amigable y opción de reintentar | ✅ Realizado |
| CP-HU09-01 | HU09 | Eliminar nodo exitosamente | Usuario con al menos un nodo en el mapa | Nodo y edges eliminados de BD y del mapa visual | ✅ Realizado |
| CP-HU09-02 | HU09 | Cancelar eliminación | Usuario con al menos un nodo en el mapa | Nodo permanece sin cambios, no se llama al backend | ✅ Realizado |
| CP-HU05-01 | HU05 | Editar perfil exitosamente | Usuario con `profile_completed = True` | Preferencias actualizadas correctamente en BD | ✅ Realizado |
| CP-HU05-02 | HU05 | Editar perfil con campos vacíos | Usuario con `profile_completed = True` | Advertencia de validación, perfil no se guarda vacío | ✅ Realizado |
| CP-HU13-01 | HU13 | Marcar favorito exitosamente | Usuario con al menos un nodo en el mapa | Nodo marcado como favorito, persiste en BD | ✅ Realizado |
| CP-HU13-02 | HU13 | Desmarcar favorito | Nodo ya marcado como favorito | Nodo vuelve a estado normal, persiste en BD | ✅ Realizado |
 
### Reporte de errores
 
Los bugs encontrados se registran como issues en el Project Board con la etiqueta `bug`.
 
| ID Bug | HU | Descripción | Severidad | Estado |
|--------|----|-------------|-----------|--------|
| BUG-04-HU05 | HU05 | Guarda usuario con campos de preferencia vacíos | Baja | ⏳ En progreso |
| BUG-05-HU01 | HU01 | HTTP 500 al confirmar agregar un lugar al mapa | Media | ✅ Resuelto |
 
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
 
> 📌 Agregar captura de pantalla del output de pytest con todas las pruebas en verde.
 
> Todas las funcionalidades entregadas tienen al menos dos pruebas automáticas: una para el happy path y otra para un flujo alternativo.
 
---
 
## 7. Protocolo de Pruebas de Usabilidad
 
### Objetivo principal
 
Evaluar la usabilidad de la aplicación web Ferv para garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales, validando que el flujo de descubrimiento y recomendación de lugares sea intuitivo y alineado con las expectativas de los usuarios objetivo.
 
### Logística de la prueba
 
| Campo | Detalle |
|-------|---------|
| Lugar | Universidad EAFIT — sala de cómputo o sala de reuniones |
| Fecha | Última semana de mayo de 2026 |
| Duración por sesión | 35 minutos (5 contextualización · 15 tareas · 10 cuestionario SUS · 5 preguntas abiertas) |
 
**Roles:**
- 1 moderador — guía la prueba, proporciona instrucciones y toma notas
- 1 observador — registra métricas y comportamientos del usuario
**Muestra de usuarios:**
- 2 usuarios — perfil **Descubridor Urbano Social** (22–32 años, vida social activa, interés en restaurantes, bares y planes en la ciudad)
- 2 usuarios — perfil **Explorador Familiar Activo** (30–45 años, busca planes en familia o grupos, valora recomendaciones curadas)
- 1 usuario con perfil técnico (profesor o conocido del área)
**Equipos:**
- 1 computador con la aplicación desplegada y acceso a internet
- Cronómetro
- OBS Studio para grabación de pantalla y audio
- Hoja de registro de observaciones por sesión
### Flujo de una sesión
 
1. Adecuación del equipo para la prueba
2. Contextualización: explicación del propósito e instrucciones generales
3. Firma del consentimiento informado
4. Ejecución de tareas
5. Aplicación del cuestionario SUS
6. Preguntas abiertas finales y agradecimiento
### Hipótesis y tareas
 
#### H1 — Onboarding y perfil de gustos
 
Si el flujo de creación de perfil es claro e intuitivo, los usuarios podrán completarlo sin asistencia en menos de 3 minutos.
 
**Tarea:** Completa la configuración de tu perfil de gustos con tu información real.
 
**Criterios:**
- 6 de 8 usuarios completan el perfil sin asistencia
- 6 de 8 usuarios lo completan en menos de 3 minutos
#### H2 — Agregar lugares al mapa
 
Si el flujo para agregar un lugar es directo y visible, los usuarios podrán completarlo sin errores en menos de 1 minuto.
 
**Tarea:** Agrega el lugar "Pergamino Café" a tu mapa personal.
 
**Criterios:**
- 6 de 8 usuarios completan la tarea sin asistencia
- 6 de 8 usuarios la completan en menos de 60 segundos
#### H3 — Solicitar recomendación por chat
 
Si el chat es accesible y las respuestas son relevantes, los usuarios obtendrán una sugerencia útil en menos de 2 minutos sin errores de navegación.
 
**Tarea:** Usa el chat de Ferv para pedir una recomendación de lugar para pasar la tarde con amigos.
 
**Criterios:**
- 6 de 8 usuarios obtienen una recomendación sin abandonar el flujo
- 6 de 8 usuarios califican la recomendación como relevante
#### H4 — Percepción de navegación
 
Si los accesos principales tienen jerarquía visual clara, los usuarios los identificarán sin exploración extensa.
 
**Tarea:** Explora la pantalla principal e identifica en voz alta qué hace cada botón o sección.
 
**Criterios:**
- 6 de 8 usuarios acceden a las funciones principales sin clics incorrectos
- Tiempo promedio para identificar los 3 accesos principales menor a 60 segundos
#### H5 — Satisfacción general
 
Si la usabilidad general es adecuada, el puntaje SUS promedio será ≥ 68.
 
**Criterios:**
- Puntaje SUS promedio ≥ 68
- Ningún usuario individual con SUS menor a 50
### Cuestionario SUS
 
Los participantes califican cada afirmación de 1 (Totalmente en desacuerdo) a 5 (Totalmente de acuerdo):
 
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
> Un puntaje SUS ≥ 68 indica usabilidad aceptable. El puntaje máximo es 100.
 
---
 
## 8. Resultados de Pruebas de Usabilidad
 
Las pruebas de usabilidad se realizaron durante la última semana de mayo de 2026 siguiendo el protocolo definido en la sección anterior. Los resultados completos — puntajes SUS por usuario, métricas por hipótesis, hallazgos y recomendaciones de mejora — se encuentran en la página dedicada:
 
[Ver Resultados de Pruebas de Usabilidad →](https://github.com/JBaronOsorio/Ferv/wiki/Resultados-Pruebas-Usabilidad)