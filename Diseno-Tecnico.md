# Diseño Técnico

## Descripción

En la presente página se expondrán las vistas funcional, de información y despliegue, en donde se explicarán los diseños, puntos de sensibilidad y puntos de tradeoff para explicar las decisiones de arquitectura.

## Vista de Información.

En esta vista se exponen todos los participantes del proyecto en curso, de cómo se relacionan y cómo intercambian información.

### Diagrama

<img width="649" alt="Screenshot 2025-02-02 at 2 00 47 PM" src="https://github.com/user-attachments/assets/859c4585-e2c6-4f56-8d57-a6fc82df06a5" />

### Descripción

Dentro de la definición del modelo para exponer la información se identificaron las siguientes entidades:

* Pedido: encargado de gestionar toda la información relacionada con el pedido en cuanto a quién lo realiza, qué productos están relacionados con el pedido, fechas de pedido y entrega. Además se relaciona con las rutas de entrega de la operación para que dicho pedido pueda ser rastreado.

* DetallePedido: encargado de almacenar la información del detalle de cada pedido, relacionado directamente con Pedido y Producto.

* Producto: encargado de gestionar la información del producto que la comercializadora compra y distribuye.

* Inventario: encargado de gestionar la información del inventario de cada producto que se realiza en el momento de su almacenamiento.

* Bodega: entidad que gestiona la información de una bodega, la cual es la encargada de almacenar el inventario de productos.

* Cliente: entidad que identifica un cliente dentro del sistema.

* Vendedor: entidad que identifica un vendedor de la comercializadora dentro del sistema.

* Fabricante: o Proveedor, entidad que gestiona la información de un proveedor de productos dentro de la comercializadora.

* RutaEntrega: entidad que abstrae la ruta de las entregas para cada pedido realizado.

* Transportador: entidad que identifica a un transportador dentro del sistema.

### Puntos de sensibilidad

* La información se encuentra organizada desde la principal entidad que es Pedido, lo cual a partir de allí se desencadena las diferentes relaciones que tienen en el flujo de información para poder realizar actividades del negocio.

### Puntos de tradeoff

* La decisión de utilizar patrones como database-per-service puede incurrir en falta de integridad de la información, por lo cual se debe tener extremo cuidado con las estrategias de compensación de información en el momento de realizar transacciones.

## Vista funcional

### Diagrama

![ccp_modelos_v2-ccp-componentes drawio](https://github.com/user-attachments/assets/536ae988-7bdf-4729-8c3a-60f67b92b055)

### 

## Vista de Despliegue

### Diagrama

![ccp_modelos_v2-ccp-despliegue drawio](https://github.com/user-attachments/assets/c2a36217-d425-478b-943c-27ff21eb64fb)
