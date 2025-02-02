# Visión de Arquitectura

La visión de arquitectura para el proyecto "Compañía Comercializadora de Productos CCP" busca establecer una guía clara y coherente para el desarrollo y evolución del sistema. Este documento proporciona una descripción general de los componentes clave, las interacciones y las decisiones arquitectónicas que se tomarán para asegurar que el sistema cumpla con los requisitos de negocio y técnicos. A través de esta visión, se pretende alinear a todos los stakeholders y equipos de desarrollo en torno a una comprensión compartida de la arquitectura del sistema, facilitando así la toma de decisiones informadas y la gestión efectiva de riesgos y restricciones.

## Problema de negocio

* La compra de productos obedece al potencial de venta que tengan
  * Si compran una cantidad baja de un producto no se tendrán existencias para entregar a los clientes en un tiempo razonable
  * Si compran mucha cantidad, las bodegas estarán ocupadas con productos que no se venden, por lo cual no habrá movimiento de activos y productos perecederos se perderán

* En cuanto a ventas
  * Cada vendedor tiene una lista de productos con su respectivo inventario, pero esa lista puede estar desactualizada
  * Las transacciones se hacen en efectivo, lo cual puede considerarse un riesgo de dinero
  * No existe un proceso de pago unificado

* Gestión de inventarios

  * Falta de información en tiempo real del inventario disponible
  * Desconocimiento de cantidades exactas de productos
  * Falta de control sobre estado de productos y fechas de vencimiento
  * Oferta de productos sin inventario suficiente
  * Desaparición de productos en bodega

* Servicio al cliente 

  * Incumplimiento en tiempos de entrega
  * Entrega de productos equivocados
  * Entrega de productos en mal estado
  * Entrega de cantidades incorrectas
  * Pérdida de clientes hacia la competencia
  * Mala imagen ante los clientes

* Logística y distribución

  * Falta de planeación en las entregas
  * Rutas de entrega ineficientes
  * Asignación incorrecta de camiones para entregas
  * Control deficiente en la preparación de envíos

* Mercadeo

  * No aprovechamiento de información recolectada en campo
  * Falta de preparación para eventos especiales de alto consumo
  * Pérdida de oportunidades ante la competencia

* Seguridad de transporte

  * Altas pérdidas por mercancía robada
  * Riesgos de seguridad para conductores que manejan efectivo
  * Posible mal uso del dinero por parte de conductores

* Tecnología y herramientas

  * Fuerza de ventas sin herramientas adecuadas
  * Falta de sistemas de información necesarios
  * Ausencia de control en tiempo real

## Objetivos

* Crecer en el mercado un 3% anual por los siguientes 4 años.
* Reducir el número de inconformidades de entregas de los pedidos de los clientes en un 10% en los siguientes 2 años.
* Reducir pérdidas de productos perecederos al 60% en el siguiente año.

## Riesgos

* El tiempo es bastante limitado con respecto a las expectativas de CCP
* La inversión y recaudo de dinero depende de mostrar un prototipo al finalizar las 16 semanas.

## Restricciones

### De negocio

* La arquitectura del sistema debe ser diseñada en 8 semanas, con pruebas de concepto y experimentos de arquitectura
* El prototipo de la aplicación (versión inicial) debe ser desarrollada en 8 semanas, posteriores al diseño
* Las 16 semanas del proyecto no son modificables
* El equipo de trabajo no debe ser superior a 4 personas.

### De tecnología

* El servicio backend debe ser construido en Python/Flask
* La aplicación web debe ser construida bajo el framework Angular
* Inicialmente se construirá la aplicación móvil para usuarios Android
* La aplicación móvil será construida con Kotlin
* El proveedor de nube para el despliegue de la aplicación será Google Cloud Platform (GCP)
* El motor de base de datos será Postgresql
* La arquitectura debe ser orientada a microservicios

## Esfuerzo

El esfuerzo estimado para la ejecución de las actividades es de 16 semanas, de las cuales se desglosan los siguientes hitos:

* Semana 1 a 8: Diseño de la arquitectura del proyecto, planificación del proyecto y diseño de pruebas y plan de implementación.
* Semana 9 a 16: Construcción del prototipo, pruebas e implementación.

## Modelos

### Contexto

<img width="1429" alt="Screenshot 2025-02-02 at 2 01 21 PM" src="https://github.com/user-attachments/assets/08dabe7a-abce-411a-894c-6250cf645541" />

### Dominio

<img width="649" alt="Screenshot 2025-02-02 at 2 00 47 PM" src="https://github.com/user-attachments/assets/859c4585-e2c6-4f56-8d57-a6fc82df06a5" />

### Componentes

![ccp_modelos_v1-ccp-componentes drawio](https://github.com/user-attachments/assets/f237efdd-ef03-487c-a1e0-5bd8eacbf60f)

### Despliegue

![ccp_modelos_v1-ccp-despliegue drawio](https://github.com/user-attachments/assets/2210deb7-1648-47d9-91b0-49d8f0c22f54)



