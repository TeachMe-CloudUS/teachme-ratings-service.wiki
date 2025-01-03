# Rating-service

## Descripción
El microservicio de Rating se encarga de gestionar las valoraciones que los usuarios pueden dejar sobre los cursos que han completado en la plataforma. Su principal función es permitir a los usuarios calificar los cursos con una puntuación y añadir un comentario. Estos datos son utilizados para generar un promedio de valoración para cada curso, lo cual ayuda a otros usuarios a tomar decisiones informadas al elegir qué curso realizar.

El Rating-service incluye las siguientes funcionalidades:

- **Creación de valoraciones**: Los usuarios pueden asignar una calificación (en un rango definido de 1 a 5 estrellas) a los cursos que han completado.
- **Actualización de valoraciones**: Un usuario puede editar una valoración que ya ha realizado si desea cambiar la puntuación o el comentario asociado.
- **Eliminación de valoraciones**: Si un usuario decide eliminar su valoración de un curso, el servicio lo permite.
- **Consulta de valoraciones**: Permite recuperar todas las valoraciones asociadas a un curso o las realizadas por un usuario específico. También se pueden calcular y mostrar estadísticas como el promedio de puntuaciones para un curso.
- **Compartir en LinkedIn**: Permite compartir la valoración en la plataforma de LinkedIn. El servicio hace uso de la descripción para redactar un POST elaborado por una IA.

El microservicio se conecta con otros módulos de la aplicación mediante un sistema de comunicación síncrono mediante consultas de API REST y está diseñado para integrarse en la arquitectura general de TeachMe, contribuyendo a la experiencia del usuario al proporcionar información relevante y confiable sobre la calidad de los cursos.

## Nivel de acabado y evidencias

El nivel de acabado del Rating-service está dirigido al nivel de hasta 9 puntos, ya que se han desarrollado tanto las funcionalidades básicas como las características avanzadas definidas en los requisitos del proyecto.

### Funcionalidades básicas:
Se ha implementado un sistema CRUD completo, que permite gestionar las valoraciones de manera eficiente:
- **GET**: Permite consultar las valoraciones asociadas a un curso, así como recuperar valoraciones específicas realizadas por un usuario. También calcula el promedio de las calificaciones para mostrarlo en el catálogo de cursos.
- **POST**: Los usuarios pueden crear una valoración nueva para un curso que hayan completado, asignando una puntuación y, opcionalmente, añadiendo un comentario.
- **UPDATE**: Permite a los usuarios editar sus valoraciones existentes, ya sea para actualizar la puntuación o modificar el comentario.
- **DELETE**: Facilita la eliminación de valoraciones por parte del usuario que las realizó.

#### Detalles adicionales:
1. **Autenticación**: 
   - La API debe tener un mecanismo de autenticación utilizando un token verificado a través del API Gateway. Con este token, se extrae el `userId` gracias al método `extractUserId(String token)` ubicado en `\src\main\java\com\mongodb\starter\student\UserService.java`. Esto asegura que el usuario que realiza las operaciones PUT, POST o DELETE es el propietario del rating.

2. **Frontend**: 
   - Debe tener un frontend que permita realizar todas las operaciones de la API. Esto se evidencia en el video de demostración.

3. **Despliegue en la nube**:
   - El servicio ha sido desplegado utilizando **Microsoft Dev Box** en Azure para garantizar rendimiento óptimo, escalabilidad y seguridad.

4. **Versionado de API**: 
   - La dirección del recurso es `/api/v1/course/{courseId}/ratings/`.

5. **Documentación de API**:
   - Se utiliza Swagger para documentar todas las operaciones de la API, incluyendo peticiones y respuestas.

6. **Persistencia**:
   - Se ha utilizado MongoDB Atlas como base de datos no SQL.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/36ea9159-869c-4490-b4bd-3feaf5824156" />

7. **Validación de datos**:
   - Para validarse los datos se ha creado una clase `\src\main\java\com\mongodb\starter\rating\RatingValidator.java`, donde se define un método validate(Object obj, Errors errors) que comprueba que un rating sea válido. Así mismo, se ponen a prueba todas las casuísticas en el `\src\test\java\com\mongodb\starter\rating\RatingValidatorTest.java`


8. **Gestión del código fuente e integración continua**:
   - El código se gestiona en el repositorio GitHub: `TeachMe-CloudUS/teachme-ratings-service`, con una estructura de ramas basada en GitFlow  (main, hotfix, release, develop y feat).
   - Se utiliza **GitHub Actions** para integración continua, configurado en `.github/workflows` con los archivos `run-on-master.yml` y `codacy.yml`.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/46736e18-a92e-4423-a9cd-89b570693320" />


9. **Imagen Docker del proyecto**:
   - Se puede encontrar un archivo Dockerfile en la raíz del proyecto. Este es un archivo de texto con un conjunto de instrucciones que Docker utiliza para construir una imagen.

10. **Debe haber pruebas de componente para el código del backend**:
    Para las pruebas de componente se han creado clases de pruebas unitarias en:
