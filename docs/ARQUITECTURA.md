# Arquitectura de TaskFlow

Esta guía presenta la estructura de la API y sigue una petición real de creación de tareas desde HTTP hasta su persistencia. El punto de entrada de la aplicación es `TaskflowApiApplication`, en `src/main/java/com/taskflow/TaskflowApiApplication.java`.

## Capas y paquetes

El código de producción está bajo `src/main/java/com/taskflow` y separa responsabilidades por paquete:

| Paquete | Responsabilidad |
| --- | --- |
| `controller` | Adaptar HTTP al caso de uso: leer parámetros y cuerpos, invocar servicios y construir respuestas HTTP. `TaskController` y `ProjectController` exponen los recursos; `AuthController` atiende registro e inicio de sesión. |
| `dto` | Contratos de entrada y salida de la API. `TaskRequest` limita los campos que el cliente puede enviar al crear o reemplazar una tarea; `TaskResponse` representa la respuesta. |
| `mapper` | Convertir entre DTOs y entidades sin exponer entidades en las respuestas. `TaskMapper` realiza estas conversiones manualmente. |
| `service` | Casos de uso y coordinación de colaboradores. `TaskService` coordina operaciones de tareas; `ProjectService` trabaja con proyectos y sus tareas; `AuthService` maneja el registro y login. |
| `model` | Entidades y reglas del dominio. `Task`, `Project` y `User` representan los datos principales; `TaskStatus`, `Priority` y `Role` son tipos del dominio. |
| `repository` | Contratos de persistencia basados en Spring Data JPA. `TaskRepository`, `ProjectRepository` y `UserRepository` exponen operaciones que Spring implementa en tiempo de ejecución. |
| `security` | Componentes de autenticación y autorización: `JwtService`, `JwtAuthenticationFilter`, `JpaUserDetailsService` y `ProjectSecurity`. |
| `config` | Configuración de infraestructura de Spring. `SecurityConfig` declara la cadena de filtros; `DataSeeder` prepara datos de ejemplo. |
| `advice` | Traducción centralizada de excepciones a respuestas HTTP. `GlobalExceptionHandler` produce el formato uniforme de error. |
| `exception` | Excepciones del dominio y de los casos de uso, como `TaskValidationException`, `TaskNotFoundException` y `ProjectNotFoundException`. |

El recorrido habitual es `controller` → `service` → `repository` → base de datos. El dominio se usa desde los servicios y los mappers para mantener las reglas cerca de los datos a los que aplican. El controlador recibe o devuelve DTOs, no entidades JPA.

## Recorrido de `POST /projects/{projectId}/tasks`

1. **Seguridad de la petición.** Antes de llegar a Spring MVC, `SecurityConfig` aplica la cadena de filtros. Este endpoint no es público: debe llegar autenticado. Si existe una cabecera `Authorization: Bearer <token>`, `JwtAuthenticationFilter` pide a `JwtService` que verifique firma y vencimiento, carga el usuario mediante `JpaUserDetailsService` y establece su autenticación en el contexto de Spring Security. Sin autenticación válida, la petición se rechaza antes del controlador.
2. **Controlador y validación de entrada.** `TaskController.createTask` recibe `projectId` de la ruta y un cuerpo `TaskRequest`. `@Valid` aplica las restricciones de forma del DTO, como título no vacío y longitud de 3 a 120, y prioridad obligatoria. Los errores de validación se traducen a HTTP 400 mediante `GlobalExceptionHandler`.
3. **Comprobación del proyecto.** Antes de crear la tarea, el controlador llama a `ProjectService.buscarPorId(projectId)`. `ProjectService` consulta `ProjectRepository.findById`; si no encuentra el proyecto, `TaskController` lanza `ProjectNotFoundException`, que `GlobalExceptionHandler` convierte en 404.
4. **Creación del dominio.** El controlador delega en `TaskService.crear(request, projectId)`. El servicio llama a `TaskMapper.aEntidadNueva`, que utiliza la factory `Task.crear`. Esta asigna estado inicial `TODO` e identificador nulo y aplica las reglas de creación: título válido, proyecto requerido y fecha límite no anterior al día actual. El `projectId` viene de la ruta, no del cuerpo enviado por el cliente. Si una regla falla, `TaskValidationException` se traduce a HTTP 400.
5. **Persistencia.** `TaskService` pasa la entidad a `TaskRepository.save`. Spring Data JPA ejecuta la persistencia mediante Hibernate; la entidad `Task` mapea la tabla `tasks`, y la base de datos asigna el identificador generado. `Task.projectId` guarda la columna `project_id`; la asociación a `Project` es de navegación y solo lectura.
6. **Respuesta.** El controlador convierte la entidad a `TaskResponse` mediante `TaskMapper.aResponse` y responde `201 Created`. La cabecera `Location` apunta a `/tasks/{id}`, la ruta desde la que se consulta la tarea creada.

