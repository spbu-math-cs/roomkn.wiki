# REST API

По умолчанию все ответы отправляются в виде application/json, если не сказано иное.

## /api/v0/rooms

* ### GET /api/v0/rooms

  Возможные параметры запроса:

  * `offset`=Integer (сколько комнат из списка надо сбросить из начала)
  * `limit`=Integer (максимальное кол-во возвращаемых комнат)

  Ответы:

  * 200 - Ok: в поле `rooms` возвращается список укороченной инфы о комнатах  [`ShortRoomInfo`](#short-room-info)
  

* ### GET /api/v0/rooms/{room_id}
  Ответы:
  * 200 - Ok: в поле `room` полная информация о комнате [`FullRoomInfo`](#full-room-info)
  * 404 - Not Found: Если комнаты с таким `room_id` нет

* ### GET /api/v0/rooms/{room_id}/reservations
  Ответы:
  * 200 - Ok: в поле `reservations` возварщается список резерваций для комнаты [`Reservation`](#reservation)
  * 404 - Not Found: Если комнаты с таким `room_id` нет



## /api/v0/reserve

* ### POST /api/v0/reserve
  Тело: 
    В поле `reservation` объект [`Reservation`](#reservation)

  Ответ:
    * 201 - Created: Коллизий небыло, резервация была зарегистрирована
    * 400 - Bad Request: Резервация не валидна, в body будет просто сообщение ошибки
    * 409 - Conflict: Когда случилась коллизия с текущими резервациями 


## /api/v0/users



## /api/v0/groups



## /api/v0/login



## /api/v0/register



## /api/v0/login



## /api/v0/account



# Data Structure

* ## Short Room Info
  * `id`=Integer
  * `name`=String
* ## Full Room Info
  * `id`=Integer
  * `name`=String
  * `description`=String
* ## Reservation
  * `id`=Integer
  * `user_id`=Integer
  * `from`=Instant
  * `until`=Instant
  * `room_id`=Integer