* `\src\test\java\com\mongodb\starter\rating\RatingControllerUnitaryTest.java`
* `\src\test\java\com\mongodb\starter\rating\RatingServiceUnitaryTest.java`
* `\src\test\java\com\mongodb\starter\rating\RatingValidatorTest.java`
donde se definen diferentes métodos para testear el funcionamiento de las clases implementadas en diversos casos, tanto positivos como negativos.

11. **Pruebas de integración con la base de datos**:
    Para las pruebas de integración se han creado clases en:
* `\src\test\java\com\mongodb\starter\rating\RatingControllerIntegrationTest.java`
* `\src\test\java\com\mongodb\starter\rating\RatingServiceIntegrationTest.java`
* `\src\test\java\com\mongodb\starter\rating\RatingFToggleTest.java`
* `\src\test\java\com\mongodb\starter\rating\RatingThrottlerTest.java`
donde se definen diferentes métodos para testear el funcionamiento de las clases implementadas en diversos casos, tanto positivos como negativos.


### Características avanzadas y evidencias:
#### Frontend con rutas y navegación
En el proyecto de frontend `\src\constant\routes.ts` se encuentran declaradas todas las rutas. En concreto, se encuentra la ruta `courses/:id/ratings` que te redirige al listado de todos los ratings de un curso.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/e89788a3-7952-45a0-8d63-d442863e0a57" />

Así mismo, a través de courses existe un botón que redirige a dicho listado.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/9208715e-a3de-4e72-919b-759cd779ac22" />

<img width="430" alt="image" src="https://github.com/user-attachments/assets/79dba46c-c5b4-4a81-a3d4-cc6b2f3b0e38" />

#### Pruebas de interfaz de usuario
Las pruebas de interfaz de usuario se han realizado mediante la herramienta Selenium. Se puede comprobar en `\src\tests\Rating.test.ts`.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/716413fe-3bbc-41fc-ae5e-5b37a517f970" />

#### Consumir API externa
Se ha implementado para la API externa un botón cuya funcionalidad es realizar un post en LinkedIn. Para ello, se obtiene la descripción de la review y se realiza un fetch a la api de openai. De esta manera, se pide a ChatGPT elaborar un post para LinkedIn y lo setea en la publicación.

![image6](https://github.com/user-attachments/assets/b229e4f9-7c81-44f5-9421-c955be3d3fe9)
<img width="556" alt="image" src="https://github.com/user-attachments/assets/a03dd6a0-b9c3-40c1-88dc-b5b12fe62ef7" />


#### Implementar circuit breaker
Se ha implementado Circuit breaker con la biblioteca Resilience4j en la clase `\src\main\java\com\mongodb\starter\rating\RatingController.java`, concretamente en el método `create()`. En este, se realiza una llamada a la API de students, bloqueando las llamadas y evitando sobrecargar el servicio en caso de fallos repetidos.

#### Implementar throttling o feature toggle
Se ha implementado un sistema de throttling utilizando el patrón Token Bucket en la clase `\src\main\java\com\mongodb\starter\rating\RatingThrottler.java`. Esto permite controlar la cantidad de solicitudes realizadas por cada usuario para evitar la sobrecarga del sistema. La configuración del número máximo de solicitudes por hora y el tamaño del burst es ajustable mediante las propiedades `feature.rating-request-per-hour` y `feature.burst-size`.

La funcionalidad de throttling se controla mediante un feature toggle, configurado en el archivo `\src\main\resources\application.properties` a través de la propiedad `feature.rating.enabled`. Esto permite habilitar o deshabilitar la funcionalidad de rating sin necesidad de modificar el código, proporcionando flexibilidad en la administración del sistema.

#### Pruebas de componentes
Se encuentran en las clases:
- `\src\test\java\com\mongodb\starter\rating\RatingControllerUnitaryTest.java`
- `\src\test\java\com\mongodb\starter\rating\RatingServiceUnitaryTest.java`
- `\src\test\java\com\mongodb\starter\RatingValidatorsTest.java`

Como se puede ver en la figura adjunta, las pruebas realizadas con la librería JaCoCo han medido satisfactoriamente la cobertura de las clases.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a2265be2-4452-43e2-a3fc-fb2e993b8fe7" />


#### Swagger
Para completar este punto se ha utilizado la API de Swagger desde el backend. Puede encontrarse su configuración en: `\src\main\java\com\mongodb\starter\configuration.OpenApiConfiguration.java`. Además, para que registre las diferentes APIs, se añade al `ratingController.java` el `@Tag()` de `io.swagger.v3.oas.annotations.tags.Tag`.

En el frontend se encuentra la llamada en `\src\pages\Swagger.tsx`. Asimismo, es accesible desde el botón agregado en frontend, visualizándose de la siguiente manera:

<img width="730" alt="image" src="https://github.com/user-attachments/assets/6e2756d1-31a8-4a5c-9e45-80e104d9c48f" />

![image](https://github.com/user-attachments/assets/c2a4d497-8a00-44c7-a647-93d2c9c298f9)

