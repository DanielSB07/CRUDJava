# CRUDJava

## Descripción del proyecto

CRUDJava es una aplicación desarrollada en Java utilizando Spring Boot, orientada a la implementación de operaciones CRUD (Create, Read, Update y Delete), que permiten gestionar información mediante una estructura organizada de desarrollo backend.

El proyecto utiliza Spring Web para desarrollar la capa web de la aplicación y Maven para administrar las dependencias, configuración y proceso de construcción.

Su estructura permite trabajar con los fundamentos del desarrollo de aplicaciones Java, la organización de componentes y la creación de servicios web mediante Spring Boot.

## Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| Java 17 | Lenguaje de programación principal. |
| Spring Boot 3.3.3 | Framework para el desarrollo de aplicaciones Java. |
| Spring Web | Desarrollo de funcionalidades y servicios web. |
| Apache Maven | Administración de dependencias y construcción del proyecto. |
| Tomcat | Servidor web integrado y soporte de despliegue. |
| JUnit / Spring Boot Test | Herramientas para pruebas de la aplicación. |
| Git y GitHub | Control de versiones y alojamiento del código fuente. |

## Estructura del proyecto

```text
CRUDJava/
│
├── .github/
│   └── workflows/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │
│   └── test/
│       └── java/
│
├── target/
│
├── HELP.md
├── LICENSE
├── README.md
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Requisitos previos

Para ejecutar el proyecto se requiere:

- Java Development Kit (JDK) 17.
- Apache Maven o el Maven Wrapper incluido en el repositorio.
- Un entorno de desarrollo compatible con Java, como IntelliJ IDEA, Eclipse o Visual Studio Code.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/DanielSB07/CRUDJava.git
```

### 2. Ingresar al directorio

```bash
cd CRUDJava
```

### 3. Ejecutar la aplicación

En Windows:

```bash
mvnw.cmd spring-boot:run
```

En Linux o macOS:

```bash
./mvnw spring-boot:run
```

También es posible ejecutar el proyecto desde el entorno de desarrollo mediante la clase principal de Spring Boot.

### 4. Acceder a la aplicación

Una vez iniciado el servidor, la aplicación estará disponible localmente en:

```text
http://localhost:8080
```

La disponibilidad de rutas y funcionalidades dependerá de los controladores implementados en el proyecto.

## Construcción del proyecto

Para compilar y empaquetar la aplicación:

```bash
mvnw.cmd clean package
```

El archivo generado estará ubicado en el directorio `target/`.

## Arquitectura y funcionamiento

El proyecto utiliza Spring Boot como base para estructurar la aplicación backend.

Spring Web permite implementar controladores y gestionar solicitudes HTTP, mientras que Maven facilita la administración de las bibliotecas necesarias para el funcionamiento del sistema.

La estructura del proyecto separa el código principal, los recursos de configuración y los archivos destinados a pruebas, favoreciendo la organización y el mantenimiento del software.

## Objetivo del proyecto

Desarrollar una aplicación basada en Java y Spring Boot que permita aplicar los conceptos fundamentales de las operaciones CRUD, la programación backend, la gestión de solicitudes web y la organización de proyectos mediante herramientas del ecosistema Java.
