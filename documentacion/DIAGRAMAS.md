# Diagramas de la solución

## Diagrama de clases (PlantUML)
```plantuml
@startuml
class Producto {
  - Integer id
  - String nombre
  - String descripcion
  - Double precio
  - Integer cantidad
}
interface ProductoRepositorio {
  + save(Producto)
  + findAll()
  + findById(Integer)
  + deleteById(Integer)
}
class ProductoServicio {
  + guardar(Producto)
  + listar()
  + buscarPorId(Integer)
  + eliminar(Integer)
}
class ProductoControlador {
  + listar(Model)
  + nuevo(Model)
  + guardar(Producto)
  + editar(Integer, Model)
  + eliminar(Integer)
}
ProductoServicio --> ProductoRepositorio
ProductoRepositorio ..> Producto
ProductoControlador --> ProductoServicio
@enduml
```

## Diagrama de componentes (PlantUML)
```plantuml
@startuml
[ navegador / usuario ] --> [ vistas Thymeleaf ]
[ vistas Thymeleaf ] --> [ ProductoControlador ]
[ ProductoControlador ] --> [ ProductoServicio ]
[ ProductoServicio ] --> [ ProductoRepositorio ]
[ ProductoRepositorio ] --> database "MySQL: tech_kun"
@enduml
```

## Diagrama de paquetes
```plantuml
@startuml
package com.techkun.inventario {
  package controlador { [ProductoControlador] }
  package servicio { [ProductoServicio] }
  package repositorio { [ProductoRepositorio] }
  package modelo { [Producto] }
}
[ProductoControlador] --> [ProductoServicio]
[ProductoServicio] --> [ProductoRepositorio]
[ProductoRepositorio] --> [Producto]
@enduml
```
