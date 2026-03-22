Arquitectura

* Arquitectura del sistema

El backend de Organizapp fue desarrollado siguiendo una arquitectura por capas, la cual permite separar responsabilidades, facilitar el mantenimiento del código y mejorar la escalabilidad del sistema.

* Arquitectura general

El sistema está construido bajo un modelo de arquitectura en capas compuesto por los siguientes elementos:

- **Controller (Controladores)
- **Service (Servicios)
- **Repository (Repositorios)
- **Model (Entidades)
- **DTO (Data Transfer Objects)

Cada capa tiene una responsabilidad específica dentro del sistema.

* Capa de Controladores (Controller)

Esta capa se encarga de recibir las solicitudes HTTP desde el cliente y devolver las respuestas correspondientes.

* Funciones principales

- Exponer endpoints REST
- Validar datos de entrada
- Delegar la lógica de negocio a los servicios

* Ejemplos de endpoints

- GET /api/companies
- POST /api/companies
- GET /api/processes
- POST /api/processes

* Capa de Servicios (Service)

Contiene la lógica de negocio del sistema.

* Capa de Repositorios (Repository)

Encargada del acceso a la base de datos mediante JPA.

* Capa de Modelos (Model)

Define las entidades del sistema:

- Empresa
- Usuario
- Proceso
- Versión de proceso
- Nodo
- Flujo
- Comentario
- Rol
- Permiso
## Diagrama de relaciones del sistema

![Diagrama de relaciones](https://raw.githubusercontent.com/Optimizapp/WIKI-Optimizapp/main/diagrama%20de%20entidad-relacion.jpg)