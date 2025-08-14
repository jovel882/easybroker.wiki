# Eventos
A continuación encontrara la documentación referente al manejo de eventos en `site`, actualmente esta separado en:

## Eventos de Backend.
Son lo eventos gestionados en el Backend y están bajo las funcionalidades de Laravel de [Eventos](https://laravel.com/docs/events) con la arquitectura:

### Data para eventos.
Bajo el path `app\EventsData` esta ubicadas las clases que definen la data necesaria para despachar los eventos.

#### Elementos Base
Existen los siguiente elementos base:
* BaseEventData.php: Clase base abstracta desde la cual hacer extender las demás clases de data para eventos con métodos en común y reutilizables.
* UserEventData.php: Clase base abstracta que extiende de `BaseEventData` y que esta destinada a ser extendida por las clases de data para eventos que cuenten con relación con la entidad de `Usuario`.
* EventDataInterface.php: Interface para hacer cumplir con el contrato por parte de cualquier clase de data para eventos.

#### Clases

