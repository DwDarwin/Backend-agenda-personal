## Backend – DW NOTAS

### 1. Infraestructura y tecnologías

El backend de DW NOTAS está desarrollado con **Java y Spring Boot**, encargado de gestionar la lógica de negocio, 
procesar las solicitudes del frontend y administrar la información de los usuarios.

La infraestructura utiliza las siguientes tecnologías:

- **Java:** lenguaje de programación utilizado para desarrollar la lógica del servidor.
- **Spring Boot:** framework utilizado para construir el backend y exponer los servicios de la aplicación.
- **PostgreSQL:** sistema gestor de bases de datos relacional.
- **Neon:** plataforma utilizada para alojar la base de datos PostgreSQL.
- **API REST:** mecanismo de comunicación entre el frontend y el backend.

### 2. Arquitectura de la aplicación

DW NOTAS utiliza una arquitectura cliente-servidor. El frontend realiza solicitudes HTTP a través de la API REST, el 
backend procesa dichas solicitudes y se comunica con la base de datos para consultar, registrar, actualizar o eliminar 
información.

El flujo general de comunicación es:

**Frontend → API REST → Backend Spring Boot → PostgreSQL (Neon)**

### 3. Patrón de diseño y organización

El backend está organizado mediante una **arquitectura por capas**, que permite separar las responsabilidades de cada 
componente y facilitar el mantenimiento del código.

Las capas principales son:

- **Controller:** recibe las solicitudes HTTP y expone los endpoints de la API.
- **Service:** contiene la lógica de negocio y coordina las operaciones.
- **Repository:** gestiona el acceso y las operaciones sobre la base de datos.
- **Model:** representa las entidades y estructuras de datos de la aplicación.
- **DTO:** permite transferir información entre las diferentes capas y el cliente, evitando exponer directamente las 
- entidades cuando no es necesario.

### 4. Modelo de datos

La aplicación utiliza un modelo de base de datos relacional implementado en PostgreSQL.

Las principales entidades son:

- **Usuarios:** almacena la información de las cuentas registradas.
- **Materias:** almacena las materias asociadas a cada usuario.
- **Actividades:** almacena las actividades académicas y su información correspondiente.

Las relaciones principales son:

- Un usuario puede tener varias materias.
- Un usuario puede registrar varias actividades.
- Una materia puede estar asociada a varias actividades.

### 5. Seguridad

El backend de DW NOTAS implementa un sistema de autenticación basado en JWT (JSON Web Token), 
integrado con Spring Security, para proteger los recursos de la aplicación y controlar el acceso de los usuarios.

**Autenticación mediante JWT**
El proceso de autenticación funciona de la siguiente manera:

- El usuario proporciona sus credenciales desde el frontend.
- El backend valida las credenciales recibidas.
- Si la autenticación es correcta, se genera un token JWT.
- El frontend utiliza el token para realizar solicitudes a los endpoints protegidos.
- El backend valida el token recibido antes de permitir el acceso a los recursos.

**Control de acceso**

- Los endpoints protegidos requieren una autenticación válida.
- La identidad del usuario se utiliza para controlar el acceso a sus recursos.
- Cada usuario administra sus propias materias y actividades, evitando que pueda acceder a la información perteneciente a 
- otras cuentas.
- Spring Security gestiona la protección de los endpoints y el contexto de autenticación.