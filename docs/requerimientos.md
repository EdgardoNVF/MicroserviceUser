# Requerimientos Funcionales del Microservicio Usuarios

Dentro de este archivo se definen las funcionalidades principales del microservicio. 

## Atributos

- **id(long)**: Es una llave primaria para la identificación de cada usuario

- **name(String(50))**: Representa el nombre del usuario que debe de tener una longitud máxima de 50. 

- **surname(String(100))**: Representa el apellido del usuario que debe de tener una longitud máxima de 100. 

- **email(String(150))**: Representa el correo electrónico de nuestro usuario que debe de tener una longitud máxima de 150. 

- **address(String(200))**: Representa la dirección del usuario que debe de tener a longitud máxima de 200. 

## Requerimientos funcionales. 

- **Crear usuario**: Permite insertar un usuario en una base de datos. 

- **Buscar usuario**: Permite buscar un usuario por email. 

- **Actualizar usuario**: Actualizar un usuario por id.

- **Obtener todos los usuarios**: Mostrar todos los usuarios de la base de datos. 

- **Eliminar usuario**: Eliminar un usuario por id