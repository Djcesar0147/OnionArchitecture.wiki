Welcome to the OnionArchitecture wiki!

La arquitectura de capas permite reducir el acoplamiento entre componentes para un alto rendimiento y escalabilidad.

Jeffrey Palermo introdujo la Onion Architecture para proporcionar una mejor manera de crear aplicaciones en la perspectiva de una mejor capacidad de prueba, mantenibilidad y confiabilidad

Rompe el paradigma de 3 capas la cual tiene el inconveniente de tener alto acoplamiento lo cual la hace menos flexible

## Modelo 3 capas (Poco escalable)
![Modelo de 3 Capas](https://www.codeproject.com/KB/dotnet/853950/image1.PNG)

## Modelo Onion (Alta escalabilidad)
![Modelo Onion](https://www.codeguru.com/wp-content/uploads/2021/07/Onion1.png)

## -Capa de dominio
Es el centro de la arquitectura. Contiene todas las entidades de dominio las cuales no tienen ningún tipo de dependencias. Son planos sin una lógica de código masiva o compleja.

## -Servicios de dominio
Define las interfaces necesarias para permitir almacenar y recuperar objetos

## -Servicios de Aplicación
Abre la puerta al corazón de la cebolla. Aquí se implementan las interfaces para brindar la funcionalidad al anillo externo (UI, Infraestructura y Test)

## -UI, Infraestructura y Tests
Es el aro exterior para los componentes que cambian con mayor frecuencia, este anillo tiene una implementación para le principio de inyección de dependencias

## NOTA:
En este proyecto se implementa la estructura para trabajar con los siguientes patrones

**Mediator Pattern** el cual sugiere que no debe existir comunicación directa entre componentes ya que se desea sean independientes entre si. El mediador es el encargado de redirigir las llamadas a los componentes apropiados.

**CQRS Pattern** Separa las operaciones de lectura y escritura

