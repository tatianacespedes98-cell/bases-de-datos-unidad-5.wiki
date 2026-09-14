1.2. Definiciones del modelo relacional en bases de datos
El modelo relacional es una forma de organizar y almacenar la información de una base de datos mediante tablas. Este modelo fue propuesto por Edgar Codd en 1970 y permite organizar los datos de una manera estructurada, donde las filas representan registros y las columnas representan los atributos de cada registro.

En el caso de NitroBikes, el modelo relacional permite organizar la información relacionada con los clientes, proveedores, productos, pedidos, empleados y ciudades. De esta manera, la información se encuentra distribuida en diferentes tablas que se relacionan entre sí mediante claves primarias y claves foráneas.

Dentro del modelo, una relación corresponde a cada una de las tablas que hacen parte de la base de datos, como producto, clientes, proveedores o pedidos. Por otra parte, una tupla corresponde a cada registro almacenado dentro de una tabla, por ejemplo, un cliente, un producto o un pedido específico. Los atributos son las columnas que describen las características de cada registro, como el nombre, precio o stock de un producto.

También se encuentra el concepto de dominio, que corresponde al conjunto de valores que puede tomar un atributo. Por ejemplo, un campo de tipo entero solamente puede almacenar valores numéricos enteros, mientras que un campo de tipo ENUM tiene una lista de valores previamente establecidos.

El grado corresponde a la cantidad de atributos o columnas que tiene una tabla. Por ejemplo, si una tabla cuenta con nueve columnas, su grado es nueve. La cardinalidad, por otro lado, hace referencia a la cantidad de registros que contiene una tabla en un momento determinado, como puede ser la cantidad de productos, clientes o pedidos registrados en la base de datos.

Llaves del modelo relacional
Las llaves también son una parte importante del modelo relacional, ya que permiten identificar los registros y establecer las relaciones entre las diferentes tablas. La llave primaria permite identificar de manera única cada registro de una tabla. En el modelo de NitroBikes se encuentran llaves primarias como id_producto en producto, id_pedido en pedidos, id_cedula en clientes y empleados, id_ciudad en ciudad e id_detalle_pedido en detalle_pedido.

La llave foránea es un atributo que permite relacionar una tabla con otra haciendo referencia a la llave primaria de la tabla relacionada. Por ejemplo, id_ciudad en clientes y proveedores permite relacionar estas tablas con ciudad. De igual manera, id_pedido e id_producto en detalle_pedido permiten relacionar el detalle con los pedidos y los productos.

Finalmente, en la tabla producto_proveedor se utiliza una llave primaria compuesta, debido a que está formada por dos atributos. La combinación de proveedores_id_nit y producto_id_producto permite identificar de manera única cada relación entre un proveedor y un producto, evitando que se registre dos veces la misma combinación.
<img width="671" height="284" alt="image" src="https://github.com/user-attachments/assets/c6a4d2c3-feae-428a-a316-752f08875740" />
