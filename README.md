# Team Time — Gestión de horarios

Proyecto final del módulo **M03 Programación** del CFGS **Desarrollo de Aplicaciones Multiplataforma (DAM)**, entregado en mayo de 2023.

Aplicación de escritorio para el departamento de RRHH de un parque de atracciones (caso **PortAventura**). El parque tiene zonas de trabajo de dos tipos, atracciones y restaurantes, y RRHH necesita dar de alta al personal, crear turnos y asignarlos sin que un empleado quede solapado en dos sitios a la vez.

El código es el de la entrega académica (controladores JavaFX, vistas FXML y acceso JDBC). Este README explica el contexto, los diagramas y cómo arrancarlo.

## Stack

- Java 11
- JavaFX y FXML (Maven, `javafx-maven-plugin`)
- MySQL / MariaDB, base `bd_portaventura`
- Reglas de negocio en la base de datos, no solo en la pantalla: los triggers `repetir_horario` y `solapar_horarios`

## Arquitectura

`App` carga el FXML y guarda la `Connection` que abre el login. Cada pantalla habla con una clase `GestioDades*` por JDBC. Esas clases devuelven objetos del paquete `model.classes`. La URL de MySQL está fijada en `Connexio`.

```mermaid
flowchart TB
    subgraph pantallas [JavaFX]
        fxml[Vistas FXML]
        ctrl[Controladores]
    end
    subgraph dominio [model]
        gestio[GestioDades]
        clases[Clases de dominio]
    end
    conexion[Connexio]
    db[(MariaDB bd_portaventura)]

    fxml --> ctrl
    ctrl --> gestio
    gestio --> clases
    gestio --> conexion
    conexion --> db
```

Las consultas están repartidas así:

| Clase JDBC | La usa |
| --- | --- |
| `GestioDadesCrearYAsignar` | Crear un horario y asignar empleados |
| `GestioDadesVisualitzar` | Consultar y borrar horarios. La lista de zonas la pide a `GestioDadesCrearYAsignar` |
| `GestioDadesEmpleados` | Ficha del empleado y sus turnos |
| `GestioDadesDatosEmpleado` | Alta y edición de empleados |
| `GestioDadesDatosAtraccion` | Alta y edición de atracciones |
| `GestioDadesDatosRestaurantes` | Alta y edición de restaurantes |

## Navegación

El login comprueba el usuario y la contraseña contra MySQL. Si la conexión abre, entra en Crear. Desde el menú se salta entre las cinco pantallas de gestión. Datos es la que abre los tres formularios de alta.

```mermaid
flowchart TD
    inici[Inici]
    crear[Crear horario]
    asignar[Asignar empleados]
    ver[Visualizar horarios]
    emp[Empleados]
    datos[Datos]
    altaA[Crear atraccion]
    altaR[Crear restaurante]
    altaE[Crear empleado]

    inici -->|conexion abierta| crear
    crear --- asignar
    crear --- ver
    crear --- emp
    crear --- datos
    datos --> altaA
    datos --> altaR
    datos --> altaE
```

| Pantalla | Clase | Para qué sirve |
| --- | --- | --- |
| Inicio | `Inici` | Pide usuario y contraseña de MySQL y abre la conexión |
| Crear | `Crear` | Alta de un horario ligado a una atracción o a un restaurante |
| Asignar | `Asignar` | Busca un horario y le asigna uno o varios empleados |
| Visualizar | `Visualizar` | Consulta los horarios de una zona y permite borrarlos |
| Empleados | `Empleados` | Ficha del empleado, sus turnos y quitar una asignación |
| Datos | `Ingresar_Datos` | Entra a las altas de empleados, atracciones y restaurantes |

El botón de ayuda abre el HTML de `src/main/resources/m03/projectefinalpa/web/`, la memoria del proyecto con el contexto y el diagrama entidad-relación original.

## Dominio

Atracción y restaurante son las dos zonas de trabajo. Un horario apunta a una zona y puede tener varios empleados.

