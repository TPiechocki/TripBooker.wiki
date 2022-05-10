# Common schemas

## Event databases
Multiple databases collect data using event sourcing. Such databases are marked on schemas with **Model** suffix in their name and are represented thereby in related business models. However, under the hood, they contain a common SQL table structure presented below. The types of events available for each event table will be described under the schemas with such tables.

![eventDB](https://user-images.githubusercontent.com/47703657/167298656-69cd2f36-94cb-4c64-8a97-0be956bea9d9.png)

Type is the name of the event, while the data object of the event  serialized to a JSON. StreamId is representing the id of the related business entity which is created dynamically from the events.


# Service specific schemas
The data is stored mainly in PostgreSQL, and if it is not specified differently it should be assumed that data is in SQL form.

## Hotel service

The main two tables used by Hotel Service are HotelOption and RoomOption. Those tables are connected with a one-to-many relationship. Each hotel has a number of rooms, and each room is part of exactly one hotel. HotelOption contains information on the hotel itself such as the name, description, rating, whether the hotel offers all-inclusive service and the price modifier that is used to calculate prices. This table also holds information on which country is the hotel located in and what is the code of the closest airport. RoomOption holds the information on the type of room, hotel where the room is located and the price modifier which is used for price calculation.

There are also event tables, in code represented as HotelModel and ReservationModel objects. First type of objects define the availability of the hotel rooms on every day (it is worth to note that list can be stored as it is serialized to JSON as event data anyway). While reservation objects contain information about the rooms reserved within single order and period of the stay.

![hotelsDB](https://user-images.githubusercontent.com/45341062/167453755-4150d853-4686-47a7-8c7a-8a336e9086f7.png)

Events for HotelModel representation:

* NewHotelDayEventData - defines all fields of business objects
* OccupatonUpdateEvent - contains update of the available rooms as a delta number for each type of room, e.g. after some rooms are reserved

Events for reservation representation:

* NewReservationEventData - fills all business data about reservation and switches reservation to "New" status
* ReservationAcceptedEventData - contains final price for the reservation and changes status to "Accepted"
* ReservationCancelledEventData - changes status of the reservation to "Cancelled"
* ReservationConfirmedEventData- changes status of the reservation to "Confirmed"
* ReservationRejectedEventData- changes status of the reservation to "Rejected"


Hotel also saves the timestamp of the last read event from HotelModel in MongoDB, because it asynchronously publishes hotel availability updates after any change.


## Transport service

For transport, the main tables are TransportModel and TransportOption. They relate to each other - transport option provides static options for a specific transport instance. The TransportModel stores the information about the instance, so date of departure, available places and ticket price. It is linked to TransportOption through TransportOptionId. 

ReservationModel has information about a specific reservation of the single transport.

![DatabaseSchemas1-Transports drawio](https://user-images.githubusercontent.com/45341062/167454636-4b00f197-9913-4780-9e10-d202512818b2.png)

Events for TransportModel representation:

* NewTransportEventData - defines all fields of business objects
* TransportPlaceUpdateEvent- contains update of the available places as a delta number of seats, e.g. after reservation is made

Reservation object contains analogical events as the reservation for the hotel.

Analogically to hotels, transport saves the timestamp of the last read event from TransportModel in MongoDB, in order to asynchronously publish transport availability updates after any change.

## Payment service

The payment service uses one main business table. This is pretty straightforward, we need a price of the order and status of the payment.

There is also an additional table with temporal content to save timestamps for new orders. When orders aren't paid within 1 minute, they expire and this table is used to quickly get the list of payments in that window. After the order is checked after 1 minute, it is removed from this table.

![DatabaseSchemas1-Payments drawio](https://user-images.githubusercontent.com/45341062/167456682-43500a11-4c47-43f4-a691-60a96d14e81e.png)

Events for PaymentModel:

* NewPaymentEventData - contains id and price and switches payment to "New" status
* PaymentAcceptedEventData- changes status to "Accepted"
* PaymentRejectedEventData- changes status to "Rejected"
* PaymentTimeoutEventData- changes status to "InProgress"
* PaymentInProgressEventData- changes status to "Timeout"


## Travel agency
This service in PostgreSQL only contain cached view tables available for fast querying of the data about hotels and transports.

![travelagency](https://user-images.githubusercontent.com/45341062/167457455-2b1c87d9-b146-4c72-84c4-f5d48fbebac2.png)

Also, the data of the saga instances is saved in MongoDB, but this data is described in detail in Saga page.