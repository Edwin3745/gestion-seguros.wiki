# Gestión de Seguros

Aplicación de escritorio para gestionar seguros, con operaciones CRUD (crear, consultar, actualizar y eliminar) sobre una base de datos relacional. Está construida con **JavaFX** y organizada con **arquitectura hexagonal**.

## Resumen de la aplicación
- Permite **crear, consultar, actualizar y eliminar seguros** desde una interfaz gráfica.
- Existen dos tipos de seguro: **Seguro de Vida** (beneficiario y parentesco) y **Seguro de Vehículo** (marca).
- Cada seguro pertenece a un **asegurado**. Los asegurados están predeterminados en la base de datos y un mismo asegurado puede tener varios seguros.
- Los datos se guardan en **PostgreSQL**.

## Tecnologías
| Tecnología | Uso |
|---|---|
| Java 17 | Lenguaje |
| JavaFX 21 (FXML) | Interfaz gráfica |
| Maven | Gestión de dependencias |
| PostgreSQL + JDBC | Base de datos relacional |
| draw.io | Diagramas |
| Visual Studio Code | IDE |

## Modelo de dominio
- **Seguro** (abstracta): número, fecha de expedición, valor y estado.
- **SeguroVida**: nombre del beneficiario y parentesco.
- **SeguroVehiculo**: marca.
- **Asegurado**: identificación, nombre y correo electrónico.

## Contenido de la wiki
- [Diagramas](Diagramas): arquitectura hexagonal y modelo de clases UML.
- [Video](Video): desarrollo y demostración de la aplicación.

## Repositorio
[Ver código fuente](https://github.com/CAMBIAR_USUARIO/CAMBIAR_REPOSITORIO)