```mermaid
classDiagram
    class ZonaTrabajo {
        nombre
        ubicacion
    }
    class Atraccio {
        descripcion
        tipo
        alturaminima
    }
    class Restaurant {
        tipoComida
        descripcion
    }
    class Horari {
        id
        fecha_inici
        fecha_fin
    }
    class EmpleadosClass {
        dni
        nombre
        categoria
        email
    }

    ZonaTrabajo <|-- Atraccio
    ZonaTrabajo <|-- Restaurant
    Horari --> ZonaTrabajo : zona
    ZonaTrabajo o-- Horari : listaHorarios
    Horari o-- EmpleadosClass : empleados
```

## Base de datos

El volcado está en `src/main/resources/m03/projectefinalpa/web/imagenesWeb/bd_portaventura.sql`.

Un horario guarda las dos claves de zona, `nombreAtr` y `nombreRes`, y las dos aceptan nulo. En la aplicación se rellena una: o la atracción o el restaurante. Borrar una zona, un horario o un empleado arrastra las filas hijas (`ON DELETE CASCADE`).

```mermaid
erDiagram
    ATRACCION |o--o{ HORARIO : nombreAtr
    RESTAURANTE |o--o{ HORARIO : nombreRes
    HORARIO ||--o{ ASIGNACION : idHorario
    EMPLEADO ||--o{ ASIGNACION : dniEmpleado

    ATRACCION {
        varchar nombre PK
        text descripcion
        varchar tipo
        int alturaminima
        varchar ubicacion
    }
    RESTAURANTE {
        varchar nombre PK
        varchar tipoComida
        varchar ubicacion
        text descripcion
    }
    EMPLEADO {
        varchar dni PK
        varchar nombre
        varchar direccion
        varchar telefono
        varchar email
        varchar categoria
        blob foto
    }
    HORARIO {
        int id PK
        datetime fecha_inicio
        datetime fecha_fin
        varchar nombreAtr FK
        varchar nombreRes FK
    }
    ASIGNACION {
        int idHorario PK
        varchar dniEmpleado PK
    }
```

Hay dos triggers, los dos `BEFORE INSERT`:

- `repetir_horario` rechaza un turno con la misma franja y la misma zona. El mensaje es `Horario ya creado`.
- `solapar_horarios` rechaza asignar a un empleado un turno que pisa otro que ya tiene. El mensaje es `El empleado ya está asignado en otro horario en la misma fecha.`

```mermaid
sequenceDiagram
    actor RRHH
    participant Pantalla
    participant JDBC as GestioDades
    participant DB as MariaDB

    RRHH->>Pantalla: guarda un horario
    Pantalla->>JDBC: insert horario
    JDBC->>DB: INSERT
    alt misma zona y misma franja
        DB-->>Pantalla: trigger repetir_horario
    else turno nuevo
        DB-->>Pantalla: horario creado
    end

    RRHH->>Pantalla: asigna un empleado
    Pantalla->>JDBC: insert asignacion
    JDBC->>DB: INSERT
    alt el empleado ya esta en esa franja
        DB-->>Pantalla: trigger solapar_horarios
    else franja libre
        DB-->>Pantalla: asignacion creada
    end
```

## Cómo ejecutarlo

Hace falta JDK 11, Maven y un MySQL o MariaDB en local.

1. Crear la base e importar el script:

```sql
CREATE DATABASE bd_portaventura CHARACTER SET utf8mb4 COLLATE utf8mb4_spanish_ci;
```

```bash
mysql -u root -p bd_portaventura < src/main/resources/m03/projectefinalpa/web/imagenesWeb/bd_portaventura.sql
```

2. Arrancar la aplicación:

```bash
mvn clean javafx:run
```

3. En la pantalla de inicio, escribir el usuario y la contraseña de MySQL. La URL de conexión está fijada a `jdbc:mysql://127.0.0.1:3306/bd_portaventura` en `Connexio`.

## Estructura

```text
src/main/java/m03/projectefinalpa/                 pantallas
src/main/java/m03/projectefinalpa/model/           conexión y consultas JDBC
src/main/java/m03/projectefinalpa/model/classes/   modelo de dominio
src/main/resources/m03/projectefinalpa/           FXML, estilos, imágenes y ayuda HTML
```

El paquete `m03.projectefinalpa` es el nombre del proyecto en el instituto: módulo 03, proyecto final, caso PortAventura.
