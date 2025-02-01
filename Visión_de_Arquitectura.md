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

## Objetivos

### Objetivos de los Stakeholders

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

WIP

## Modelos

WIP
