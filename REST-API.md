# REST API

По умолчанию все ответы отправляются в виде application/json, если не сказано иное.

## /api/v0/rooms

* ### GET /api/v0/rooms

  Возможные параметры запроса:

  * `offset`=Integer (сколько комнат из списка надо сбросить из начала)
  * `limit`=Integer (максимальное кол-во возвращаемых комнат)

  Ответы:

  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возвращается список укороченной инфы о комнатах  [`ShortRoomInfo`](#short-room-info)
  

* ### GET /api/v0/rooms/{room_id}
  Ответы:
  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возвращается полная информация о комнате [`RoomInfo`](#room-info)
  * [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): Если комнаты с таким `room_id` нет

* ### (session auth, permissions={"rooms.create"}) PUT /api/v0/rooms/create
  Тело:
    Принимается объект [`Unregistered Room Info`](#unregistered-room-info)
  Ответ:
  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): комната создана, в теле ответа возврщается JSON с единственным полем `id` -- id созданной комнаты
  * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Запрос некорректен.
  * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны.
  * [`403 Forbidden`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403): Пользователь авторизован, но у него нет необходимых разрешений.

* ### (session auth, permissions={"rooms.edit"}) PUT /api/v0/rooms/{room_id}/edit
  Тело:
    Принимается объект [`Unregistered Room Info`](#unregistered-room-info)
  Ответ:
  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): данные комнаты обновлены
  * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Запрос некорректен.
  * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны.
  * [`403 Forbidden`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403): Пользователь авторизован, но у него нет необходимых разрешений.
  * [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): Если комнаты с таким `room_id` нет

* ### (session auth, permissions={"rooms.remove"}) DELETE /api/v0/rooms/{room_id}/remove
  Ответ:
  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): комната удалена
  * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Запрос некорректен.
  * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны.
  * [`403 Forbidden`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/403): Пользователь авторизован, но у него нет необходимых разрешений.
  * [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): Если комнаты с таким `room_id` нет

* ### GET /api/v0/rooms/{room_id}/reservations
  Ответы:
  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возварщается список резерваций для комнаты [`Reservation`](#reservation)
  * [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): Если комнаты с таким `room_id` нет



## /api/v0/reserve

* ### POST /api/v0/reserve
  Тело: 
    Принимается объект [`UnregisteredReservation`](#unregistered-reservation)

  Ответ:
    * [`201 Created`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201): Коллизий не было, резервация была зарегистрирована, возвращается [`Reservation`](#reservation)
    * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Резервация не валидна, в body будет просто сообщение ошибки
    * [`409 Conflict`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409): Когда случилась коллизия с текущими резервациями 


## /api/v0/users


* ### GET /api/v0/users

  Возможные параметры запроса:

  * `offset`=Integer (сколько пользователей из списка надо сбросить из начала)
  * `limit`=Integer (максимальное кол-во возвращаемых пользователей)

  Ответы:

  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возвращается список укороченной инфы о пользователях  [`ShortUserInfo`](#short-user-info)


* ### GET /api/v0/users/{user_id}
  Ответы:

  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возвращается полная информация о пользователях  [`UserInfo`](#user-info)
  * [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404): пользователь не найден

* ### POST /api/v0/users
  Только в дебаг режиме
  
  Тело:
    Принмает объект [RegisterUserInfo](#register-user-info)
  
  Ответы:

  * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возвращается полная информация о пользователях [`UserInfo`](#user-info)

## /api/v0/groups

  * ### GET /api/v0/groups
  * ### GET /api/v0/groups/{groud_id}
  * ### POST /api/v0/groups

## /api/v0/login

* ### POST /api/v0/login
  В теле:
    Принимает объект [LoginUserInfo](#login-user-info)

  Ответ:
    * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Пользователь залогинен, возвращаются куки файлы. (Есть еще csrf token)
    * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Пользователь не найден или не подошел пароль.

* ### POST /api/v0/login
  В теле:
    Принимает объект [LoginUserInfo](#login-user-info)

  Ответ:
    * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Пользователь залогинен, возвращаются куки файлы. (Есть еще csrf token)
    * [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400): Пользователь не найден или не подошел пароль.

* ### DELETE /api/v0/logout

  Ответ:
    * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Текущий токен инвалидирован, куки удалены.
    * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны. 

## /api/v0/auth/validate-token

* ### (session auth) GET /api/v0/auth/validate-token

  Ответ:
    * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Авторизационные куки есть, в теле возвращается json с единственным полем`id` -- id авторизованного пользователя
    * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны.

## /api/v0/register

* ### POST /api/v0/register
  В теле:
    Принимает объект [UnregisteredUserInfo](#unregistered-user-info)

  Ответ:
    * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): Пользователь создан, возвращаются куки файлы. (Есть еще csrf token)
    * [`409 Conflict`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/409): Пользователь уже создан(хотим уникальные `username` и `email`).


## /api/v0/account

  * ### GET /api/v0/account

  * ### GET /api/v0/account/groups

  * ### GET /api/v0/account/reservations

  * ### (session auth) GET /api/v0/account/permissions
    Ответ:
      * [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200): возварщается список разрешений для аторизованного пользователя [id: String]
      * [`401 Unauthorized`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401): Авторизационные куки отсутствуют, просрочены или некорректны.



# Data Structure

* ## Short Room Info
  * `id`=Integer
  * `name`=String
* ## Room Info
  * `id`=Integer
  * `name`=String
  * `description`=String
* ## Unregistered Room Info
  * `name`=String
  * `description`=String
* ## Reservation
  * `id`=Integer
  * `user_id`=Integer
  * `from`=Instant
  * `until`=Instant
  * `room_id`=Integer
* ## Unregistered Reservation
  * `user_id`=Integer
  * `from`=Instant
  * `until`=Instant
  * `room_id`=Integer
* ## Short User Info
  * `id`=Integer
  * `username`=String
* ## User Info
  * `id`=Integer
  * `username`=String
  * `email`=String
* ## Login User Info
  * `username`=String
  * `password`=String
* ## Unregistered User Info
  * `username`=String
  * `email`=String
  * `password`=String