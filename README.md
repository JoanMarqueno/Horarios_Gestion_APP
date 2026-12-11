# Team Time — Gestión de horarios

Proyecto final del módulo **M03 Programación** del CFGS **Desarrollo de Aplicaciones Multiplataforma (DAM)**, entregado en mayo de 2023.

Aplicación de escritorio para el departamento de RRHH de un parque de atracciones (caso **PortAventura**). El parque tiene zonas de trabajo de dos tipos, atracciones y restaurantes, y RRHH necesita dar de alta al personal, crear turnos y asignarlos sin que un empleado quede solapado en dos sitios a la vez.

El código es el de la entrega académica (controladores JavaFX, vistas FXML y acceso JDBC). Este README solo explica el contexto, el modelo y cómo arrancarlo.

## Stack

- Java 11
- JavaFX y FXML (Maven, `javafx-maven-plugin`)
- MySQL / MariaDB, base `bd_portaventura`
- Una regla de negocio en base de datos: el trigger `solapar_horarios` impide asignar a un empleado dos turnos que se pisen

## Qué hace cada pantalla

La navegación sale de `App`, que carga el FXML y guarda la `Connection` abierta en el login.

| Pantalla | Clase | Para qué sirve |
| --- | --- | --- |
| Inicio | `Inici` | Pide usuario y contraseña de MySQL y abre la conexión |
| Crear | `Crear` | Alta de un horario (entrada y salida) ligado a una atracción o a un restaurante |
| Asignar | `Asignar` | Busca un horario y le asigna uno o varios empleados |
| Visualizar | `Visualizar` | Consulta los horarios de una zona y permite borrarlos |
| Empleados | `Empleados` | Ficha del empleado, sus turnos y quitar una asignación |
| Datos | `Ingresar_Datos` | Mantenimiento de empleados, atracciones y restaurantes |

Cada zona de trabajo hereda de `ZonaTrabajo`: `Atraccio` (tipo y altura mínima) y `Restaurant` (tipo de comida). `EmpleadosClass` es la ficha (DNI, contacto, categoría y foto) y `Horari` el turno, con la zona y la lista de empleados.

El botón de ayuda abre el HTML de `src/main/resources/m03/projectefinalpa/web/`, donde está la memoria del proyecto (contexto, diagrama y esquema relacional).

## Modelo relacional

El volcado está en `src/main/resources/m03/projectefinalpa/web/imagenesWeb/bd_portaventura.sql`.

- **ATRACCION** (`nombre`, descripción, tipo, altura mínima, ubicación)
- **RESTAURANTE** (`nombre`, tipo de comida, ubicación, descripción)
- **EMPLEADO** (`dni`, nombre, dirección, teléfono, email, categoría, foto)
- **HORARIO** (`id`, fecha de inicio, fecha de fin, atracción o restaurante)
- **ASIGNACION** (`idHorario`, `dniEmpleado`)

Un horario pertenece a una sola zona. Una zona tiene muchos horarios. Un horario lo pueden cubrir varios empleados.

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
src/main/java/m03/projectefinalpa/          pantallas (controladores)
src/main/java/m03/projectefinalpa/model/    conexión y consultas JDBC
src/main/java/m03/projectefinalpa/model/classes/   modelo de dominio
src/main/resources/m03/projectefinalpa/    FXML, estilos, imágenes y ayuda HTML
```

El paquete `m03.projectefinalpa` es el nombre del proyecto en el instituto: módulo 03, proyecto final, caso PortAventura.
