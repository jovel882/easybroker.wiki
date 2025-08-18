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

### Eventos actuales.

#### User

##### UserFirstDepositEvent
Acción de un nuevo usuario realizando su primer depósito exitoso en la plataforma.

![UserFirstDepositEvent.jpg](https://drive.google.com/uc?export=view&id=1UFWJWJvRTO0wJ8VZwtUrvltIyX_UWINF)
![UserFirstDepositEvent2.jpg](https://drive.google.com/uc?export=view&id=10Xulv_xJgi6R_rZkFv_-ZFFyVFvtf8BR)
![UserFirstDepositEvent3.jpg](https://drive.google.com/uc?export=view&id=1_uHJx1X3r67Q-fbC2cTc0UkMzZY1FBcg)
![UserFirstDepositEvent4.jpg](https://drive.google.com/uc?export=view&id=1MoEULJsvVgZJD1pWM33PWz1GPyo3oN3i)

##### UserLoginEvent
Acción de un usuario iniciando sesión en su cuenta.

![UserLoginEvent.jpg](https://drive.google.com/uc?export=view&id=1d1yMf-P9pe6QilyFOd6W_Gde01ZqAGSc)

##### UserPasswordChangeEvent
Acción de realizar cambio de contraseña, desde el panel de usuario sección Seguridad.

![UserPasswordChangeEvent.jpg](https://drive.google.com/uc?export=view&id=15IJuWK5bwxKv5ja0h7WCU5MOVFJrcNMl)
![UserPasswordChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1L05KtRG_sxqiPkuDJXNN5xZbI1SMFdn-)

##### UserRegistrationEvent
Acción de realizar el registro exitoso.

![UserRegistrationEvent.jpg](https://drive.google.com/uc?export=view&id=1yTPz8exWwGTOUzzdum2AJmVV-r6tBuwT)
![UserRegistrationEvent2.jpg](https://drive.google.com/uc?export=view&id=1BGP8iJD3t-3hZMUu_SbvD_Bq73x0WeLi)
![UserRegistrationEvent3.jpg](https://drive.google.com/uc?export=view&id=1_dLXjBMfof2WZaadh4BCzJfABVcyjHyc)

##### UserSessionAlertChangeEvent
Acción de habilitar o deshabilitar Alertas de sesión. Desde el panel de usuario, sección Juego Responsable.

![UserSessionAlertChangeEvent.jpg](https://drive.google.com/uc?export=view&id=1Aci6sex9X4cD8LoVsyPNZzeeeSmnP3s-)
![UserSessionAlertChangeEvent.jpg](https://drive.google.com/uc?export=view&id=1z2hWQL31KfNY3WwDaLI2zLUTr2-5AdCh)

##### UserSessionLimitChangeEvent
Acción de activar límite de sesión y/o hacerlo mas restrictivo disminuyendo su valor, Desde el panel de usuario, sección Juego Responsable.

##### UserSessionLimitChangeDelayedEvent
Acción de aumentar el tiempo de límite de sesión y hacerlo menos restrictivo, Desde el panel de usuario, sección Juego Responsable. Se aplica con una espera o delay de 24 horas.

##### UserSpendingLimitsChangeEvent
Acción de aplicar un límite de gasto y/o hacerlo mas restrictivo disminuyendo su valor, desde el panel de usuario sección juego responsable.

##### UserSpendingLimitsChangeDelayedEvent
Acción de aumentar el límite de gasto y hacerlo menos restrictivo, desde el panel de usuario sección juego responsable. Se aplica con una espera o delay de 24 horas.

##### UserUpdateEvent
Acción de actualizar el perfil, desde el panel de usuario, sección Perfil.

#### Casino

##### CasinoBetEvent
Acción de realizar una apuesta en casino slots. Esto implica seleccionar un juego, elegir un monto de apuesta y confirmar la apuesta.

##### CasinoRefundEvent
Acción o escenario donde una apuesta de casino es reembolsada al usuario.

##### CasinoWinEvent
Acción de obtener ganancia en un juego de casino slot.

##### CasinoWinRollbackEvent
Acción escenario donde una ganancia previamente otorgada en un juego de casino es revertida.

#### LiveCasino

##### LiveCasinoBetEvent
Acción de realizar una apuesta en casino en vivo.

##### LiveCasinoRefundEvent
Acción o escenario donde una apuesta de casino en vivo es reembolsada al usuario.

##### LiveCasinoWinEvent
Acción de obtener ganancia en un juego de casino en vivo.

#### PaymentMethods

##### DepositEvent
Acción de realizar un depósito y que sea exitoso.

##### WithdrawalEvent
Acción de solicitar un retiro.

#### Racebook

##### RacebookBetEvent
Acción de realizar una apuesta en hipismo.

##### RacebookRefundEvent
Acción o escenario donde una apuesta en hipismo es reembolsada al usuario.

##### RacebookWinEvent
Acción de obtener ganancia en una apuesta de hipismo.

#### Sportsbook

##### SportsbookBetEvent
Acción de realizar una apuesta deportiva.

##### SportsbookCashoutEvent
Acción de realizar una apuesta y luego hacer cashout.

##### SportsbookLossEvent
Acción de realizar apuesta deportiva y perder.

##### SportsbookRefundEvent
Acción o escenario donde una apuesta deportiva es reembolsada al usuario.

##### SportsbookWinEvent
Acción de realizar una apuesta deportiva y ganar.


## Eventos de Frontend.

![Response.jpg](https://drive.google.com/uc?export=view&id=1G8QZ1GiUPf4P4Dsh07uWauyhxMFpP35o)
