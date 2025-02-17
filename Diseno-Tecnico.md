# Diseño Técnico

## Descripción

En la presente página se expondrán las vistas funcional, de información y despliegue, en donde se explicarán los diseños, puntos de sensibilidad y puntos de tradeoff para explicar las decisiones de arquitectura.

## Vista de Información.

En esta vista se exponen todos los participantes del proyecto en curso, de cómo se relacionan y cómo intercambian información.

### Diagrama



### Descripción



## Vista funcional

### Diagrama

![ccp_modelos_v2-ccp-componentes drawio](https://github.com/user-attachments/assets/536ae988-7bdf-4729-8c3a-60f67b92b055)

### Descripción

Este modelo resuelve de cómo los componentes interactúan entre sí usando varias tácticas para garantizar integridad, disponibilidad y seguridad.

* Se decide configurar una capa de [Backend For Frontend](https://bff-patterns.com) para disponibiizar la aplicación de acuerdo a cada scope de ingreso (WebApp o Mobile), con esto el tráfico entrante se distribuye de manera más eficiente porque los llamados desde los clientes no se "cruzan" entre sí.

* Se configura un único acceso mediante un autorizador OAuth para la identificación de los usuarios, ya que tanto transportistas, clientes, vendedores y otros usuarios del sistema necesitan ser auteticados y autorizados de acuerdo a los niveles de acceso.

* Para transacciones con sistemas externos se pueden usar eventos de mensajes con información relacionada a pagos de pedidos e información de productos y pedidos para el cálculo de compras. Con esto se mejora la integridad de la información y los tiempos de respuesta, ya que son eventos asíncronos que pueden suceder en simultáneas veces.


## Vista de Despliegue

### Diagrama

![ccp_modelos_v2-ccp-despliegue drawio](https://github.com/user-attachments/assets/c2a36217-d425-478b-943c-27ff21eb64fb)

### Descripción

Para este apartado se usan las capacidades del proveedor de nube Google Cloud Platform para poder orquestar servicios mediante los Backend For Frondends, además de orquestar los microservicios que se usarán para plantear una solución escalable y disponible. También se utilizan colas de mensajes para tener comunicación asíncrona también. Estas tácticas se utilizan para favorecer la disponibilidad.

Las colas de mensajes se colocan en otro servidor para aumentar la disponibilidad. También se utiliza para desacoplar los microservicios de organizadores y eventos y los microservicios de empresas y servicios. Todo esto con el fin de aumentar la disponibilidad.



