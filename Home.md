# Eventos
A continuación encontrara la documentación referente al manejo de eventos en `site`, actualmente esta separado en:

## &nbsp;&nbsp;&nbsp;&nbsp;Eventos de Backend.
Son lo eventos gestionados en el Backend y están bajo las funcionalidades de Laravel de [Eventos](https://laravel.com/docs/events) con la arquitectura basada en POO para lograr encapsular y reutilizar funcionalidades.

Las partes mas relevantes son:

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data para eventos.
***

Bajo el path `app\EventsData` esta ubicadas las clases que definen la data necesaria para despachar los eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Elementos Base
***

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BaseEventData](https://github.com/micasino/site/blob/master/app/EventsData/BaseEventData.php)
***

Clase base abstracta desde la cual hacer extender las demás clases de data para eventos con métodos en común y reutilizables.
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserEventData](https://github.com/micasino/site/blob/master/app/EventsData/UserEventData.php)
***

Clase base abstracta que extiende de [BaseEventData](#baseeventdata) y que esta destinada a ser extendida por las clases de data para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EventDataInterface](https://github.com/micasino/site/blob/master/app/EventsData/EventDataInterface.php)
***

Interface para hacer cumplir con el contrato por parte de cualquier clase de data para eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clases
***


> :bulb: Todas estas clases extienden de [UserEventData](#usereventdata) que a su vez extiende de [BaseEventData](#baseeventdata) y por ende cuentan con los atributos y métodos definidos en estas clases base.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CaptainUp
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CaptainUpData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/CaptainUpData.php)
***

Clase que extiende de [UserEventData](#usereventdata) se usa para envolver la data de los eventos y sumarle la configuración del proveedor en el [CaptainUpSubscriber](#captainupsubscriber).

* Data
    * [UserEventData](#usereventdata) `baseEventData`
    * [Configuration](https://github.com/micasino/site/blob/master/app/Services/CaptainUp/Dtos/Configuration.php) `config`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionAlertChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/UserSessionAlertChangeEventData.php)
***

Clase que extiende de la original [UserSessionAlertChangeEventData](#usersessionalertchangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](#captainupsubscriber).

* Data
    * [CaptainUpData](#captainupdata) `captainUpData`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionLimitChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/UserSessionLimitChangeEventData.php)
***

Clase que extiende de la original [UserSessionLimitChangeEventData](#usersessionlimitchangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](#captainupsubscriber).

* Data
    * [CaptainUpData](#captainupdata) `captainUpData`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSpendingLimitsChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/CaptainUp/UserSpendingLimitsChangeEventData.php)
***

Clase que extiende de la original [UserSpendingLimitsChangeEventData](#userspendinglimitschangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [CaptainUpSubscriber](#captainupsubscriber).

* Data
    * [CaptainUpData](#captainupdata) `captainUpData`

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Casino
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoEventData](https://github.com/micasino/site/blob/master/app/EventsData/Casino/CasinoEventData.php)
***

Clase con la data necesaria para los eventos de `Casino` que extienden de la clase base [CasinoEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoEvent.php).

* Eventos
    * [CasinoBetEvent](#casinobetevent)
    * [CasinoRefundEvent](#casinorefundevent)
    * [CasinoWinEvent](#casinowinevent)
    * [CasinoWinRollbackEvent](#casinowinrollbackevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?string_** `roundId`
    * **_int_** `gameId`
    * **_bool_** `free`
    * **_?object_** `walletResponse`

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LiveCasino
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LiveCasinoEventData](https://github.com/micasino/site/blob/master/app/EventsData/LiveCasino/LiveCasinoEventData.php)
***

Clase con la data necesaria para los eventos de `LiveCasino` que extienden de la clase base [LiveCasinoEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoEvent.php).

* Eventos
    * [LiveCasinoBetEvent](#livecasinobetevent)
    * [LiveCasinoRefundEvent](#livecasinorefundevent)
    * [LiveCasinoWinEvent](#livecasinowinevent)
* Data
    * [UserEventData](#usereventdata) `userData`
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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Optimove
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[OptimoveData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/OptimoveData.php)
***

Clase que extiende de [UserEventData](#usereventdata) se usa para envolver la data de los eventos y sumarle la configuración del proveedor en el [OptimoveSubscriber](#optimovesubscriber).

* Data
    * [UserEventData](#usereventdata) `baseEventData`
    * [Configuration](https://github.com/micasino/site/blob/master/app/Services/Optimove/SendEvent/Configuration.php) `config`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionAlertChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/UserSessionAlertChangeEventData.php)
***

Clase que extiende de la original [UserSessionAlertChangeEventData](#usersessionalertchangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](#optimovesubscriber).

* Data
    * [OptimoveData](#optimovedata) `optimoveData`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionLimitChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/UserSessionLimitChangeEventData.php)
***

Clase que extiende de la original [UserSessionLimitChangeEventData](#usersessionlimitchangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](#optimovesubscriber).

* Data
    * [OptimoveData](#optimovedata) `optimoveData`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSpendingLimitsChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/Optimove/UserSpendingLimitsChangeEventData.php)
***

Clase que extiende de la original [UserSpendingLimitsChangeEventData](#userspendinglimitschangeeventdata) y se usa para sobrescribir la data de este evento y sumarle la configuración del proveedor en el [OptimoveSubscriber](#optimovesubscriber).

* Data
    * [OptimoveData](#optimovedata) `optimoveData`

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PaymentMethods
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[PaymentMethodsEventData](https://github.com/micasino/site/blob/master/app/EventsData/PaymentMethods/PaymentMethodsEventData.php)
***

Clase con la data necesaria para los eventos de `PaymentMethods` que extienden de la clase base [PaymentMethodsEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/PaymentMethodsEvent.php).

* Eventos
    * [DepositEvent](#depositevent)
    * [WithdrawalEvent](#withdrawalevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `paymentMethodId`
    * **_int_** `transactionId`
    * **_?object_** `walletResponse`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Racebook
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RacebookEventData](https://github.com/micasino/site/blob/master/app/EventsData/Racebook/RacebookEventData.php)
***

Clase con la data necesaria para los eventos de `Racebook` que extienden de la clase base [RacebookEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookEvent.php).

* Eventos
    * [RacebookBetEvent](#racebookbetevent)
    * [RacebookRefundEvent](#racebookrefundevent)
    * [RacebookWinEvent](#racebookwinevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?object_** `walletResponse`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sportsbook
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookEventData](https://github.com/micasino/site/blob/master/app/EventsData/Sportsbook/SportsbookEventData.php)
***

Clase con la data necesaria para los eventos de `Sportsbook` que extienden de la clase base [SportsbookEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookEvent.php).

* Eventos
    * [SportsbookBetEvent](#sportsbookbetevent)
    * [SportsbookCashoutEvent](#sportsbookcashoutevent)
    * [SportsbookLossEvent](#sportsbooklossevent)
    * [SportsbookRefundEvent](#sportsbookrefundevent)
    * [SportsbookWinEvent](#sportsbookwinevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
    * **_string_** `providerTransaction`
    * **_?object_** `walletResponse`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;User
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserAutoLockEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserAutoLockEventData.php)
***

Clase con la data necesaria para el evento [UserAutoLockEvent](#userautolockevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_int_** `months`
    * **_string_** `reason`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserFirstDepositEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserFirstDepositEventData.php)
***

Clase con la data necesaria para el evento [UserFirstDepositEvent](#userfirstdepositevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * [Transaction](https://github.com/micasino/site/blob/master/app/Core/Entities/Transaction.php) `transaction`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserLoginEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserLoginEventData.php)
***

Clase con la data necesaria para el evento [UserLoginEvent](#userloginevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserPasswordChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserPasswordChangeEventData.php)
***

Clase con la data necesaria para el evento [UserPasswordChangeEvent](#userpasswordchangeevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserRegistrationEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserRegistrationEventData.php)
***

Clase con la data necesaria para el evento [UserRegistrationEvent](#userregistrationevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionAlertChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionAlertChangeEventData.php)
***

Clase con la data necesaria para el evento [UserSessionAlertChangeEvent](#usersessionalertchangeevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_?int_** `minutes`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionLimitChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSessionLimitChangeEventData.php)
***

Clase con la data necesaria para los eventos:

* Eventos
    * [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
    * [UserSessionLimitChangeDelayedEvent](#usersessionlimitchangedelayedevent) `Este extiende de ` [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_?int_** `minutes`
    * **_string_** `reason`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSpendingLimitsChangeEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserSpendingLimitsChangeEventData.php)
***

Clase con la data necesaria para los eventos:

* Eventos
    * [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)
    * [UserSpendingLimitsChangeDelayedEvent](#userspendinglimitschangedelayedevent) `Este extiende de ` [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)
* Data
    * [UserEventData](#usereventdata) `userData`
    * **_string_** `currencyIso`
    * **_?float_** `depositLimitAmount`
    * **_string_** `depositLimitPeriod`
    * **_?float_** `betLimitAmount`
    * **_string_** `betLimitPeriod`
    * **_string_** `reason`
    * **_int_** `timestamp`
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserUpdateEventData](https://github.com/micasino/site/blob/master/app/EventsData/User/UserUpdateEventData.php)
***

Clase con la data necesaria para el evento [UserUpdateEvent](#userupdateevent).

* Data
    * [UserEventData](#usereventdata) `userData`
    * **_bool_** `receiveNotifications`
### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

Bajo el path `app\Events` esta ubicadas las clases que definen los eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Elementos Base
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BaseQueuedEvent](https://github.com/micasino/site/blob/master/app/Events/BaseQueuedEvent.php)
***

Clase base abstracta desde la cual hacer extender las demás clases de eventos con métodos y atributos en común, reutilizables.

* Se encarga de obtener y setear los valores a los atributos de:
    * `domain`
    * `datetime`
    * `locale`
* A descarta la definición del método abstracto `broadcastAs` que en el flujo normal de Laravel define el nombre del canal broadcast para propagar el evento, pero que por ahora en nuestro caso solo define el nombre estándar para darle al evento.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserQueuedEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserQueuedEvent.php)
***

Clase base abstracta que extiende de [BaseQueuedEvent](#basequeuedevent) y que esta destinada a ser extendida por las clases para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos actuales.
***


> :bulb: Todas estas clases extienden de [UserQueuedEvent](#userqueuedevent) que a su vez extiende de [BaseQueuedEvent](#basequeuedevent) y por ende cuentan con los atributos y métodos definidos en estas clases base.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recursos
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Documentación preliminar.
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Confluence.
***


* [Eventos Nuevos.](https://mica-group-procesos.atlassian.net/wiki/x/BQByC)
* [Eventos Antiguos.](https://mica-group-procesos.atlassian.net/wiki/x/AoBGC)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Google Drive.
***


* [Eventos Nuevos.](https://drive.google.com/file/d/1KWJF3J5HGI4G5dT7vfuKAqViJZJFDZsK/view?usp=drive_link)
* [Eventos Antiguos.](https://drive.google.com/file/d/19nzacz_085D-hc6JNHaZSvCN5WNd-NTz/view?usp=drive_link)


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;User
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserAutoLockEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserAutoLockEvent.php)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserAutoLockEventData](#userautolockeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de auto bloquear la cuenta por un tiempo. Desde el panel de usuario, sección Juego Responsable.

![UserAutoLockEvent.jpg](https://drive.google.com/uc?export=view&id=1AIp48voV1r8fC_n5Pyl0hdIoMpHjWUbn)
![UserAutoLockEvent2.jpg](https://drive.google.com/uc?export=view&id=1gndOY1frWTudcuRE9tE3P30OFp4IlBW2)
![UserAutoLockEvent3.jpg](https://drive.google.com/uc?export=view&id=1UR6XVFLYQkhWP9Tn3F5ZNjNx6a75MV2m)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserFirstDepositEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserFirstDepositEvent.php)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserFirstDepositEventData](#userfirstdepositeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de un nuevo usuario realizando su primer depósito exitoso en la plataforma.

![UserFirstDepositEvent.jpg](https://drive.google.com/uc?export=view&id=1UFWJWJvRTO0wJ8VZwtUrvltIyX_UWINF)
![UserFirstDepositEvent2.jpg](https://drive.google.com/uc?export=view&id=10Xulv_xJgi6R_rZkFv_-ZFFyVFvtf8BR)
![UserFirstDepositEvent3.jpg](https://drive.google.com/uc?export=view&id=1_uHJx1X3r67Q-fbC2cTc0UkMzZY1FBcg)
![UserFirstDepositEvent4.jpg](https://drive.google.com/uc?export=view&id=1MoEULJsvVgZJD1pWM33PWz1GPyo3oN3i)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserLoginEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserLoginEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserLoginEventData](#userlogineventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de un usuario iniciando sesión en su cuenta.

![UserLoginEvent.jpg](https://drive.google.com/uc?export=view&id=1d1yMf-P9pe6QilyFOd6W_Gde01ZqAGSc)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserPasswordChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserPasswordChangeEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserPasswordChangeEventData](#userpasswordchangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar cambio de contraseña, desde el panel de usuario sección Seguridad.

![UserPasswordChangeEvent.jpg](https://drive.google.com/uc?export=view&id=15IJuWK5bwxKv5ja0h7WCU5MOVFJrcNMl)
![UserPasswordChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1L05KtRG_sxqiPkuDJXNN5xZbI1SMFdn-)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserRegistrationEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserRegistrationEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserRegistrationEventData](#userregistrationeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar el registro exitoso.

![UserRegistrationEvent.jpg](https://drive.google.com/uc?export=view&id=1yTPz8exWwGTOUzzdum2AJmVV-r6tBuwT)
![UserRegistrationEvent2.jpg](https://drive.google.com/uc?export=view&id=1BGP8iJD3t-3hZMUu_SbvD_Bq73x0WeLi)
![UserRegistrationEvent3.jpg](https://drive.google.com/uc?export=view&id=1_dLXjBMfof2WZaadh4BCzJfABVcyjHyc)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionAlertChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionAlertChangeEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserSessionAlertChangeEventData](#usersessionalertchangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de habilitar o deshabilitar Alertas de sesión. Desde el panel de usuario, sección Juego Responsable.

![UserSessionAlertChangeEvent.jpg](https://drive.google.com/uc?export=view&id=1Aci6sex9X4cD8LoVsyPNZzeeeSmnP3s-)
![UserSessionAlertChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1z2hWQL31KfNY3WwDaLI2zLUTr2-5AdCh)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionLimitChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionLimitChangeEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserSessionLimitChangeEventData](#usersessionlimitchangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de activar límite de sesión y/o hacerlo mas restrictivo disminuyendo su valor, Desde el panel de usuario, sección Juego Responsable.

![UserSessionLimitChangeEvent.jpg](https://drive.google.com/uc?export=view&id=1zAdeKKE5aoU9HtaKjsJ9yt58UIDIa-h6)
![UserSessionLimitChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1ox0Boq5a38OHWs7_kbMZPkYvGWHFocqp)


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSessionLimitChangeDelayedEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSessionLimitChangeDelayedEvent.php)
***

Extiende de [UserSessionLimitChangeEvent](#usersessionlimitchangeevent).
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserSessionLimitChangeEventData](#usersessionlimitchangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de aumentar el tiempo de límite de sesión y hacerlo menos restrictivo, Desde el panel de usuario, sección Juego Responsable. Se aplica con una espera o delay de 24 horas.

![UserSessionLimitChangeDelayedEvent.jpg](https://drive.google.com/uc?export=view&id=1yT_3E-8v1BYe9tgQb8-H2UxkAEOZL6lE)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSpendingLimitsChangeEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSpendingLimitsChangeEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserSpendingLimitsChangeEventData](#userspendinglimitschangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de aplicar un límite de gasto y/o hacerlo mas restrictivo disminuyendo su valor, desde el panel de usuario sección juego responsable.

![UserSpendingLimitsChangeEvent.jpg](https://drive.google.com/uc?export=view&id=10e91N5bYYQAo5GTatuP4pcgh4dXpSoMU)
![UserSpendingLimitsChangeEvent2.jpg](https://drive.google.com/uc?export=view&id=1KPOROmXH9_WzTyWfht2JMFkNwP7_ZROc)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserSpendingLimitsChangeDelayedEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserSpendingLimitsChangeDelayedEvent.php)
***

Extiende de [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent).
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserSpendingLimitsChangeEventData](#userspendinglimitschangeeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de aumentar el límite de gasto y hacerlo menos restrictivo, desde el panel de usuario sección juego responsable. Se aplica con una espera o delay de 24 horas.

![UserSpendingLimitsChangeDelayedEvent.jpg](https://drive.google.com/uc?export=view&id=1laU56samyi4ia0Of6T8JFEnkegWVn8eG)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserUpdateEvent](https://github.com/micasino/site/blob/master/app/Events/User/UserUpdateEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserUpdateEventData](#userupdateeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de actualizar el perfil, desde el panel de usuario, sección Perfil.

![UserUpdateEvent.jpg](https://drive.google.com/uc?export=view&id=1Ta619QPuPitUPKPy3uwr2-00bx8WYChf)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Casino
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoBetEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoBetEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[CasinoEventData](#casinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta en casino slots. Esto implica seleccionar un juego, elegir un monto de apuesta y confirmar la apuesta.

![CasinoBetEvent.jpg](https://drive.google.com/uc?export=view&id=19CyHS6TTtWvSmE6AaZrZoKOxhYQ_vCc3)
![CasinoBetEvent2.jpg](https://drive.google.com/uc?export=view&id=1y-OOHyntZHhHuEx1pnng1wgORnSzKC9w)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoRefundEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[CasinoEventData](#casinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción o escenario donde una apuesta de casino es reembolsada al usuario.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoWinEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoWinEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[CasinoEventData](#casinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de obtener ganancia en un juego de casino slot.

![CasinoWinEvent.jpg](https://drive.google.com/uc?export=view&id=1RweOjN29-WYYqqmEORQG3elMNsL3gt0p)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoWinRollbackEvent](https://github.com/micasino/site/blob/master/app/Events/Casino/CasinoWinRollbackEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[CasinoEventData](#casinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción escenario donde una ganancia previamente otorgada en un juego de casino es revertida.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LiveCasino
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LiveCasinoBetEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoBetEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[LiveCasinoEventData](#livecasinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta en casino en vivo.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LiveCasinoRefundEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoRefundEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[LiveCasinoEventData](#livecasinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción o escenario donde una apuesta de casino en vivo es reembolsada al usuario.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LiveCasinoWinEvent](https://github.com/micasino/site/blob/master/app/Events/LiveCasino/LiveCasinoWinEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[LiveCasinoEventData](#livecasinoeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de obtener ganancia en un juego de casino en vivo.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PaymentMethods
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[DepositEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/DepositEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PaymentMethodsEventData](#paymentmethodseventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar un depósito y que sea exitoso.

![DepositEvent.jpg](https://drive.google.com/uc?export=view&id=1o8Uv9Fcpf9rHVFTgq6I00UxMDR3G56oe)
![DepositEvent2.jpg](https://drive.google.com/uc?export=view&id=1baa1NnVqsqvvBYOZ6t-bGZtaBUnPRwYX)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[WithdrawalEvent](https://github.com/micasino/site/blob/master/app/Events/PaymentMethods/WithdrawalEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PaymentMethodsEventData](#paymentmethodseventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de solicitar un retiro.

![WithdrawalEvent.jpg](https://drive.google.com/uc?export=view&id=1YrgdlxQLAZKcXwukl6nYAJjEo2N8AJKg)
![WithdrawalEvent2.jpg](https://drive.google.com/uc?export=view&id=1tbtktRXhnu_ZuYiYbP3KeJ9pzeKeN7ji)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Racebook
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RacebookBetEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookBetEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RacebookEventData](#racebookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta en hipismo.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RacebookRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookRefundEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RacebookEventData](#racebookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción o escenario donde una apuesta en hipismo es reembolsada al usuario.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RacebookWinEvent](https://github.com/micasino/site/blob/master/app/Events/Racebook/RacebookWinEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RacebookEventData](#racebookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de obtener ganancia en una apuesta de hipismo.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sportsbook
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookBetEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookBetEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookEventData](#sportsbookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta deportiva.

![SportsbookBetEvent.jpg](https://drive.google.com/uc?export=view&id=1-ZtQKsn_XUk--c3731r_w-ZsXTCLOxL2)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookCashoutEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookCashoutEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookEventData](#sportsbookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta y luego hacer cashout.

![SportsbookCashoutEvent.jpg](https://drive.google.com/uc?export=view&id=1zVl8on9cmOIQg22VKdOc_sXWFi0iu3HA)
![SportsbookCashoutEvent2.jpg](https://drive.google.com/uc?export=view&id=1My0hA_Cw2jz_74Xdc2PGryCzFnTVw887)
![SportsbookCashoutEvent3.jpg](https://drive.google.com/uc?export=view&id=1PdXzDfs9sBeN7Pf1zBK9MgUBXz1hqYXO)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookLossEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookLossEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookEventData](#sportsbookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar apuesta deportiva y perder.

![SportsbookLossEvent.jpg](https://drive.google.com/uc?export=view&id=1KjffFFO-4xfcjvxzenZmT5rOdTEw5YXs)
![SportsbookLossEvent2.jpg](https://drive.google.com/uc?export=view&id=13XlRIog8bYFvwfMM2XeMGsDt_edfZ8HW)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookRefundEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookRefundEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookEventData](#sportsbookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción o escenario donde una apuesta deportiva es reembolsada al usuario.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookWinEvent](https://github.com/micasino/site/blob/master/app/Events/Sportsbook/SportsbookWinEvent.php)
***

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookEventData](#sportsbookeventdata)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Acción de realizar una apuesta deportiva y ganar.

![SportsbookWinEvent.jpg](https://drive.google.com/uc?export=view&id=1juvVXX5sioFBJlbL6g0-S91k4gCWYsDu)

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Service Provider
***

En el [EventServiceProvider](https://github.com/micasino/site/blob/master/app/Providers/EventServiceProvider.php) se definen los suscriptores que se utilizan y están activos en el flujo de envió de eventos en el atributo `subscribe`.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Subscribers
***

Se usan los suscriptores de eventos para poder aprovechar la naturaleza de esto y bajo una misma clase encapsular el trabajo hacia varios eventos que puedan llegara a tener sentido que convivan juntos. Estos están bajo el path `app\Listeners` y el sufijo `Subscriber`.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clases
***


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CaptainUpSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/CaptainUpSubscriber.php)
***

Clase que suscribe y envia los eventos a CaptainUp.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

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

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[FrontEventSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/FrontEventSubscriber.php)
***

Clase que suscribe y guarda en BD los eventos para que luego se propaguen hacia el Frontend.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

* [CasinoBetEvent](#casinobetevent)
* [LiveCasinoBetEvent](#livecasinobetevent)
* [DepositEvent](#depositevent)
* [RacebookBetEvent](#racebookbetevent)
* [SportsbookBetEvent](#sportsbookbetevent)
* [UserFirstDepositEvent](#userfirstdepositevent)
* [UserLoginEvent](#userloginevent)
* [UserRegistrationEvent](#userregistrationevent)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[MetaMapSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/MetaMapSubscriber.php)
***

Clase que subcribe el evento [UserRegistrationEvent](#userregistrationevent) y solicita los datos de usuario a MetaMap a través de webhook.


##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[OptimoveSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/OptimoveSubscriber.php)
***

Clase que suscribe y envia los eventos a Optimove.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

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

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserLimitsSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/UserLimitsSubscriber.php)
***

Clase que suscribe y gestiona los eventos relacionados con los límites de usuario para aplicar las restricciones correspondientes en la plataforma inmediatamente.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

* [UserSessionAlertChangeEvent](#usersessionalertchangeevent)
* [UserSessionLimitChangeEvent](#usersessionlimitchangeevent)
* [UserSpendingLimitsChangeEvent](#userspendinglimitschangeevent)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserLimitsDelayedSubscriber](https://github.com/micasino/site/blob/master/app/Listeners/UserLimitsDelayedSubscriber.php)
***

Clase que suscribe y gestiona los eventos relacionados con los límites de usuario para aplicar las restricciones correspondientes en la plataforma con un retraso de 24 horas.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

* [UserSessionLimitChangeDelayedEvent](#usersessionlimitchangedelayedevent)
* [UserSpendingLimitsChangeDelayedEvent](#userspendinglimitschangedelayedevent)

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enum
***

En el path `app\Services\Shared\SendEvents` se encuentra la clase [Events.php](https://github.com/micasino/site/blob/master/app/Services/Shared/SendEvents/Events.php) que sirve como enum para:
* Aloja todos los nombres de los eventos, usados por ejemplo en los métodos `broadcastAs` de las clases de los eventos.
* Mapea estos nombres de eventos con su clase de evento correspondiente para poder ser registradas en los subcribers.

## &nbsp;&nbsp;&nbsp;&nbsp;Eventos de Frontend.
Son lo eventos gestionados en el Frontend con la arquitectura basada en un Bus de eventos para su propagación y gestión.

Las partes mas relevantes son:

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bus de eventos.
***

La clase [EventBus](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/EventBus.js) implementa un sistema de gestión de eventos personalizado para el Frontend, permitiendo la suscripción, emisión y eliminación de listeners para eventos específicos.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recursos.
***


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Diagrama de secuencia.
***

![Diagrama_Bus_De_Eventos.jpg](https://drive.google.com/uc?export=view&id=1G8QZ1GiUPf4P4Dsh07uWauyhxMFpP35o)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Video demo.
***

[Demo.](https://drive.google.com/file/d/17kSz_gLqk1wU8mgTyCLKkwn_avOQB40k/view?usp=drive_link)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Emitir eventos.
***

Se cuenta con el método `emit` para emitir un evento a todos los listeners registrados para ese evento específico.

* Parámetros:
    * Evento: Instancia del evento que se quiere emitir. Debe ser una instancia de [BaseEvent](#baseevent) y su nombre debe estar definido en [FrontEventsEnabled](#fronteventsenabled).

* Ejemplo de uso:
```js
// Emitir un evento
EventBus.emit(new FrontEvents.LandingPage(new FrontEventsDTOS.Pages()));
```

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Suscribirse a eventos.
***

Se cuenta con el método `on` para registra un listener para un evento específico.

* Parámetros:
    * Nombre del evento: Nombre del evento a escuchar y que se valida este definido en [FrontEventsEnabled](#fronteventsenabled).
    * Callback: Función que se ejecutará cuando se emita el evento.
* Retorno:
    * Un callback que se puede utilizar para eliminar la suscripción al evento.

* Ejemplo de uso:
```js
// Suscribirse a un evento
const unsubscribe = EventBus.on('LandingPage', (evento, id) => {
    // Lógica a ejecutar cuando se reciba el evento.
});
// Para de suscribirse del evento
unsubscribe();
```

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;De suscribirse de eventos.
***

Se cuenta con el método `off` para de suscribir un listener de un evento específico.

* Parámetros:
    * ID: ID del listener que se quiere eliminar.
* Ejemplo de uso:
```js
// De suscribirse de un evento
EventBus.off(id);
```

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inicialización y Empaquetado del Sistema de Eventos Frontend.
***

El archivo [event-bus.js](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/event-bus.js) configura el sistema de eventos del Frontend, cargando dinámicamente módulos de eventos, DTOs y suscriptores, y exponiendo el bus de eventos globalmente. Además, su integración y empaquetado están gestionados por Webpack y Laravel Mix, como se define en [commons.mix.js](https://github.com/micasino/site/blob/master/webpack/commons.mix.js).

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FrontEvents
***

Objeto global con todos los eventos cargados dinámicamente.

Todos los archivos `.js` que estén en la raíz del folder `resources/assets/commons/js/event-bus/events` se registraran automáticamente como objetos instanciables dentro de `window.FrontEvents` quedando disponibles a nivel global del navegador y bajo el key definido en cada clase en el atributo estático `eventName`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo de uso.
***

```js

new FrontEvents.LandingPage(new FrontEventsDTOS.Pages());

```
Creara una instancia del evento [LandingPage](#landingpage).

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FrontEventsEnabled
***

Array global con los nombres de los eventos habilitados.

Cada `eventName` de cada clase de [FrontEvents](#frontevents) se sumara en el arreglo `window.FrontEventsEnabled` quedando disponibles a nivel global del navegador para validar por el nombre si determinado evento esta disponible.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FrontEventsDTOS
***

Objeto global con los DTOs de eventos cargados dinámicamente.

Todos los archivos `.js` que estén en la raíz del folder `resources/assets/commons/js/event-bus/dtos` se registraran automáticamente como objetos instanciables dentro de `window.FrontEventsDTOS` quedando disponibles a nivel global del navegador y bajo el key definido en cada clase en el atributo estático `dtoName`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo de uso.
***

```js

new FrontEventsDTOS.Pages();

```
Creara una instancia del [PagesDTO](#pagesdto).

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FrontEventsSubscribers
***

Objeto global con los suscriptores de eventos cargados dinámicamente.

Todos los archivos `.js` que estén en la raíz del folder `resources/assets/commons/js/event-bus/subscribers` se registraran automáticamente como objetos instanciables dentro de `window.FrontEventsSubscribers` quedando disponibles a nivel global del navegador y bajo el key definido en cada clase en el atributo estático `subscriberName`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ejemplo de uso.
***

```js

new FrontEventsSubscribers.GeniusSportsMedia();

```
Creara una instancia del subscriber [GeniusSportsMedia](#geniussportsmedia).

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EventBus
***

Referencia global al [bus de eventos](#eventbus) bajo `window.EventBus`, permitiendo la suscripción y emisión de eventos desde cualquier parte de la aplicación.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DTOS para eventos.
***

Bajo el path `resources\assets\commons\js\event-bus\dtos` están ubicadas las clases que definen la data necesaria para despachar los eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Elementos Base
***

Bajo el path `resources\assets\commons\js\event-bus\dtos\classes` se encuentran las clases base para ser extendidas y reutilizar funcionalidades.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BaseDTO](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/BaseDTO.js)
***

Clase base que no se puede instanciar directamente y esta pensada para hacer extender las demás clases DTOS para eventos con métodos y atributos en común y reutilizables.

* Se encarga de obtener y setear los valores para los atributos de:
    * `validator`: Instancia de la clase [Validator](#validator).
    * `timestamp`
    * `locale`
    * `whiteLabelDomain`
    * `timezone`
    * `url`
    * `ip`
    * `navigator`
    * `screen`
    * `window`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserBaseDTO](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/UserBaseDTO.js)
***

Clase base que no se puede instanciar directamente que extiende de [BaseDTO](#basedto) y que esta destinada a ser extendida por las clases DTOS para eventos que cuenten con relación con la entidad de `Usuario` con un atributo común para compartir.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Validator](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/Validator.js)
***

Clase con métodos para realizar validaciones comunes y reutilizables.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[AmountCurrency](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/AmountCurrency.js)
***

Clase atributos para representar monto y moneda.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Provider](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/dtos/classes/Provider.js)
***

Clase con atributos para representar un proveedor.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clases
***


> :bulb: Todas estas clases extienden de [BaseDTO](#basedto) o [UserBaseDTO](#userbasedto) que a su vez extiende de [BaseDTO](#basedto) y por ende cuentan con los atributos y métodos definidos en estas clases base.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AuthenticationSuccessDTO
***

Clase con la data necesaria para los eventos:

* Eventos
    * [LoginFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginFrontSuccess.js)
    * [RegisterFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterFrontSuccess.js)
* Data
    * **_string_** `userIdEncrypted`
* dtoName
    * `AuthenticationSuccess`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AutoLockDTO
***

Clase con la data necesaria para el evento [AutoLock](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLock.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_int_** `months`
    * **_string_** `reason`

* dtoName
    * `AutoLock`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AutoLockFrontDTO
***

Clase con la data necesaria para el evento [AutoLockFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLockFront.js).

* dtoName
    * `AutoLockFront`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CasinoDTO
***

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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DepositFrontDTO
***

Clase con la data necesaria para el evento [DepositFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/DepositFront.js).

* Data
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
* dtoName
    * `DepositFront`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LiveCasinoDTO
***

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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LoginSuccessDTO
***

Clase con la data necesaria para el evento [LoginSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginSuccess.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
* dtoName
    * `LoginSuccess`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PagesDTO
***

Clase con la data necesaria para los eventos:

* Eventos
    * [Home](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/Home.js)
    * [LandingPage](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LandingPage.js)
    * [OptOutCookies](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/OptOutCookies.js)
* dtoName
    * `Pages`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PaymentMethodsDTO
***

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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RacebookDTO
***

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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RegisterStartDTO
***

Clase con la data necesaria para el evento [RegisterStart](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterStart.js).

* Data
    * **_boolean_** `isModal`
* dtoName
    * `RegisterStart`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RegisterSuccessDTO
***

Clase con la data necesaria para el evento [RegisterSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterSuccess.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_int_** `timestamp`
* dtoName
    * `RegisterSuccess`
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SportsbookDTO
***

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
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UserFirstDepositDTO
***

Clase con la data necesaria para el evento [UserFirstDeposit](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/UserFirstDeposit.js).

* Data
    * **_int_** `userId`
    * **_string_** `userIdEncrypted`
    * **_float_** `amount`
    * **_string_** `currency`
    * **_int_** `providerId`
* dtoName
    * `UserFirstDeposit`
### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos.
***

Bajo el path `resources\assets\commons\js\event-bus\events` están ubicadas las clases que definen los eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Elementos Base
***

Bajo el path `resources\assets\commons\js\event-bus\events\classes` se encuentran las clases base para ser extendidas y reutilizar funcionalidades.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BaseEvent](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/classes/BaseEvent.js)
***

Clase base que no se puede instanciar directamente y esta pensada para hacer extender las demás clases para eventos con métodos y atributos en común y reutilizables.

* Recibe en su constructor el DTO y una clase para validar si efectivamente el DTO es una instancia de dicha clase.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clases
***


> :bulb: Todas estas clases extienden de [BaseEvent](#baseevent) y por ende cuentan con los atributos y métodos definidos en estas clase base.

> :bulb: Cada clase recibe un DTO en su constructor y este se encarga de validar que coincida con el tipo definido por cada evento.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[AutoLock](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLock.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[AutoLockDTO](#autolockdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`AutoLock`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [UserAutoLockEvent](#userautolockevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[AutoLockFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/AutoLockFront.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[AutoLockFrontDTO](#autolockfrontdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`AutoLockFront`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Usa el mismo flujo que el definido en el evento de Backend [UserAutoLockEvent](#userautolockevent) con el único cambio que este se emite cuando se recibe respuesta correcta desde el Backend al envio del formulario.

> :warning: Este evento se emite usando el flujo de `PendingEvents`. No se emite inmediatamente, sino que se guarda en el almacenamiento local del navegador y se emite en la siguiente carga de la pagina.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[CasinoBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/CasinoBet.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[CasinoDTO](#casinodto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`CasinoBet`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [CasinoBetEvent](#casinobetevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[DepositFront](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/DepositFront.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[DepositFrontDTO](#depositfrontdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`DepositFront`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Usa el mismo flujo que el definido en el evento de Backend [DepositEvent](#depositevent) con los siguientes cambios:
* Se emite cuando se recibe respuesta correcta desde el Backend al envio del formulario y el formulario cuenta con un campo de monto `amount` .
* La moneda se toma de la definida por el usuario en su sesión.
> :warning: Este evento tiene mas razón de una intención de deposito que un deposito exitoso, ya que no se valida si el deposito fue exitoso o no, solo se emite cuando se recibe respuesta correcta desde el Backend al envio del formulario.

> :warning: Este evento se emite usando el flujo de `PendingEvents`. No se emite inmediatamente, sino que se guarda en el almacenamiento local del navegador y se emite en la siguiente carga de la pagina.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Home](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/Home.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PagesDTO](#pagesdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`Home`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Se emite cuando se accede a la pagina de inicio del sitio que su `pathname` es `/`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LandingPage](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LandingPage.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PagesDTO](#pagesdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`LandingPage`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Se emite cuando se accede a cualquier pagina del sitio que no sea el inicio, ósea que su `pathname` no sea `/`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LiveCasinoBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LiveCasinoBet.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[LiveCasinoDTO](#livecasinodto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`LiveCasinoBet`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [LiveCasinoBetEvent](#livecasinobetevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LoginFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginFrontSuccess.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[AuthenticationSuccessDTO](#authenticationsuccessdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`LoginFrontSuccess`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Usa el mismo flujo que el definido en el evento de Backend [UserLoginEvent](#userloginevent) con el único cambio que este se emite cuando se recibe respuesta correcta desde el Backend al envio del formulario.

> :warning: Este evento se emite usando el flujo de `PendingEvents`. No se emite inmediatamente, sino que se guarda en el almacenamiento local del navegador y se emite en la siguiente carga de la pagina.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[LoginSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/LoginSuccess.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[LoginSuccessDTO](#loginsuccessdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`LoginSuccess`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [UserLoginEvent](#userloginevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[OptOutCookies](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/OptOutCookies.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PagesDTO](#pagesdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`OptOutCookies`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Se emite cuando se accede a la pagina de inicio del sitio que su `pathname` es `/` y que se ha enviado el parámetro `opt_out_cookies` con el valor `true`.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[PaymentMethodsDeposit](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/PaymentMethodsDeposit.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[PaymentMethodsDTO](#paymentmethodsdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`PaymentMethodsDeposit`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [DepositEvent](#depositevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RacebookBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RacebookBet.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RacebookDTO](#racebookdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`RacebookBet`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [RacebookBetEvent](#racebookbetevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RegisterFrontSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterFrontSuccess.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[AuthenticationSuccessDTO](#authenticationsuccessdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`RegisterFrontSuccess`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Usa el mismo flujo que el definido en el evento de Backend [UserRegistrationEvent](#userregistrationevent) con el único cambio que este se emite cuando se recibe respuesta correcta desde el Backend al envio del formulario.

> :warning: Este evento se emite usando el flujo de `PendingEvents`. No se emite inmediatamente, sino que se guarda en el almacenamiento local del navegador y se emite en la siguiente carga de la pagina.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RegisterStart](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterStart.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RegisterStartDTO](#registerstartdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`RegisterStart`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

Este evento se emite cuando el usuario abre el formulario de registro en el sitio.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[RegisterSuccess](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/RegisterSuccess.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[RegisterSuccessDTO](#registersuccessdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`RegisterSuccess`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [UserRegistrationEvent](#userregistrationevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[SportsbookBet](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/SportsbookBet.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[SportsbookDTO](#sportsbookdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`SportsbookBet`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [SportsbookBetEvent](#sportsbookbetevent).

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[UserFirstDeposit](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/events/UserFirstDeposit.js)
***


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data
***

[UserFirstDepositDTO](#userfirstdepositdto)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventName
***

`UserFirstDeposit`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flujo
***

> :warning: Este evento se emite cuando la [propagación de eventos de Backend](#propagación-de-eventos-del-backend-al-frontend) es activada. En tal caso, el evento que se propaga desde el Backend es [UserFirstDepositEvent](#userfirstdepositevent).

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Subscribers.
***

Bajo el path `resources\assets\commons\js\event-bus\subscribers` están ubicadas las clases que definen los subcribers para oír eventos definidos por cada uno y realizar acciones basadas en dichos eventos.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Elementos Base
***

Bajo el path `resources\assets\commons\js\event-bus\subscribers\classes` se encuentran las clases base para ser extendidas y reutilizar funcionalidades.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BaseSubscriber](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/classes/BaseSubscriber.js)
***

Clase base que no se puede instanciar directamente y esta pensada para hacer extender las demás clases para subcribers.

* Recibe en su constructor un arreglo de DTOS [EventSubscriberMapper](#eventsubscribermapper).
* Se encarga de suscribir cada callback asociado a cada evento definido en el arreglo de DTOS en el Bus de eventos.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EventSubscriberMapper](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/classes/EventSubscriberMapper.js)
***

Clase DTO que define el mapeo entre un evento y su callback.

* Recibe en su constructor:
    * Nombre del evento: Valida que ese nombre de evento este definido en [FrontEventsEnabled](#fronteventsenabled).
    * Callback: valida que sea una función.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Subscribers actuales.
***


> :bulb: Todas las clases de subcribers extienden de [BaseSubscriber](#basesubscriber) para suscribir callbacks a eventos en el Bus de eventos.

> :bulb: Cada clase define en su constructor el arreglo de DTOs [EventSubscriberMapper](#eventsubscribermapper) con el mapeo entre eventos y callbacks.

> :bulb: Al crear una instancia de un subscriber se ejecutara su constructor y se suscribirán los callbacks asociados a los eventos definidos iniciando su escucha en el Bus de eventos.

> :bulb: Tenga presente que cuando instancie el subscriber y se empiece a escuchar los eventos este, este preparado con todas sus dependencias cargadas y disponibles para evitar errores en tiempo de ejecución. De igual manera asegúrese de inicializar el subscriber en el momento adecuado antes de la emisión de los eventos que este escuchando.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[GeniusSportsMedia](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/GeniusSportsMedia.js)
***

Clase que suscribe y toma los eventos para incrustar los tag con los scripts de Genius Sports Media necesarios por cada evento.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recursos.
***


[Video demo.](https://drive.google.com/file/d/1Hqi7HZHn_XjCU84jFq4jI8D4K_dS_cW_/view?usp=drive_link)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

* [Home](#home)
* [LandingPage](#landingpage)
* [RegisterStart](#registerstart)
* [RegisterSuccess](#registersuccess)
* [RegisterFrontSuccess](#registerfrontsuccess)
* [LoginSuccess](#loginsuccess)
* [LoginFrontSuccess](#loginfrontsuccess)
* [UserFirstDeposit](#userfirstdeposit)
* [PaymentMethodsDeposit](#paymentmethodsdeposit)
* [DepositFront](#depositfront)
* [CasinoBet](#casinobet)
* [LiveCasinoBet](#livecasinobet)
* [RacebookBet](#racebookbet)
* [SportsbookBet](#sportsbookbet)
* [AutoLock](#autolock)
* [AutoLockFront](#autolockfront)
* [OptOutCookies](#optoutcookies)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;subscriberName
***

`GeniusSportsMedia`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EventMap](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/GeniusSport/EventMap.js)
***

Arreglo de objetos que definen el mapeo entre los eventos del Frontend que se quieren oír, sus correspondientes Endpoints de Genius Sports Media y parámetros.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[GoogleAnalyticsEventSubscriber](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/GoogleAnalyticsEventSubscriber.js)
***

Clase que suscribe y envia los eventos a Google Analytics.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos
***

* [Home](#home)
* [LandingPage](#landingpage)
* [RegisterStart](#registerstart)
* [RegisterSuccess](#registersuccess)
* [RegisterFrontSuccess](#registerfrontsuccess)
* [LoginSuccess](#loginsuccess)
* [LoginFrontSuccess](#loginfrontsuccess)
* [UserFirstDeposit](#userfirstdeposit)
* [PaymentMethodsDeposit](#paymentmethodsdeposit)
* [DepositFront](#depositfront)
* [CasinoBet](#casinobet)
* [LiveCasinoBet](#livecasinobet)
* [RacebookBet](#racebookbet)
* [SportsbookBet](#sportsbookbet)
* [AutoLock](#autolock)
* [AutoLockFront](#autolockfront)
* [OptOutCookies](#optoutcookies)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;subscriberName
***

`GoogleAnalyticsEventSubscriber`

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EventMap](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/subscribers/GoogleAnalytics/EventMap.js)
***

Arreglo de objetos que definen los eventos del Frontend que se quieren oír.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gestión de Eventos diferida.
***

Se cuenta con una clase para almacenar y emitir eventos del Frontend que persiste temporalmente, utilizando `sessionStorage` como mecanismo de almacenamiento.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[PendingFrontEvents](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/PendingFrontEvents.js)
***


Permite guardar eventos pendientes en el almacenamiento de sesión y emitirlos posteriormente, asegurando que ningún evento importante se pierda, por ejemplo, durante recargas de página o cambios de contexto.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Agregar evento pendiente.
***

Se cuenta con el método `add` para registrar un evento en `sessionStorage` con un identificador único para emitirlo posteriormente.

Utiliza `window.crypto.randomUUID()` si está disponible, o `uuidv4()` como alternativa, para generar identificadores únicos.

* Parámetros:
    * Nombre del evento: Nombre del evento que se desea registrar.
    * Nombre del DTO: Nombre del DTO que se desea enviar con el evento.
    * Datos: Arreglo con los datos del DTO que se desea enviar con el evento. Debe ser un arreglo y el orden de los datos debe ser el mismo que el de la clase DTO.
* Ejemplo de uso:
```js

import { PendingFrontEvents } from './event-bus/PendingFrontEvents';

PendingFrontEvents.add(
    FrontEvents.LandingPage.eventName,
    FrontEventsDTOS.Pages.dtoName,
    []
);

```
Esto agregara el evento [LandingPage](#landingpage) junto con el [PagesDTO](#pagesdto) con un identificador único y lo almacenara en `sessionStorage`.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Despachar eventos pendientes.
***

Se cuenta con el método `emitAll` para emitir todos los eventos pendientes.

Recorre todos los eventos pendientes almacenados, los emite usando el sistema global de eventos ([EventBus](#eventbus)) y luego los elimina de `sessionStorage`.

Solo se emiten eventos que el nombre del evento este habilitados en [FrontEventsEnabled](#fronteventsenabled).

> :warning: Asegúrese de inicializar y ejecutar este método en el momento adecuado para que los eventos se emitan correctamente y sus listeners estén activos.

> :warning: La emisión se encuentra encapsulada en un bloque try-catch para manejar cualquier error que pueda ocurrir durante la emisión de los eventos y evitar que el proceso se detenga.

> :bulb: Se invoca este método en [template.js](https://github.com/micasino/site/blob/master/resources/assets/commons/js/template.js) en su constructor, para emitir todos los eventos pendientes en el momento de cargar la página.

* Ejemplo de uso:
```js

import { PendingFrontEvents } from './event-bus/PendingFrontEvents';

PendingFrontEvents.emitAll();

```
Esto emitirá todos los eventos pendientes.

## &nbsp;&nbsp;&nbsp;&nbsp;Propagación de eventos del Backend al Frontend.
Se diseño un mecanismo para propagar eventos del Backend al Frontend.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recursos.
***


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Diagrama de secuencia.
***

![Propuesta-Propagacion_Eventos_Back.jpg](https://drive.google.com/uc?export=view&id=18S6VqjQ4PfIdDwzb_d43_Vp-PmWLbjiT)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Video Arquitectura.
***

[Explicación Arquitectura.](https://drive.google.com/file/d/1WXivW3cqIpI7Q6GyZ_xHstH8J84ZEmOd/view?usp=drive_link)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Video demo.
***

[Demo Arquitectura.](https://drive.google.com/file/d/1O0zLUR1S981aUTKTQiYURLv8nzz304JT/view?usp=drive_link)

Las partes mas relevantes son:

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Configuración de propagación.
***

Se cuenta con una configuración bajo el flujo de configuraciones de la aplicación para activar o desactivar la propagación de eventos del Backend al Frontend, esta se usa en el flujo para validar si se deben realizar las acciones necesarias o no. La key de la configuración es `propagation_back_end_events` y la valor es `true` o `false`.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Guardar eventos en BD.
***


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Subscriber.
***

Tenemos el [FrontEventSubscriber](#fronteventsubscriber) que se encarga de suscribir y guardar los eventos en BD relacionando el usuario  y la data de cada evento.

Este valida que la configuración de propagación de eventos del Backend al Frontend este activada para poder guardar los eventos en BD.

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Modelo [FrontEvent](https://github.com/micasino/site/blob/master/app/Services/FrontEvent/FrontEvent.php)
***

En BD se guardan los eventos en el tabla `front_events` y se genero el modelo `FrontEvent` para gestionar la interacción con dicha tabla.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Campos Modelo.
***

* `user_id`: Identificador único del usuario que emitió el evento.
* `event_name`: Nombre del evento emitido tomado del metodo `eventName` de cada clase de evento.
* `data`: Datos del evento emitido tomados de la clase de eventos.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tomar los eventos en BD en cada carga de página.
***

Tenemos un `ViewComposer` [FrontEventComposer](https://github.com/micasino/site/blob/master/app/View/Composers/FrontEventComposer.php) que se encarga:

* Ejecutarse solo cuando se carga la página, ósea cuando se cargue el balde [template](https://github.com/micasino/site/blob/master/resources/views/template.blade.php).
* Validar si el usuario está autenticado y si la configuración de propagación de eventos del Backend al Frontend está activada.
* Obtener los eventos del usuario usando bloqueo atómico para evitar duplicados en peticiones simultaneas y luego pasar esa data a la vista.
    * Los pasa a la vista bajo el key `events_front`.
* Eliminar los eventos una vez obtenidos para evitar duplicados en futuras cargas de página.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enviar los eventos al Frontend.
***


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Blade [backend-events](https://github.com/micasino/site/blob/master/resources/views/scripts/external/backend-events.blade.php)
***

Tenemos el Blade que se encarga de validar si el arreglo `$events_front` cuenta datos y en incluir el script javascript [BackendEvents](#backendevents) necesario para procesar y propagar los eventos en el Frontend.


#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[BackendEvents](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/backend-events/BackendEvents.js)
***

Esta clase se encarga de recibir el arreglo de eventos y procesarlos para propagarlos al Frontend.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Emitir eventos.
***

Se cuenta con el método `bindEvents` para emitir un evento en el Bus de eventos.

* Recorre el arreglo de eventos recibidos del back.
* Valida que el evento este mapeado en el arreglo [EventMap](#eventmap).
* Emite el evento en el [EventBus](#eventbus).

> :warning: Cada iteración de evento se encuentra encapsulada en un bloque try-catch para manejar cualquier error que pueda ocurrir durante la emisión de los eventos y evitar que el proceso se detenga.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[EventMap](https://github.com/micasino/site/blob/master/resources/assets/commons/js/event-bus/backend-events/EventMap.js)
***

Arreglo de objetos que definen el mapeo entre los eventos del Backend que se quieren propagar y sus correspondientes clases de eventos y DTOs del Frontend.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key
***

Es el nombre del evento emitido en el Backend. Por ejemplo: `user_registration`.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;event
***

Es la instancia de la clase de evento que se quiere emitir, tomados del arreglo [FrontEvents](#frontevents). Por ejemplo: `FrontEvents.RegisterSuccess`.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dto
***

Es la instancia de la clase de DTO que se quiere emitir junto con el evento, tomados del arreglo [FrontEventsDTOS](#fronteventsdtos). Por ejemplo: `FrontEventsDTOS.RegisterSuccess`.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;args
***

Es una función que recibe los datos del evento del back y devuelve un arreglo que debe coincidir con los requeridos por el [dto](#dto) y el orden que este los requiere.

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventos.
***


* [UserRegistrationEvent](#userregistrationevent) emite [RegisterSuccess](#registersuccess).
* [UserLoginEvent](#userloginevent) emite [LoginSuccess](#loginsuccess).
* [UserFirstDepositEvent](#userfirstdepositevent) emite [UserFirstDeposit](#userfirstdeposit).
* [DepositEvent](#depositevent) emite [PaymentMethodsDeposit](#paymentmethodsdeposit).
* [CasinoBetEvent](#casinobetevent) emite [CasinoBet](#casinobet).
* [LiveCasinoBetEvent](#livecasinobetevent) emite [LiveCasinoBet](#livecasinobet).
* [RacebookBetEvent](#racebookbetevent) emite [RacebookBet](#racebookbet).
* [SportsbookBetEvent](#sportsbookbetevent) emite [SportsbookBet](#sportsbookbet).
* [UserAutoLockEvent](#userautolockevent) emite [AutoLock](#autolock).