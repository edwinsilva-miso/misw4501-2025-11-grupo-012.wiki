# Diseño Técnico

## Descripción

En la presente página se expondrán las vistas funcional, de información y despliegue, en donde se explicarán los diseños, puntos de sensibilidad y puntos de tradeoff para explicar las decisiones de arquitectura.

## Vista de Información.

### Diagrama

![ccp_modelos_v1-ccp-informacion drawio](https://github.com/user-attachments/assets/48be3414-94ff-4985-acb3-d127991f6d8a)
![image](https://github.com/user-attachments/assets/fe63307c-f051-4828-a4a1-867b59627890)

### Descripción

Dentro del flujo de información se pueden visualizar el uso de Backends For Frontends para centralizar los llamados de acuerdo a cada aplicación usada, ya sea webo móvil.

Las plataformas de mensajería se implementarion con la finalidad de desacoplar los servicios externos con los servicios de Clientes, Pedidos, Entregas, La IA de compras, pasarela de pagos e inventario. Servicios críticos del negocio en donde se espera que prevalezca la disponibilidad de dichos servicios.

## Vista funcional

### Diagrama

![ccp_modelos_v3-ccp-componentes drawio](https://github.com/user-attachments/assets/8dcd66d4-fd77-4aa8-9f9d-01a70af84e37)


### Descripción

Este modelo resuelve de cómo los componentes interactúan entre sí usando varias tácticas para garantizar integridad, disponibilidad y seguridad.

* Se decide configurar una capa de [Backend For Frontend](https://bff-patterns.com) para disponibiizar la aplicación de acuerdo a cada scope de ingreso (WebApp o Mobile), con esto el tráfico entrante se distribuye de manera más eficiente porque los llamados desde los clientes no se "cruzan" entre sí.

* Se configura un único acceso mediante un autorizador OAuth para la identificación de los usuarios, ya que tanto transportistas, clientes, vendedores y otros usuarios del sistema necesitan ser auteticados y autorizados de acuerdo a los niveles de acceso.

* Para transacciones con sistemas externos se pueden usar eventos de mensajes con información relacionada a pagos de pedidos e información de productos y pedidos para el cálculo de compras. Con esto se mejora la disponibilidad y facilidad de modificación, ya que son componentes aislados que no ofrecen dificultad para poder ser modificados, además de que se pueden escalar horizontalmente debido a su naturaleza de microservicios.


## Vista de Despliegue

### Diagrama

![ccp_modelos_v3-ccp-despliegue drawio](https://github.com/user-attachments/assets/0c9740c6-c8fc-4867-b288-a3bcd16af52a)


### Descripción

Para este apartado se usan las capacidades del proveedor de nube Google Cloud Platform para poder orquestar servicios mediante los Backend For Frondends, además de orquestar los microservicios que se usarán para plantear una solución escalable y disponible. También se utilizan colas de mensajes para tener comunicación asíncrona también. Estas tácticas se utilizan para favorecer la disponibilidad.

Las colas de mensajes se colocan en otro servidor para aumentar la disponibilidad. También se utiliza para desacoplar los microservicios de organizadores y eventos y los microservicios de empresas y servicios. Todo esto con el fin de aumentar la disponibilidad.



