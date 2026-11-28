# Arquitectura del sistema de inventario

## Arquitectura por capas

- **Presentación:** `ProductoControlador` recibe solicitudes HTTP y entrega datos a las vistas Thymeleaf.
- **Vistas:** `productos.html` lista productos y `formulario.html` permite registrar/editar.
- **Lógica de negocio:** `ProductoServicio` coordina las operaciones del inventario.
- **Acceso a datos:** `ProductoRepositorio` extiende `JpaRepository` para persistencia.
- **Modelo:** `Producto` representa la entidad persistida en la tabla `producto`.
- **Base de datos:** MySQL, esquema `tech_kun`.

## Flujo principal

Navegador → ProductoControlador → ProductoServicio → ProductoRepositorio → MySQL.
La respuesta vuelve al controlador y se representa con Thymeleaf.

## Tecnologías

Java 21, Spring Boot, Spring MVC, Spring Data JPA, Thymeleaf, Maven y MySQL Connector/J.
IDE utilizado por el aprendiz: Visual Studio Code (según el proceso de desarrollo reportado).

## Seguridad y limitaciones verificadas

La configuración recibida mantiene la contraseña de MySQL en la variable de entorno `MYSQL_PASSWORD`, evitando escribirla directamente en `application.properties`. Sin embargo, el código recibido no incluye autenticación ni autorización de usuarios. Para un despliegue real se recomienda Spring Security, roles, contraseñas cifradas, validación de entradas, HTTPS y protección CSRF. No se debe presentar esa seguridad recomendada como una función ya implementada.
