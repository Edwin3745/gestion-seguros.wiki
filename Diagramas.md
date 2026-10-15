# Diagramas

## 1. Arquitectura hexagonal

<img width="1097" height="590" alt="arquitectura_hexagonal_seguros-Arquitectura hexagonal drawio" src="https://github.com/user-attachments/assets/99706485-2ab9-4c96-9858-0c7f2a0f842e" />


**Cómo leerlo:**
- **Adaptador de entrada** (`infraestructura.ui`): la vista JavaFX y el controlador reciben las acciones del usuario y llaman a los puertos de entrada.
- **Puertos de entrada** (`aplicacion.puerto.entrada`): interfaces de los casos de uso (crear, consultar, actualizar y eliminar seguro).
- **Servicios de aplicación** (`aplicacion.servicio`): implementan los casos de uso y aplican las reglas de negocio.
- **Dominio** (`dominio.modelo`): `Seguro`, `SeguroVida`, `SeguroVehiculo` y `Asegurado`. No depende de nada externo.
- **Puertos de salida** (`aplicacion.puerto.salida`): interfaces de los repositorios.
- **Adaptador de salida** (`infraestructura.persistencia`): repositorios JDBC y conexión a PostgreSQL.
- **Composición** (`vista.AppSeguros`): crea los objetos y los inyecta.

Todas las dependencias apuntan hacia el centro, así que se puede cambiar la interfaz o la base de datos sin modificar el dominio ni los casos de uso.

---

## 2. Modelo de clases UML 

<img width="602" height="452" alt="CLASE drawio" src="https://github.com/user-attachments/assets/cf6b62fb-2f60-437f-b5d9-741c5fa691c9" />


**Relaciones:**
- `SeguroVida` y `SeguroVehiculo` **heredan** de la clase abstracta `Seguro`.
- Un `Asegurado` tiene de **0 a muchos** seguros, y cada `Seguro` pertenece a **un** asegurado.