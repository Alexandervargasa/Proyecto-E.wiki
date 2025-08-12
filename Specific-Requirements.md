# Specific Requirements

## 3.1 Functions
- El sistema permitirá crear una cuenta como comprador o vendedor (dependiendo del tipo de cuenta que se cree, tendrá diferentes espacios informativos).
- El sistema permitirá que el vendedor agregue un producto con nombre, descripción, precio, categoría y foto.
- El sistema generará recompensas a los clientes que compren a un vendedor. (Recompensas que hace el mismo vendedor, como descuentos especiales en sus productos o combos).
- Sistema de puntos canjeables.

## 3.2 Usability requirements
- Interfaz intuitiva y responsive.
- Carga de imágenes optimizada.
- Menos de 3 clics para encontrar un producto.
- Tiempo de respuesta menor a 2 segundos.

## 3.3 Logical database requirements
**Usuarios** (id, nombre, correo, tipo, puntos)  
**Productos** (id, id_vendedor, nombre, categoría, precio, descripción, foto)  
**Ventas** (id, id_comprador, id_producto, fecha, monto)  
**Recompensas** (id_usuario, puntos_acumulados, puntos_canjeados)

## 3.4 Constraints
- Debe cumplir con la Ley de protección de datos de Colombia.
- El servidor debe estar alojado en un hosting con soporte SSL.
- El sistema debe manejar un máximo de 200 usuarios concurrentes en la versión inicial.