Los archivos principales de este recorrido son `src/main/java/com/taskflow/controller/TaskController.java`, `src/main/java/com/taskflow/dto/TaskRequest.java`, `src/main/java/com/taskflow/service/ProjectService.java`, `src/main/java/com/taskflow/service/TaskService.java`, `src/main/java/com/taskflow/mapper/TaskMapper.java`, `src/main/java/com/taskflow/model/Task.java`, `src/main/java/com/taskflow/repository/ProjectRepository.java`, `src/main/java/com/taskflow/repository/TaskRepository.java` y `src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`.

## Dónde viven las reglas de negocio

Las reglas propias de una entidad viven en el modelo, junto a sus datos, en vez de duplicarse en el controlador:

- `Task.crear` define la construcción de una tarea nueva: estado `TODO` y rechazo de fechas límite pasadas.
- El constructor de `Task` valida invariantes que también deben mantenerse al rehidratar una entidad, como el título y el proyecto requeridos. A diferencia de la factory de creación, permite fechas pasadas para poder leer o editar tareas ya vencidas.
- `Task.setStatus` prohíbe pasar a `DONE` sin responsable (`assigneeId`).
- `Task.estaVencida` determina si una tarea está vencida.

`TaskRequest` y Bean Validation validan la forma del contrato HTTP; no sustituyen las reglas del dominio. `TaskService` coordina operaciones y adaptaciones: por ejemplo, convierte el error al cambiar de estado en `TaskStateException`, que `GlobalExceptionHandler` responde como 422. Los errores de formato o de creación se responden como 400; recursos ausentes, como 404.

## Seguridad con JWT

`SecurityConfig` configura una sesión sin estado (`STATELESS`), añade `JwtAuthenticationFilter` antes del filtro de usuario y contraseña, y deja públicos `/auth/**`, `/info`, Swagger, la consola H2 y los archivos de la interfaz web. El resto de las rutas exige autenticación. La falta de autenticación devuelve 401; una identidad autenticada sin permisos devuelve 403.

El cliente obtiene un token enviando sus credenciales a `POST /auth/login`. `AuthController` delega en `AuthService`, que usa el `AuthenticationManager` para validar el usuario y la contraseña contra los datos de usuario y, si son correctos, solicita a `JwtService` un token firmado con subject de usuario y fecha de expiración. En las siguientes peticiones, el cliente envía `Authorization: Bearer <token>`. `JwtAuthenticationFilter` verifica el token y carga al usuario y sus authorities; `SecurityConfig` y la autorización por método aplican los permisos con esa identidad. El servidor no conserva una sesión entre peticiones.

`ProjectSecurity` aporta la comprobación de propiedad de proyectos usada por `ProjectController`: borrar un proyecto se permite a su propietario o a un `ADMIN`. La regla se declara con `@PreAuthorize` y se habilita mediante `@EnableMethodSecurity` en `SecurityConfig`.

Los errores de autenticación detectados por el filtro JWT se responden allí mismo como 401, porque el filtro corre antes del controlador y de `GlobalExceptionHandler`. Los errores que sí ocurren dentro de los controladores, como credenciales inválidas en el login, pasan por el advice.

## Organización de los tests

Los tests se encuentran en `src/test/java/com/taskflow` y se agrupan según la cantidad de infraestructura real que necesitan:

| Paquete | Tipo y propósito | Ejemplos |
| --- | --- | --- |
| `unit` | Tests rápidos de una clase, sin levantar Spring. Mockito sustituye a colaboradores como los repositorios; se prueban reglas, coordinación y resultados del servicio o del modelo. | `TaskServiceTest` en `src/test/java/com/taskflow/unit/TaskServiceTest.java`; `TaskValidationTest` en `src/test/java/com/taskflow/unit/TaskValidationTest.java`. |
| `slice` | Tests de una capa. `@WebMvcTest` y MockMvc comprueban HTTP, serialización, validación y manejo de errores con servicios simulados; `@DataJpaTest` comprueba repositorios con JPA. | `TaskControllerTest` en `src/test/java/com/taskflow/slice/TaskControllerTest.java`; `TaskRepositoryTest` en `src/test/java/com/taskflow/slice/TaskRepositoryTest.java`. |
| `integration` | Tests con el contexto completo, para verificar flujos y componentes conectados, incluida la seguridad y la persistencia configurada para tests. | `FlujoCompletoE2ETest` en `src/test/java/com/taskflow/integration/FlujoCompletoE2ETest.java`; `SecurityRulesTest` en `src/test/java/com/taskflow/integration/SecurityRulesTest.java`. |

La suite habitual es `mvn -q test`. `TaskRepositoryPostgresIT`, ubicado en `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java`, es un test de integración con Testcontainers y no forma parte de esa ejecución por defecto; requiere habilitarlo explícitamente con `-Ddocker.tests=true`.
La regla que impide una fecha límite pasada al crear una tarea vive en `Task.crear`, en `src/main/java/com/taskflow/model/Task.java`.
