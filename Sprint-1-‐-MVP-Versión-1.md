
## Tabla de contenidos
1. [Sprint Goal](#1-sprint-goal)
2. [Sprint Planning](#2-sprint-planning)
3. [Historias de usuario del Sprint](#3-historias-de-usuario-del-sprint)
4. [Infraestructura técnica](#4-infraestructura-técnica)
5. [Caso de Negocio — Primera versión](#5-caso-de-negocio--primera-versión)
6. [Calidad del Software](#6-calidad-del-software)
7. [Pruebas Funcionales](#7-pruebas-funcionales)

---

## 1. Sprint Goal

Al finalizar el Sprint 1, un usuario puede registrarse en Ferv, configurar su perfil de gustos y agregar lugares a su mapa interactivo personal.

**Duración:** 5 semanas  
**Equipo:** Jacobo Giraldo, Juan José Barón, Salomé Serna  
**Fecha de inicio:** [13/02/2026]  
**Fecha de cierre:** [25/03/2026]

---

## 2. Sprint Planning

### Historias comprometidas

| HU | Título | Responsable | Estimación |
|----|--------|-------------|------------|
| HU06 | Registro e inicio de sesión | Salomé | 13 |
| HU07 | Mantener sesión | Salomé | 8 |
| HU01 | Agregar lugares directamente al mapa | Juan y Jacobo | 13 |

### Infraestructura técnica (prerequisitos del sprint)

| Tarea técnica | Responsable | Estimación |
|---------------|-------------|------------|
| Renderizado y actualización del mapa interactivo  | Jacobo | 13 |
| Modelo RAG con módulo de preprocesamiento de solicitudes  | Juan | 13 |
| Estructura de data estructurada + embeddings y obtención de la data | Juan y Jacobo | 8 |

### Definición de Listo 

Una historia de usuario se considera terminada cuando:
- [ ] El código fue mergeado a `develop` mediante Pull Request aprobado
- [ ] El PR pasó el pipeline de CI sin errores
- [ ] Los criterios de aceptación fueron verificados manualmente
- [ ] Los casos de prueba fueron ejecutados y documentados
- [ ] No hay bugs abiertos bloqueantes asociados a la HU

---

## 3. Historias de usuario del Sprint

### HU06 · Registro e inicio de sesión

Como **usuario** quiero poder registrarme e iniciar sesión **para** acceder a mi cuenta personal en Ferv.

### Criterios de aceptación  

**Flujo exitoso**

- Al ingresar sus datos, el sistema debe validarlos y permitir al usuario completar el registro con correo y contraseña.
- Al ingresar las credenciales correctas, el sistema debe autenticar al usuario y redirigirlo a su mapa personal.
- Durante el proceso, el sistema debe mostrar mensajes de validación claros en tiempo real.



**Errores y casos exepcionales**

- Si el correo ya está registrado, el sistema debe notificar que la cuenta ya existe y sugerir iniciar sesión.
- Si la contraseña no cumple los requisitos mínimos, el sistema debe indicar claramente las condiciones requeridas.
- Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error sin revelar cuál campo es el incorrecto.
- Si el servicio de autenticación no está disponible, el sistema debe mostrar un mensaje de error genérico y ofrecer la opción de reintentar.



### Tareas técnicas

**Frontend**

- [ ] Construir formulario de registro con validaciones en tiempo real
- [ ] Construir formulario de login
- [ ] Manejar y mostrar errores de validación al usuario

**Backend**

- [ ] Implementar endpoint de registro de usuario
- [ ] Implementar endpoint de login
- [ ] Generar y retornar token de sesión al autenticar



---

### HU01 · Agregar lugares directamente al mapa

Como **usuario** quiero poder agregar lugares consultándolos **para** ampliar mi mapa de gustos.

### Criterios de aceptación 

**Flujo exitoso**

- Al ingresar el nombre o descripción de un lugar, el sistema debe mostrar una lista de opciones que coincidan con la búsqueda.
- Al seleccionar un resultado, el sistema debe presentar los detalles del lugar.
- Al confirmar la selección, el sistema debe agregar el lugar como un nodo en el mapa del usuario.

**Errores y casos excepcionales**

- Si la búsqueda no arroja resultados, el sistema debe notificar al usuario y sugerirle reformular la búsqueda.
- Si el lugar ya existe en el mapa del usuario, el sistema debe notificar que ya fue agregado y no generar duplicados.
- Si el campo de búsqueda se envía vacío, el sistema debe indicar que se debe ingresar al menos un término.
- Si falla la conexión al guardar el nodo, el sistema debe informar del error y conservar los datos para permitir reintentar.


### Tareas técnicas

**Frontend**
- [ ] Construir campo de búsqueda de lugares
- [ ] Mostrar lista de resultados de búsqueda
- [ ] Construir vista de detalles del lugar
- [ ] Implementar modal de confirmación para agregar al mapa
- [ ] Actualizar el mapa visual al agregar un nuevo nodo

**Backend**
- [ ] Implementar búsqueda semántica de lugares
- [ ] Crear endpoint para consultar lugares por nombre o descripción
- [ ] Crear endpoint para agregar un lugar al mapa del usuario
- [ ] Guardar nodo en base de datos


---

### HU07 · Mantener sesión

Como **usuario** quiero que mi sesión se mantenga activa **para** no tener que iniciar sesión cada vez que abro la app.

### Criterios de aceptación

**Flujo exitoso**

- Al abrir la app, el sistema debe restaurar la sesión activa sin solicitar nuevamente las credenciales.
- Al seleccionar cerrar sesión, el sistema debe terminar la sesión y redirigir al login.
- Al expirar la sesión, el sistema debe redirigir al usuario al login con un mensaje informativo.


**Errores y casos excepcionales**

- Si el token de sesión es inválido o fue manipulado, el sistema debe cerrar la sesión y redirigir al login.
- Si falla el refresco del token por error de red, el sistema debe notificar al usuario y permitirle reintentar antes de cerrar la sesión.
- Si el usuario intenta acceder a una ruta protegida sin sesión activa, el sistema debe redirigirlo al login con un aviso de que debe autenticarse.

### Tareas técnicas


**Frontend**
- [ ] Persistir token de sesión en almacenamiento local
- [ ] Implementar botón y flujo de cierre de sesión
- [ ] Redirigir automáticamente al login cuando la sesión expire

**Backend**
- [ ] Implementar lógica de token de refresco
- [ ] Implementar endpoint de logout
- [ ] Validar sesión activa en rutas protegidas



---

## 4. Infraestructura técnica

Estas tareas no corresponden a historias de usuario sino a la base técnica sobre la que se construye el producto. Son prerequisito para que las HUs del Sprint 1 funcionen y se trabajan en paralelo desde el inicio del sprint.

---

### Mapa interactivo

**Objetivo:** Renderizar un mapa interactivo sobre el que se puedan agregar, visualizar y actualizar nodos de lugares. Es la interfaz principal con la que el usuario interactúa para construir su mapa personal de gustos.

Tareas
- [ ] Seleccionar e integrar librería de mapas (ej. Leaflet, Mapbox)
- [ ] Renderizar mapa base en la vista principal
- [ ] Implementar lógica de agregar nodo al mapa
- [ ] Implementar actualización reactiva del mapa al agregar o eliminar un lugar

---

### Modelo RAG y preprocesamiento de solicitudes

**Objetivo:** Construir el módulo de búsqueda semántica que permite al sistema interpretar lo que el usuario describe y encontrar lugares relevantes, más allá de una búsqueda por palabras clave exactas. Este módulo es el núcleo inteligente de Ferv y alimenta tanto la búsqueda de lugares como el futuro chat de recomendaciones.

Tareas
- [ ] Definir e implementar el pipeline de preprocesamiento de solicitudes (limpieza, tokenización, normalización)
- [ ] Seleccionar modelo de embeddings gratuito (ej. sentence-transformers)
- [ ] Implementar módulo de recuperación (retrieval) sobre la base de datos vectorial
- [ ] Integrar con el endpoint de búsqueda de lugares

---

### Data estructurada y embeddings

**Objetivo:** Obtener, estructurar y vectorizar la data de lugares sobre la que opera el sistema de recomendación. Sin esta base de datos no hay búsqueda semántica ni recomendaciones posibles, por lo que es el prerequisito más crítico del sprint.

Tareas
- [ ] Definir esquema de datos para lugares (nombre, categoría, ambiente, ubicación, descripción, etc.)
- [ ] Obtener dataset inicial de lugares (scraping, APIs públicas o carga manual)
- [ ] Generar embeddings para cada lugar y almacenarlos en la base de datos vectorial
- [ ] Seleccionar y configurar base de datos vectorial (ej. Chroma, Pinecone, pgvector)

## 5. Caso de Negocio — Primera versión

### 5.1 Descripción del Negocio

Ferv es una plataforma web de descubrimiento urbano diseñada para ayudar a las personas a encontrar espacios de ocio, entretenimiento y terceros espacios alineados con sus gustos e intereses. Mediante un sistema de recomendación impulsado por inteligencia artificial, Ferv permite explorar la ciudad de forma intencional, evitando la saturación de recomendaciones virales y facilitando el descubrimiento de lugares auténticos y afines a cada usuario.

#### Misión
Facilitar el descubrimiento interactivo y personalizado de terceros espacios y lugares de ocio en la ciudad.

#### Visión
Convertirse en una plataforma líder de descubrimiento urbano en Colombia en los próximos 5 años.

#### Valores
- **Innovación:** Construir una plataforma en la que el descubrimiento se aleje de la saturación de contenido de bajo valor que se experimenta en redes sociales.
- **Empatía:** Mantener un contacto humano con los usuarios, escuchando sus necesidades y retroalimentando continuamente el desarrollo tecnológico para que esté siempre alineado con la humanidad.
- **Confiabilidad:** Realizar curaduría para que los datos y recomendaciones de la plataforma sean de valor, y enriquezcan la forma en que los usuarios viven su ciudad.

---

### 5.2 Análisis del Mercado

#### Tendencias del mercado

El concepto de terceros espacios ha adquirido mayor relevancia en el desarrollo urbano moderno, impulsado por cambios en los hábitos sociales y el uso de la tecnología. Las ciudades promueven modelos como la "Ciudad de 15 minutos", donde los espacios sociales, culturales y de ocio se encuentran a corta distancia de las zonas residenciales, fomentando la interacción comunitaria.

Se evidencia además el crecimiento de espacios híbridos y multifuncionales donde cafeterías, restaurantes y establecimientos culturales combinan actividades sociales, laborales y recreativas. Paralelamente, los consumidores muestran una creciente preferencia por establecimientos locales e independientes sobre grandes cadenas comerciales, buscando experiencias más auténticas y personalizadas.

Aunque las redes sociales han facilitado el descubrimiento digital de lugares, también han generado saturación de información, fortaleciendo el interés por experiencias presenciales reales.

#### Segmentación del mercado

| Criterio | Descripción |
|----------|-------------|
| Demografía | Personas de estrato 3 en adelante. Adultos independientes de mediana capacidad adquisitiva, familiarizados con medios digitales. |
| Geografía | Área metropolitana del Valle de Aburrá, Antioquia, Colombia. |
| Edad | Entre 16 y 50 años. |
| Intereses | Personas sociales que disfrutan salir con amigos o familia, y compartir en espacios de comida, bebida, música o compañía. |

#### Clientes objetivo

**Buyer Persona 1 — Explorador Familiar Activo**

Adulto entre 30 y 45 años, profesional, con pareja e hijos, residente en ciudad. Valora su tiempo libre y busca optimizarlo.

- **Motivaciones:** Encontrar planes distintos para compartir en familia. Espacios para actividad física. Lugares con buena oferta gastronómica y ambiente seguro.
- **Retos:** Recomendaciones genéricas y repetidas. Pérdida de tiempo buscando planes adecuados para todos.
- **Objetivos:** Curaduría basada en intereses reales. Descubrimiento constante. Confianza basada en comunidad.

**Buyer Persona 2 — Descubridor Urbano Social**

Adulto joven entre 22 y 32 años, profesional o estudiante, sin hijos. Vida social activa y digital.

- **Motivaciones:** Descubrir bares, cervecerías, música en vivo. Probar nuevos restaurantes. Espacios para entrenar o hacer actividad física alternativa.
- **Retos:** Saturación de opciones sin diferenciación. Plataformas que solo muestran "lo popular".
- **Objetivos:** Lugares caracterizados por experiencia, no solo por categoría. Recomendaciones dinámicas y diversas.

#### Análisis de competencia

| Competidor | Fortalezas | Debilidades |
|------------|------------|-------------|
| Google Maps | Amplia cobertura. Integración con otros servicios. Alta confianza. | Recomendaciones por popularidad y cercanía. No construye identidad de gustos. |
| Tripadvisor | Gran volumen de reseñas. Posicionamiento en turismo. | Recomendaciones por promedios. Usuario pasivo. |
| Yelp | Sistema de reseñas detalladas. Filtros por categorías. | Personalización limitada. Dependencia de etiquetas. |
| Instagram / TikTok | Alto nivel de descubrimiento. Algoritmos efectivos. | No diseñados para recomendar lugares. Recomendaciones basadas en viralidad. |

**Oportunidad de posicionamiento:** El mercado actual se centra en recomendaciones automáticas basadas en popularidad. Ferv se posiciona por profundidad en la experiencia: construcción activa de un mapa personal de gustos, procesamiento semántico del feedback y recomendaciones explicables.

---

### 5.3 Producto o Servicio

#### Descripción

Ferv ofrece cuatro componentes principales:

- **AI Street Companion:** Sistema de recomendación conversacional que sugiere lugares según personalidad, actividades, presupuesto y contexto.
- **Personal City Map:** Los usuarios crean y gestionan un mapa propio con sus lugares favoritos y descubrimientos, representado como un grafo de afinidades.
- **Intent-Based Discovery:** Búsqueda de espacios según ambiente, tipo de plan, horario o experiencia deseada.
- **Smart Recommendations Engine:** Recomendaciones dinámicas basadas en preferencias reales y lugares previamente guardados.

#### Propuesta de valor

| Para el usuario | Ferv lo resuelve así |
|-----------------|----------------------|
| Recomendaciones poco alineadas a lo que busca | Construcción activa de perfil de gustos + RAG semántico |
| Lugares no encontrados fuera de lo viral | Grafo personal que evoluciona con cada interacción |
| Mapa poco interactivo | Mapa visual propio que el usuario construye y controla |
| Saturación de contenido patrocinado | Curaduría sin algoritmos de viralidad ni contenido pagado |


![Propuesta_de_valor_FERV](https://github.com/user-attachments/assets/ba2be6e9-5c22-4d17-992e-b9cd729e1eaa)

---


## 6. Calidad del Software
### Estándares de nombramiento
 
El proyecto sigue las convenciones oficiales de Python y Django, referenciadas en [PEP 8](https://peps.python.org/pep-0008/) y la [guía de estilo de Django](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/).
 
| Elemento | Convención | Ejemplo |
|----------|------------|---------|
| Variables y funciones | `snake_case` | `user_profile`, `get_recommendations()` |
| Clases | `PascalCase` | `UserProfile`, `PlaceNode` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RESULTS = 10` |
| Archivos y módulos | `snake_case` | `user_views.py`, `place_serializer.py` |
| Apps Django | `snake_case` en singular | `user`, `place`, `graph` |
| URLs | `kebab-case` | `/api/user-profile/` |
| Modelos Django | `PascalCase` singular | `class Place(models.Model)` |
| Variables de template | `snake_case` | `{{ user_name }}` |
 
**Justificación:** PEP 8 es el estándar oficial de la comunidad Python. Django sigue PEP 8 en su código fuente, por lo que adoptarlo garantiza coherencia entre el framework y el código del proyecto.
 
---
 
### Análisis estático de código
 
#### Herramienta principal: Flake8
 
**Justificación:** Flake8 es el linter más adoptado en proyectos Django. Verifica cumplimiento de PEP 8, errores de sintaxis y código no utilizado. Tiene soporte amplio en la comunidad y se integra fácilmente con CI.
 
**Configuración** (archivo `.flake8` en la raíz del proyecto):
```ini
[flake8]
max-line-length = 100
exclude =
    .git,
    __pycache__,
    migrations,
    venv
per-file-ignores =
    __init__.py:F401
```
 
#### Formateador: Black
 
**Justificación:** Black es un formateador de código opinionado que elimina debates sobre estilo. Su configuración mínima reduce fricción en el equipo y es compatible con Flake8.
 
**Configuración** (en `pyproject.toml`):
```toml
[tool.black]
line-length = 100
target-version = ['py311']
exclude = '''
/(
    migrations
  | venv
)/
'''
```
 
#### Uso combinado
 
Black formatea el código automáticamente y Flake8 verifica que se cumplan las reglas. Los estándares de nombramiento son enforced por Flake8 (nombres de variables, clases y funciones se verifican mediante plugins como `pep8-naming`).
 
---
 
### Branching Strategy
 
El proyecto usa **GitHub Flow** por su simplicidad y adecuación a equipos pequeños con entregas continuas.
 
**Reglas:**
- `main` → código en producción. Solo recibe merges desde PRs aprobados.
- `develop` → rama de integración. Todas las features se mergean aquí primero.
- `feature/[nombre-descriptivo]` → una rama por historia de usuario o tarea técnica.
- `bugfix/[nombre-descriptivo]` → ramas para corrección de bugs reportados.
 
**Convención de nombres de rama:**
```
feature/hu01-agregar-lugares
feature/hu06-registro-login
bugfix/fix-token-refresh
```
 
**Pull Requests:**
- Requieren al menos 1 aprobación de un compañero antes de mergear.
- El pipeline de CI debe estar en verde.
- Se asocian al issue correspondiente en el Project Board.
 
---
 
### Pipeline de Integración Continua
 
El proyecto usa **GitHub Actions** para automatizar el proceso de calidad en cada PR.
 
El pipeline ejecuta en orden:
1. Instalación de dependencias
2. Black (verificación de formato)
3. Flake8 (análisis estático)
4. Tests unitarios con pytest
 
Un PR no puede mergearse a `develop` si el pipeline no está en verde.
 
```yaml
# .github/workflows/ci.yml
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
 

---

## 7. Pruebas Funcionales

### Casos de prueba — HU06 · Registro e inicio de sesión

| ID | Criterio asociado | Precondición | Pasos | Resultado esperado | Estado |
|----|-------------------|--------------|-------|--------------------|--------|
| CP-HU06-01 | Registro exitoso | El correo no existe en el sistema | 1. Ir a /registro 2. Ingresar correo válido y contraseña que cumple requisitos 3. Hacer clic en "Registrarse" | El sistema crea la cuenta y redirige al cuestionario de perfilación | [ ] |
| CP-HU06-02 | Login exitoso | El usuario tiene cuenta registrada | 1. Ir a /login 2. Ingresar credenciales correctas 3. Hacer clic en "Iniciar sesión" | El sistema autentica al usuario y lo redirige a su mapa personal | [ ] |
| CP-HU06-03 | Correo ya registrado | El correo ya existe en el sistema | 1. Ir a /registro 2. Ingresar correo ya registrado 3. Completar formulario y enviar | El sistema muestra mensaje indicando que el correo ya existe y sugiere iniciar sesión | [ ] |
| CP-HU06-04 | Contraseña débil | N/A | 1. Ir a /registro 2. Ingresar contraseña que no cumple requisitos 3. Intentar continuar | El sistema indica qué condiciones no se cumplen sin permitir continuar | [ ] |
| CP-HU06-05 | Credenciales incorrectas | El usuario tiene cuenta registrada | 1. Ir a /login 2. Ingresar contraseña incorrecta 3. Hacer clic en "Iniciar sesión" | El sistema muestra mensaje de error sin revelar cuál campo es incorrecto | [ ] |

---

### Casos de prueba — HU07 · Mantener sesión

| ID | Criterio asociado | Precondición | Pasos | Resultado esperado | Estado |
|----|-------------------|--------------|-------|--------------------|--------|
| CP-HU07-01 | Sesión persistente | El usuario inició sesión previamente | 1. Cerrar el navegador 2. Volver a abrir la app | El sistema restaura la sesión sin pedir credenciales | [ ] |
| CP-HU07-02 | Cierre de sesión | El usuario está autenticado | 1. Hacer clic en "Cerrar sesión" | El sistema cierra la sesión y redirige al login | [ ] |
| CP-HU07-03 | Token manipulado | Manipular el token en almacenamiento local | 1. Modificar el token manualmente 2. Intentar navegar en la app | El sistema detecta el token inválido, cierra la sesión y redirige al login | [ ] |
| CP-HU07-04 | Ruta protegida sin sesión | El usuario no está autenticado | 1. Intentar acceder directamente a /mapa | El sistema redirige al login con aviso de que debe autenticarse | [ ] |

---

### Casos de prueba — HU01 · Agregar lugares al mapa

| ID | Criterio asociado | Precondición | Pasos | Resultado esperado | Estado |
|----|-------------------|--------------|-------|--------------------|--------|
| CP-HU01-01 | Búsqueda con resultados | El usuario está autenticado | 1. Ingresar nombre de un lugar existente en el buscador 2. Esperar resultados | El sistema muestra lista de lugares que coinciden con la búsqueda | [ ] |
| CP-HU01-02 | Agregar lugar al mapa | El usuario está autenticado y hay resultados | 1. Buscar un lugar 2. Seleccionarlo 3. Confirmar agregado | El lugar aparece como nodo en el mapa interactivo del usuario | [ ] |
| CP-HU01-03 | Búsqueda sin resultados | El usuario está autenticado | 1. Ingresar un término que no coincide con ningún lugar | El sistema muestra mensaje de que no se encontraron lugares y sugiere reformular | [ ] |
| CP-HU01-04 | Lugar duplicado | El lugar ya existe en el mapa del usuario | 1. Buscar un lugar que ya está en el mapa 2. Intentar agregarlo | El sistema notifica que el lugar ya fue agregado y no genera duplicado | [ ] |
| CP-HU01-05 | Búsqueda vacía | El usuario está autenticado | 1. Dejar el campo de búsqueda vacío 2. Intentar buscar | El sistema indica que debe ingresar al menos un término | [ ] |

---

### Reporte de errores

Los bugs encontrados durante la ejecución de pruebas se registran como issues en el Project Board con la etiqueta `bug`, asociados a la HU y al caso de prueba correspondiente.

| ID Bug | Caso de prueba | Descripción | Severidad | Estado |
|--------|---------------|-------------|-----------|--------|
| BUG-01 | Caso de prueba 03 - HU06 | Al intentar registrarse con un correo que ya existe en la base de datos, el sistema permite crear la cuenta sin mostrar ningún error. | Alta | PENDIENTE |
| BUG-02 | Caso de prueba 02 - HU07 | Al cerrar sesión, la pantalla de login muestra simultáneamente el mensaje de bienvenida de la sesión anterior ("¡Hola de nuevo, [usuario]!") junto al mensaje de cierre de sesión ("Sesión cerrada. ¡Hasta pronto!"), lo cual es contradictorio y confuso para el usuario. | Baja | PENDIENTE |
| BUG-03 | Caso de prueba 03 y 04 - HU07| Cuando Django intenta redirigir al login por sesión inválida o acceso a ruta protegida, construye la URL /user/login/?next=/graph/welcome/ pero la ruta no es encontrada y lanza un error 404. | Media | PENDIENTE |
