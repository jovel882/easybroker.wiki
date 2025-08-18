# Eventos
A continuación encontrara la documentación referente al manejo de eventos en `site`, actualmente esta separado en:

## Eventos de Backend.
Son lo eventos gestionados en el Backend y están bajo las funcionalidades de Laravel de [Eventos](https://laravel.com/docs/events) con la arquitectura basada en POO para lograr encapsular y reutilizar funcionalidades.

Las partes mas relevantes son:

### Data para eventos.
Bajo el path `app\EventsData` esta ubicadas las clases que definen la data necesaria para despachar los eventos.

#### Elementos Base
* BaseEventData.php: Clase base abstracta desde la cual hacer extender las demás clases de data para eventos con métodos en común y reutilizables.
* UserEventData.php: Clase base abstracta que extiende de `BaseEventData` y que esta destinada a ser extendida por las clases de data para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.
* EventDataInterface.php: Interface para hacer cumplir con el contrato por parte de cualquier clase de data para eventos.

### Eventos
Bajo el path `app\Events` esta ubicadas las clases que definen los eventos.

#### Elementos Base
* BaseQueuedEvent.php: Clase base abstracta desde la cual hacer extender las demás clases de eventos con métodos y atributos en común, reutilizables. Se encarga de obtener y setear los valores de `domain`, `datetime` y `locale`.
A descarta la definición del método abstracto `broadcastAs` que en el flujo normal de laravel define el nombre del canal broadcast para propagar el evento, pero que por ahora en nuestro caso solo define el nombre estándar para darle al evento.
* UserQueuedEvent.php: Clase base abstracta que extiende de `BaseQueuedEvent` y que esta destinada a ser extendida por las clases para eventos que cuenten con relación con la entidad de `Usuario`.

### Service Provider
En el `app\Providers\EventServiceProvider.php` se definen los suscriptores que se utilizan y estan activos en el flujo de envió de eventos en el atributo `subscribe`.

### Subscribers
Se usan los suscriptores de eventos para poder aprovechar la naturaleza de esto y bajo una misma clase encapsular el trabajo hacia varios eventos que puedan llegara a tener sentido que convivan juntos. Estos están bajo el path `app\Listeners` y el sufijo `Subscriber`.

### Enum
En el path `app\Services\Shared\SendEvents` se encuentra la clase [Events.php](https://github.com/micasino/site/blob/master/app/Services/Shared/SendEvents/Events.php) que sirve como enum para:
* Aloja todos los nombres de los eventos, usados por ejemplo en los métodos `broadcastAs` de las clases de los eventos.
* Mapea estos nombres de eventos con su clase de evento correspondiente para poder ser registradas en los subcribers.
