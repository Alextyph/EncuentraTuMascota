# EncuentraTuMascota

### Objetivo

El proyecto busca desarrollar un sistema inteligente de monitoreo y ubicación para mascotas, compuesto por un collar ligero y pequeños sensores distribuidos en distintas áreas del hogar. Su función principal es registrar en qué habitaciones pasa más tiempo la mascota, qué zonas evita y cuál es su nivel de actividad diaria, transformando estos datos en mapas visuales fáciles de entender. Además, envía alertas si entra a zonas restringidas y cuenta con un rastreo GPS de respaldo que se activa automáticamente si sale de casa.

### Justificación
Los rastreadores comerciales actuales se enfocan únicamente en evitar extravíos en la calle, pero pierden precisión dentro de una vivienda y no ofrecen información sobre el bienestar cotidiano del animal. Un cambio repentino en la rutina de la mascota (como dejar de acercarse a un área habitual, aislarse o disminuir su movimiento) suele ser el primer síntoma de estrés (una de las principales causas de la agresividad de una mascota), dolor o enfermedad, y muchas veces pasa desapercibido o no darle la importancia debida. Este sistema resuelve ambas necesidades en una sola solución: brinda tranquilidad ante posibles escapes, intrusión a áreas prohibidas (como albercas si se tiene o un escape de la casa) y ofrece datos claros para cuidar de forma preventiva la salud y el comportamiento de la mascota.

### Funcionalidades principales

| Funcionalidad | Descripción |
| ----------- | ----------- |
| Rastreo de ubicación por zonas en interiores      | Verificar las estancia o paso de la mascota por una zona específica del espacio delimitado. |
| Rastreo automático en exteriores   | Verificar las estancia o paso de la mascota por una zona específica del espacio delimitado |
| Registro de actividades | Registrar el patrón de movimiento o estancia de la mascota |
| Notificaciones por ingreso a zonas prohibidas o abandono del hogar | Enviar notificaciones automáticas inmediatas cuando una mascota entre a una zona prohibida o abandone el hogar |
| Agregar multiples mascotas | Permite agregar múltiples mascotas a un mismo espacio. |

### Stack Tecnológico

Para el proyecto se espera utilizar las siguientes tecnologías:

| Tecnología      | Funcionalidad |
| ----------- | ----------- |
| Kotlin      | El lenguaje de programación que se utilizará para el frontend, es ideal para una aplicación Android. |
| Gradle   | Sistema de construcción que permite automatizar tareas como pruebas o compilaciones del proyecto. |
| Python | El lenguaje de programación que se utilizara para el backend, esto facilita la implementación de scikit-learn, también nos permitirá usar Fast API como framework centrado en el desarrollo de APIs. |
| Fast API | Framework que permite el uso de Python como lenguaje para backend. Se enfoca en el desarrollo de APIs para mantener una arquitectura modular. |
| Scikit-learn | Conjunto de herramientas especializadas en el análisis de datos predictivos, ideal para la detección de anomalías en las mascotas. |
| PostgresSQL | Motor de bases de datos moderna, que ofrece funcionalidad completa para consultas geográficas con PostGIS |
| Jetpack Compose | Framework oficial y moderno para el desarrollo de interfaces nativas en android, ideal considerando que la aplicación se limita al ecosistema android, sin consideración por una solución multiplataforma
| Docker y Docker-Compose | Con motivo de mantener la mantenibilidad y modularidad del proyecto, se planea integrar con docker y docker compose para el backend e IA. |

### Estructura del proyecto

A fecha del 20 de diciembre del 2026, únicamente se tiene definida la estructura para el frontend, que se desarrollará en kotlin utilizando Jetpack Compose como framework, siguiendo la estructura recomendada por Gradle. De forma general, la carpeta /src define el código fuente, y este se separa en el lenguaje a implementar, y dentro de esta la separación por paquetes, mientras que la carpeta test define las pruebas del proyecto conforme a los paquetes.

```
EncuentraTuMascota/
│
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
│
├── gradlew
├── gradlew.bat
│
├── src/
│   ├── main/
│   │   └── kotlin/
│   │       └── org/example/
│   │           └── App.kt
│   └── test/
│       └── kotlin/
│           └── org/example/
│               └── AppTest.kt
│
├── .gitignore
├── build.gradle.kts
└── settings.gradle.kts
```

#### Integrantes

Los colaboradores del proyecto son los siguientes:

* Juan Alexander Gerardo Gutierrez - Usuario: Alextyph
* Vazques Morales Jose Isidro - Usuario: isidro0603

#### Prototipo de alta fidelidad

Link del figma: https://www.figma.com/proto/4NiSnEHkZ6ZQf7nqJ0qwDA/Untitled?node-id=0-1&t=cEfpiW3ac9a14KBy-1
