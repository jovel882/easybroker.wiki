# Eventos
A continuación encontrara la documentación referente al manejo de eventos en `site`, actualmente esta separado en:

## Eventos de Backend.
Son lo eventos gestionados en el Backend y están bajo las funcionalidades de Laravel de [Eventos](https://laravel.com/docs/events) con la arquitectura basada en POO para lograr encapsular y reutilizar funcionalidades.

Las partes mas relevantes son:

### Data para eventos.
Bajo el path `app\EventsData` esta ubicadas las clases que definen la data necesaria para despachar los eventos.

#### Elementos Base
* [BaseEventData](https://github.com/micasino/site/blob/master/app/EventsData/BaseEventData.php): Clase base abstracta desde la cual hacer extender las demás clases de data para eventos con métodos en común y reutilizables.
* [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php): Clase base abstracta que extiende de `BaseEventData` y que esta destinada a ser extendida por las clases de data para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.
* EventDataInterface.php: Interface para hacer cumplir con el contrato por parte de cualquier clase de data para eventos.

#### Clases

> :bulb: Todas estas clases extienden de `UserEventData` que a su vez extiende de `BaseEventData` y por ende cuentan con los atributos y métodos definidos en estas clases base.

##### CaptainUp

###### CaptainUpData
Clase que extiende de [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) se usa para envolver la data de los eventos y sumarle la configuración del proveedor en el [CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `baseEventData`
    * [Configuration](https://github.com/micasino/site/blob/master/app/Services/CaptainUp/Dtos/Configuration.php) `config`

###### UserSessionAlertChangeEventData
Clase que extiende de la original [UserSessionAlertChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionAlertChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php).

* Data
    * [CaptainUpData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/CaptainUpData.php) `captainUpData`

###### UserSessionLimitChangeEventData
Clase que extiende de la original [UserSessionLimitChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionLimitChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php).

* Data
    * [CaptainUpData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/CaptainUpData.php) `captainUpData`

###### UserSpendingLimitsChangeEventData
Clase que extiende de la original [UserSpendingLimitsChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSpendingLimitsChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php).

* Data
    * [CaptainUpData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/CaptainUpData.php) `captainUpData`

##### Casino

###### CasinoEventData
Clase con la data necesaria para los eventos de `Casino` que extienden de la clase base [CasinoEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoEvent.php).

* Eventos
    * [CasinoBetEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoBetEvent.php)
    * [CasinoRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoRefundEvent.php)
    * [CasinoWinEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoWinEvent.php)
    * [CasinoWinRollbackEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoWinRollbackEvent.php)
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?string_** `roundId`
    * **_int_** `gameId`
    * **_bool_** `free`
    * **_?object_** `walletResponse`

##### LiveCasino

###### LiveCasinoEventData
Clase con la data necesaria para los eventos de `LiveCasino` que extienden de la clase base [LiveCasinoEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoEvent.php).

* Eventos
    * [LiveCasinoBetEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoBetEvent.php)
    * [LiveCasinoRefundEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoRefundEvent.php)
    * [LiveCasinoWinEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoWinEvent.php)
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_string_** `roundId`
    * **_string_** `gameId`
    * **_?string_** `tableId`
    * **_?string_** `seatId`
    * **_bool_** `free`
    * **_?object_** `walletResponse`
##### Optimove

###### OptimoveData
Clase que extiende de [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) se usa para envolver la data de los eventos y sumarle la configuración del proveedor en el [OptimoveSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `baseEventData`
    * [Configuration](https://github.com/micasino/site/blob/master/app/Services/Optimove/SendEvent/Configuration.php) `config`

###### UserSessionAlertChangeEventData
Clase que extiende de la original [UserSessionAlertChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionAlertChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php).

* Data
    * [OptimoveData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/OptimoveData.php) `optimoveData`

###### UserSessionLimitChangeEventData
Clase que extiende de la original [UserSessionLimitChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionLimitChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php).

* Data
    * [OptimoveData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/OptimoveData.php) `optimoveData`

###### UserSpendingLimitsChangeEventData
Clase que extiende de la original [UserSpendingLimitsChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSpendingLimitsChangeEventData.php) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php).

* Data
    * [OptimoveData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/OptimoveData.php) `optimoveData`
##### PaymentMethods

###### PaymentMethodsEventData
Clase con la data necesaria para los eventos de `PaymentMethods` que extienden de la clase base [PaymentMethodsEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/PaymentMethodsEvent.php).

* Eventos
    * [DepositEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/DepositEvent.php)
    * [WithdrawalEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/WithdrawalEvent.php)
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `paymentMethodId`
    * **_int_** `transactionId`
    * **_?object_** `walletResponse`
##### Racebook

###### RacebookEventData
Clase con la data necesaria para los eventos de `Racebook` que extienden de la clase base [RacebookEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookEvent.php).

* Eventos
    * [RacebookBetEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookBetEvent.php)
    * [RacebookRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookRefundEvent.php)
    * [RacebookWinEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookWinEvent.php)
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?object_** `walletResponse`
##### Sportsbook

###### SportsbookEventData
Clase con la data necesaria para los eventos de `Sportsbook` que extienden de la clase base [SportsbookEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookEvent.php).

* Eventos
    * [SportsbookBetEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookBetEvent.php)
    * [SportsbookCashoutEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookCashoutEvent.php)
    * [SportsbookLossEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookLossEvent.php)
    * [SportsbookRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookRefundEvent.php)
    * [SportsbookWinEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookWinEvent.php)
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?object_** `walletResponse`
##### User

###### UserAutoLockEventData
Clase con la data necesaria para el evento [UserAutoLockEvent](#userautolockevent).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_int_** `months`
    * **_string_** `reason`
###### UserFirstDepositEventData
Clase con la data necesaria para el evento [UserFirstDepositEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserFirstDepositEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * [Transaction](https://github.com/micasino/site/blob/master/app/Core/Entities/Transaction.php) `transaction`
###### UserLoginEventData
Clase con la data necesaria para el evento [UserLoginEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserLoginEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_int_** `timestamp`
###### UserPasswordChangeEventData
Clase con la data necesaria para el evento [UserPasswordChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserPasswordChangeEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_int_** `timestamp`
###### UserRegistrationEventData
Clase con la data necesaria para el evento [UserRegistrationEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserRegistrationEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_int_** `timestamp`
###### UserSessionAlertChangeEventData
Clase con la data necesaria para el evento [UserSessionAlertChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionAlertChangeEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_?int_** `minutes`
    * **_int_** `timestamp`
###### UserSessionLimitChangeEventData
Clase con la data necesaria para los eventos:

* Eventos
    * [UserSessionLimitChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionLimitChangeEvent.php)
    * [UserSessionLimitChangeDelayedEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionLimitChangeDelayedEvent.php) Este extiende de `UserSessionLimitChangeEvent`.
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_?int_** `minutes`
    * **_string_** `reason`
    * **_int_** `timestamp`
###### UserSpendingLimitsChangeEventData
Clase con la data necesaria para los eventos:

* Eventos
    * [UserSpendingLimitsChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSpendingLimitsChangeEvent.php)
    * [UserSpendingLimitsChangeDelayedEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSpendingLimitsChangeDelayedEvent.php) Este extiende de `UserSpendingLimitsChangeEvent`.
* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_string_** `currencyIso`
    * **_?float_** `depositLimitAmount`
    * **_string_** `depositLimitPeriod`
    * **_?float_** `betLimitAmount`
    * **_string_** `betLimitPeriod`
    * **_string_** `reason`
    * **_int_** `timestamp`
###### UserUpdateEventData
Clase con la data necesaria para el evento [UserUpdateEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserUpdateEvent.php).

* Data
    * [UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php) `userData`
    * **_bool_** `receiveNotifications`
### Eventos
Bajo el path `app\Events` esta ubicadas las clases que definen los eventos.

#### Elementos Base
* BaseQueuedEvent.php: Clase base abstracta desde la cual hacer extender las demás clases de eventos con métodos y atributos en común, reutilizables.
    * Se encarga de obtener y setear los valores a los atributos de:
        * `domain`
        * `datetime`
        * `locale`
    * A descarta la definición del método abstracto `broadcastAs` que en el flujo normal de Laravel define el nombre del canal broadcast para propagar el evento, pero que por ahora en nuestro caso solo define el nombre estándar para darle al evento.
* UserQueuedEvent.php: Clase base abstracta que extiende de `BaseQueuedEvent` y que esta destinada a ser extendida por las clases para eventos que cuenten con relación con la entidad de `Usuario`.

### Service Provider
En el `app\Providers\EventServiceProvider.php` se definen los suscriptores que se utilizan y están activos en el flujo de envió de eventos en el atributo `subscribe`.

### Subscribers
Se usan los suscriptores de eventos para poder aprovechar la naturaleza de esto y bajo una misma clase encapsular el trabajo hacia varios eventos que puedan llegara a tener sentido que convivan juntos. Estos están bajo el path `app\Listeners` y el sufijo `Subscriber`.

#### Clases

##### [CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php)
Clase que subcribe y envia los eventos a CaptainUp.

###### Eventos
* [CasinoBetEvent](#casinobetevent)
* [CasinoRefundEvent](#casinorefundevent)
* [CasinoWinEvent](#casinowinevent)
* [CasinoWinRollbackEvent](#casinowinrollbackevent)
* [LiveCasinoBetEvent](#livecasinobetevent)
* [LiveCasinoRefundEvent](#livecasinorefundevent)
* [LiveCasinoWinEvent](#livecasinowinevent)
* [DepositEvent](#depositevent)
* [WithdrawalEvent](#withdrawalevent)
* [RacebookBetEvent](#racebookbetevent)
* [RacebookRefundEvent](#racebookrefundevent)
* [RacebookWinEvent](#racebookwinevent)
* [SportsbookBetEvent](#sportsbookbetevent)
* [SportsbookCashoutEvent](#sportsbookcashoutevent)
* [SportsbookLossEvent](#sportsbooklossevent)
* [SportsbookRefundEvent](#sportsbookrefundevent)
* [SportsbookWinEvent](#sportsbookwinevent)
* [UserFirstDepositEvent](#userfirstdepositevent)
* [UserLoginEvent](#userloginevent)
* [UserPasswordChangeEvent](#userpasswordchangeevent)
* [UserRegistrationEvent](#userregistrationevent)
* [UserSessionAlertChangeEvent](#usersessionalertchangeevent)
* [UserSessionLimitChangeDelayedEvent](#usersessionlimitchangedelayedevent)
* [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
* [UserSpendingLimitsChangeDelayedEvent](#userspendinglimitschangedelayedevent)
* [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)
* [UserUpdateEvent](#userupdateevent)

##### [FrontEventSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/FrontEventSubscriber.php)
Clase que subcribe y propaga los eventos hacia el frontend.

###### Eventos
* [CasinoBetEvent](#casinobetevent)
* [LiveCasinoBetEvent](#livecasinobetevent)
* [DepositEvent](#depositevent)
* [RacebookBetEvent](#racebookbetevent)
* [SportsbookBetEvent](#sportsbookbetevent)
* [UserFirstDepositEvent](#userfirstdepositevent)
* [UserLoginEvent](#userloginevent)
* [UserRegistrationEvent](#userregistrationevent)

##### [MetaMapSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/MetaMapSubscriber.php)
Clase que subcribe el evento [UserRegistrationEvent](#userregistrationevent) y solicita los datos de usuario a MetaMap atraves de webhook.


##### (OptimoveSubscriber)[https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php]
Clase que subcribe y envia los eventos a Optimove.

###### Eventos
* [CasinoBetEvent](#casinobetevent)
* [CasinoRefundEvent](#casinorefundevent)
* [CasinoWinEvent](#casinowinevent)
* [CasinoWinRollbackEvent](#casinowinrollbackevent)
* [LiveCasinoBetEvent](#livecasinobetevent)
* [LiveCasinoRefundEvent](#livecasinorefundevent)
* [LiveCasinoWinEvent](#livecasinowinevent)
* [DepositEvent](#depositevent)
* [WithdrawalEvent](#withdrawalevent)
* [RacebookBetEvent](#racebookbetevent)
* [RacebookRefundEvent](#racebookrefundevent)
* [RacebookWinEvent](#racebookwinevent)
* [SportsbookBetEvent](#sportsbookbetevent)
* [SportsbookCashoutEvent](#sportsbookcashoutevent)
* [SportsbookLossEvent](#sportsbooklossevent)
* [SportsbookRefundEvent](#sportsbookrefundevent)
* [SportsbookWinEvent](#sportsbookwinevent)
* [UserFirstDepositEvent](#userfirstdepositevent)
* [UserLoginEvent](#userloginevent)
* [UserPasswordChangeEvent](#userpasswordchangeevent)
* [UserRegistrationEvent](#userregistrationevent)
* [UserSessionAlertChangeEvent](#usersessionalertchangeevent)
* [UserSessionLimitChangeDelayedEvent](#usersessionlimitchangedelayedevent)
* [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
* [UserSpendingLimitsChangeDelayedEvent](#userspendinglimitschangedelayedevent)
* [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)
* [UserUpdateEvent](#userupdateevent)

##### (UserLimitsSubscriber)[https://github.com/micasino/site/blob/master/app/Listeners/UserLimitsSubscriber.php]
Clase que subcribe y gestiona los eventos relacionados con los límites de usuario para aplicar las restricciones correspondientes en la plataforma inmediatamente.

###### Eventos
* [UserSessionAlertChangeEvent](#usersessionalertchangeevent)
* [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
* [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)

##### (UserLimitsDelayedSubscriber)[https://github.com/micasino/site/blob/master/app/Listeners/UserLimitsDelayedSubscriber.php]
Clase que subcribe y gestiona los eventos relacionados con los límites de usuario para aplicar las restricciones correspondientes en la plataforma con un retraso de 24 horas.

###### Eventos
* [UserSessionLimitChangeDelayedEvent](#usersessionlimitchangedelayedevent)
* [UserSpendingLimitsChangeDelayedEvent](#userspendinglimitschangedelayedevent)

### Enum
En el path `app\Services\Shared\SendEvents` se encuentra la clase [Events.php](https://github.com/micasino/site/blob/master/app/Services/Shared/SendEvents/Events.php) que sirve como enum para:
* Aloja todos los nombres de los eventos, usados por ejemplo en los métodos `broadcastAs` de las clases de los eventos.
* Mapea estos nombres de eventos con su clase de evento correspondiente para poder ser registradas en los subcribers.

### Eventos actuales.

> :bulb: Todas estas clases extienden de `UserQueuedEvent` que a su vez extiende de `BaseQueuedEvent` y por ende cuentan con los atributos y métodos definidos en estas clases base.

#### User

##### [UserAutoLockEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserAutoLockEvent.php)

###### Data
[UserAutoLockEventData](#userautolockeventdata)

###### Flujo
Acción de auto bloquear la cuenta por un tiempo. Desde el panel de usuario, sección Juego Responsable.

![UserAutoLockEvent.jpg](https://drive.google.com/uc?export=view&id=1AIp48voV1r8fC_n5Pyl0hdIoMpHjWUbn)
![UserAutoLockEvent2.jpg](https://drive.google.com/uc?export=view&id=1gndOY1frWTudcuRE9tE3P30OFp4IlBW2)
![UserAutoLockEvent3.jpg](https://drive.google.com/uc?export=view&id=1UR6XVFLYQkhWP9Tn3F5ZNjNx6a75MV2m)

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
![UserSessionAlertChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1z2hWQL31KfNY3WwDaLI2zLUTr2-5AdCh)

##### UserSessionLimitChangeEvent
Acción de activar límite de sesión y/o hacerlo mas restrictivo disminuyendo su valor, Desde el panel de usuario, sección Juego Responsable.

![UserSessionLimitChangeEvent.jpg](https://drive.google.com/uc?export=view&id=1zAdeKKE5aoU9HtaKjsJ9yt58UIDIa-h6)
![UserSessionLimitChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1ox0Boq5a38OHWs7_kbMZPkYvGWHFocqp)


##### UserSessionLimitChangeDelayedEvent
Acción de aumentar el tiempo de límite de sesión y hacerlo menos restrictivo, Desde el panel de usuario, sección Juego Responsable. Se aplica con una espera o delay de 24 horas.

![UserSessionLimitChangeDelayedEvent.jpg](https://drive.google.com/uc?export=view&id=1yT_3E-8v1BYe9tgQb8-H2UxkAEOZL6lE)

##### UserSpendingLimitsChangeEvent
Acción de aplicar un límite de gasto y/o hacerlo mas restrictivo disminuyendo su valor, desde el panel de usuario sección juego responsable.

![UserSpendingLimitsChangeEvent.jpg](https://drive.google.com/uc?export=view&id=10e91N5bYYQAo5GTatuP4pcgh4dXpSoMU)
![UserSpendingLimitsChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1KPOROmXH9_WzTyWfht2JMFkNwP7_ZROc)

##### UserSpendingLimitsChangeDelayedEvent
Acción de aumentar el límite de gasto y hacerlo menos restrictivo, desde el panel de usuario sección juego responsable. Se aplica con una espera o delay de 24 horas.

![UserSpendingLimitsChangeDelayedEvent.jpg](https://drive.google.com/uc?export=view&id=1laU56samyi4ia0Of6T8JFEnkegWVn8eG)

##### UserUpdateEvent
Acción de actualizar el perfil, desde el panel de usuario, sección Perfil.

![UserUpdateEvent.jpg](https://drive.google.com/uc?export=view&id=1Ta619QPuPitUPKPy3uwr2-00bx8WYChf)

#### Casino

##### CasinoBetEvent
Acción de realizar una apuesta en casino slots. Esto implica seleccionar un juego, elegir un monto de apuesta y confirmar la apuesta.

![CasinoBetEvent.jpg](https://drive.google.com/uc?export=view&id=19CyHS6TTtWvSmE6AaZrZoKOxhYQ_vCc3)
![CasinoBetEvent2.jpg](https://drive.google.com/uc?export=view&id=1y-OOHyntZHhHuEx1pnng1wgORnSzKC9w)

##### CasinoRefundEvent
Acción o escenario donde una apuesta de casino es reembolsada al usuario.

##### CasinoWinEvent
Acción de obtener ganancia en un juego de casino slot.

![CasinoWinEvent.jpg](https://drive.google.com/uc?export=view&id=1RweOjN29-WYYqqmEORQG3elMNsL3gt0p)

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

![DepositEvent.jpg](https://drive.google.com/uc?export=view&id=1o8Uv9Fcpf9rHVFTgq6I00UxMDR3G56oe)
![DepositEvent2.jpg](https://drive.google.com/uc?export=view&id=1baa1NnVqsqvvBYOZ6t-bGZtaBUnPRwYX)

##### WithdrawalEvent
Acción de solicitar un retiro.

![WithdrawalEvent.jpg](https://drive.google.com/uc?export=view&id=1YrgdlxQLAZKcXwukl6nYAJjEo2N8AJKg)
![WithdrawalEvent2.jpg](https://drive.google.com/uc?export=view&id=1tbtktRXhnu_ZuYiYbP3KeJ9pzeKeN7ji)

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

![SportsbookBetEvent.jpg](https://drive.google.com/uc?export=view&id=1-ZtQKsn_XUk--c3731r_w-ZsXTCLOxL2)

##### SportsbookCashoutEvent
Acción de realizar una apuesta y luego hacer cashout.

![SportsbookCashoutEvent.jpg](https://drive.google.com/uc?export=view&id=1zVl8on9cmOIQg22VKdOc_sXWFi0iu3HA)
![SportsbookCashoutEvent2.jpg](https://drive.google.com/uc?export=view&id=1My0hA_Cw2jz_74Xdc2PGryCzFnTVw887)
![SportsbookCashoutEvent3.jpg](https://drive.google.com/uc?export=view&id=1PdXzDfs9sBeN7Pf1zBK9MgUBXz1hqYXO)

##### SportsbookLossEvent
Acción de realizar apuesta deportiva y perder.

![SportsbookLossEvent.jpg](https://drive.google.com/uc?export=view&id=1KjffFFO-4xfcjvxzenZmT5rOdTEw5YXs)
![SportsbookLossEvent2.jpg](https://drive.google.com/uc?export=view&id=13XlRIog8bYFvwfMM2XeMGsDt_edfZ8HW)

##### SportsbookRefundEvent
Acción o escenario donde una apuesta deportiva es reembolsada al usuario.

##### SportsbookWinEvent
Acción de realizar una apuesta deportiva y ganar.

![SportsbookWinEvent.jpg](https://drive.google.com/uc?export=view&id=1juvVXX5sioFBJlbL6g0-S91k4gCWYsDu)

## Eventos de Frontend.
Son lo eventos gestionados en el Frontend con la arquitectura basada en un Bus de eventos para su propagación y gestión.

![Response.jpg](https://drive.google.com/uc?export=view&id=1G8QZ1GiUPf4P4Dsh07uWauyhxMFpP35o)

Las partes mas relevantes son:

### DTOS para eventos.
Bajo el path `resources\assets\commons\js\event-bus\dtos` están ubicadas las clases que definen la data necesaria para despachar los eventos.

#### Elementos Base
Bajo el path `resources\assets\commons\js\event-bus\dtos\classes` se encuentran las clases base para ser extendidas y reutilizar funcionalidades.

* BaseDTO.js: Clase base que no se puede instanciar directamente y esta pensada para hacer extender las demás clases DTOS para eventos con métodos y atributos en común y reutilizables.

    * Se encarga de obtener y setear los valores para los atributos de:
        * `validator`: Instancia de la clase [Validator](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/Validator.js).
        * `timestamp`
        * `locale`
        * `whiteLabelDomain`
        * `timezone`
        * `url`
        * `ip`
        * `navigator`
        * `screen`
        * `window`
* UserBaseDTO.js: Clase base que no se puede instanciar directamente que extiende de `BaseDTO` y que esta destinada a ser extendida por las clases DTOS para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.

* Validator.js: Clase con métodos para realizar validaciones comunes y reutilizables.

* AmountCurrency.js: Clase atributos para representar monto y moneda.

* Provider.js: Clase con atributos para representar un proveedor.

#### Clases

> :bulb: Todos los archivos `.js` que estén en la raíz de este folder se registraran automáticamente como objetos instanciables dentro de `window.FrontEventsDTOS` quedando disponibles a nivel global del navegador y bajo el key definido en cada clase en el atributo estático `dtoName`.<br><br>Ej: `new FrontEventsDTOS.Pages()` creara una instancia del PagesDTO.

> :bulb: Todas estas clases extienden de `BaseDTO` o `UserBaseDTO` que a su vez extiende de `BaseDTO` y por ende cuentan con los atributos y métodos definidos en estas clases base.

##### AuthenticationSuccessDTO
Clase con la data necesaria para los eventos:

* Eventos
    * [LoginFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginFrontSuccess.js)
    * [RegisterFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterFrontSuccess.js)
* Data
    * **_string_** `userIdEncrypted`
* dtoName
    * `AuthenticationSuccess`
##### AutoLockDTO
Clase con la data necesaria para el evento [AutoLock](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLock.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_int_** `months`
    * **_string_** `reason`

* dtoName
    * `AutoLock`
##### AutoLockFrontDTO
Clase con la data necesaria para el evento [AutoLockFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLockFront.js).

* dtoName
    * `AutoLockFront`
##### CasinoDTO
Clase con la data necesaria para el evento [CasinoBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/CasinoBet.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_string_** `roundId`
    * **_int_** `gameId`
    * **_boolean_** `free`
* dtoName
    * `Casino`
##### DepositFrontDTO
Clase con la data necesaria para el evento [DepositFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/DepositFront.js).

* Data
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
* dtoName
    * `DepositFront`
##### LiveCasinoDTO
Clase con la data necesaria para el evento [LiveCasinoBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LiveCasinoBet.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_string_** `roundId`
    * **_string_** `gameId`
    * **_string_** `tableId`
    * **_string_** `seatId`
    * **_boolean_** `free`
* dtoName
    * `LiveCasino`
##### LoginSuccessDTO
Clase con la data necesaria para el evento [LoginSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginSuccess.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
* dtoName
    * `LoginSuccess`
##### PagesDTO
Clase con la data necesaria para los eventos:

* Eventos
    * [Home](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/Home.js)
    * [LandingPage](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LandingPage.js)
    * [OptOutCookies](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/OptOutCookies.js)
* dtoName
    * `Pages`
##### PaymentMethodsDTO
Clase con la data necesaria para el evento [PaymentMethodsDeposit](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/PaymentMethodsDeposit.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `paymentMethodId`
    * **_int_** `transactionId`
* dtoName
    * `PaymentMethods`
##### RacebookDTO
Clase con la data necesaria para el evento [RacebookBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RacebookBet.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
* dtoName
    * `Racebook`
##### RegisterStartDTO
Clase con la data necesaria para el evento [RegisterStart](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterStart.js).

* Data
    * **_boolean_** `isModal`
* dtoName
    * `RegisterStart`
##### RegisterSuccessDTO
Clase con la data necesaria para el evento [RegisterSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterSuccess.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_int_** `timestamp`
* dtoName
    * `RegisterSuccess`
##### SportsbookDTO
Clase con la data necesaria para el evento [SportsbookBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/SportsbookBet.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
* dtoName
    * `Sportsbook`
##### UserFirstDepositDTO
Clase con la data necesaria para el evento [UserFirstDeposit](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/UserFirstDeposit.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
* dtoName
    * `UserFirstDeposit`
### Eventos.
Bajo el path `resources\assets\commons\js\event-bus\events` están ubicadas las clases que definen los eventos.

#### Elementos Base
Bajo el path `resources\assets\commons\js\event-bus\events\classes` se encuentran las clases base para ser extendidas y reutilizar funcionalidades.

* BaseEvent.js: Clase base que no se puede instanciar directamente y esta pensada para hacer extender las demás clases para eventos con métodos y atributos en común y reutilizables.

    * Recibe en su constructor el DTO y una clase para validar si efectivamente el DTO es una instancia de dicha clase.

#### Clases

> :bulb: Todas estas clases extienden de `BaseEvent` y por ende cuentan con los atributos y métodos definidos en estas clase base.

> :bulb: Cada clase recibe un DTO en su constructor y este se encarga de validar que coincida con el tipo definido por cada evento.

> :bulb: Todos los archivos `.js` que estén en la raíz de este folder se registraran automáticamente como objetos instanciables dentro de `window.FrontEvents` quedando disponibles a nivel global del navegador y bajo el key definido en cada clase en el atributo estático `eventName`.<br><br>Ej: `new FrontEvents.LandingPage(new FrontEventsDTOS.Pages())` creara una instancia del evento LandingPage.<br><br>Además cada `eventName` de cada clase se sumara en el arreglo de `window.FrontEventsEnabled` quedando disponibles a nivel global del navegador para validar si determinado evento esta disponible.