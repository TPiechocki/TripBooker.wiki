# Common schemas

## Event databases
Multiple databases collect data using event sourcing. Such databases are marked on schemas with **Model** at the end of their name and are represented thereby related business models. However, under the hood, they contain a common SQL table structure presented below. The types of events available for each event table will be described under the schemas with such tables.

![obraz](https://user-images.githubusercontent.com/47703657/167298656-69cd2f36-94cb-4c64-8a97-0be956bea9d9.png)


# Service specific schemas

## Hotel service

The main two tables used by Hotel Servis are HotelOption and RoomOption. Those tables are connected with a one-to-many relationship. Each hotel has a number of rooms and each room is part of exactly one hotel. HotelOption contains information on the hotel itself such as the name, description, rating, whether the hotel offers all-inclusive service and the price modifier that is used to calculate prices. This table also holds information on which country is the hotel located in and what is the code of the closest airport. RoomOption holds the information on the type of room, hotel where the room is located and the price modifier which is used for price calculation.

There are also event tables, in code represented as HotelOccupationModel and ReservationModel objects. These objects store details about specific reservations and occupation status of specific hotels.

![obraz](https://user-images.githubusercontent.com/47703657/167298590-f05cf728-2c5e-4116-8b33-96532b39f683.png)


## Transport service

For transport, the main tables are TransportModel and TransportOption. They relate to each other - transport option provides static options for a specific transport instance. The TransportModel stores the information about the instance, so date of departure, available places and ticket price. It is linked to TransportOption through TransportOptionId. 

ReservationModel has information about a specific reservation.

![DatabaseSchemas-Transports drawio](https://user-images.githubusercontent.com/47703657/167298956-28b8db9f-68a7-44df-ba2c-ea053b22ca7e.png)



## Payment service

The payment service only uses one table. This is pretty straightforward, we need a price of the order and status of the payment.

![obraz](https://user-images.githubusercontent.com/47703657/167298739-125e3d84-ab03-425b-adce-b55ba4889569.png)



