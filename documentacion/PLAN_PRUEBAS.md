# Plan de pruebas

| ID | Módulo | Prueba | Resultado esperado |
|---|---|---|---|
| P-01 | Consulta | Abrir `/productos` | Se muestra la lista de productos |
| P-02 | Registro | Guardar un producto válido | El producto queda almacenado y aparece en la lista |
| P-03 | Edición | Modificar un producto existente | Se actualizan los datos |
| P-04 | Eliminación | Confirmar eliminación | Se elimina el producto mediante POST |
| P-05 | Servicio | Ejecutar `ProductoServicioTest` | Las operaciones delegan correctamente en el repositorio simulado |
| P-06 | Persistencia | Reiniciar aplicación y consultar | Los datos permanecen en MySQL |

Las pruebas automatizadas agregadas usan JUnit 5 y Mockito. Deben ejecutarse localmente con `mvnw.cmd test` o `mvn test` y adjuntar evidencia de su resultado real.
