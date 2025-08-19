# Mi Proyecto Maven

Este es un proyecto de ejemplo creado con Maven en Java. A continuación se presentan las instrucciones para compilar y ejecutar la aplicación.

## Estructura del Proyecto

```
mi-proyecto-maven
├── src
│   ├── main
│   │   └── java
│   │       └── App.java
│   └── test
│       └── java
│           └── AppTest.java
├── pom.xml
└── README.md
```

## Compilación

Para compilar el proyecto, navega a la raíz del proyecto y ejecuta el siguiente comando:

```
mvn clean install
```

Esto descargará las dependencias necesarias y compilará el código fuente.

## Ejecución

Una vez que el proyecto ha sido compilado, puedes ejecutar la aplicación con el siguiente comando:

```
mvn exec:java -Dexec.mainClass="App"
```

Asegúrate de que el archivo `App.java` contenga el método `main` adecuado para iniciar la aplicación.

## Pruebas

Para ejecutar las pruebas unitarias, utiliza el siguiente comando:

```
mvn test
```

Esto ejecutará las pruebas definidas en `AppTest.java` y mostrará los resultados en la consola.

## Dependencias

Las dependencias del proyecto están definidas en el archivo `pom.xml`. Asegúrate de revisar este archivo para conocer las bibliotecas utilizadas en el proyecto.# EXAMEN-PROYECTO
