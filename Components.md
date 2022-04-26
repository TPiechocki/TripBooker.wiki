# App components

## TransportService
Service to handle data related to transport options. This service is the source of information about available transports. It is responsible to check the availability of free places for transport in reservation process, saves such reservation if possible and removes the reserved spots from the pool of available places.

## HotelService
Service analogical to transport service, but handles the data about hotels and room reservations. It is the source of information about hotels, their metadata like room types, available boards etc. It also is the source of the information about the number of free rooms. On the command side, it is responsible to validate the reservation against the current state of the hotel rooms' availability and persisting such reservation if possible.

## TOService
This service represents the tour operator, so this service is responsible for aggregating the data about hotels and transports (in our case single sources) and making this data available for travel agencies. From the business point of view, such service could handle multiple travel agencies as well as multiple hotel or transport sources, so it will update offers' availability based on reservations' information and updates from hotels or transport sources.  TODO: probably remove info about aggregating data, and add info about informing reservations.

## TravelAgencyService
This service aggregates the data from a tour operator (possibly it could be related to multiple tour operators, but we have a single one in our case). On the query side, it allows searching for offers. And on the command side, it is an entry point for making reservations. So this service is responsible for managing sagas related to the reservation and buy process.  TODO: probably update the information that it aggregates information from hotels and transport in our case as we do not persist data on TO level

## PaymentService
Service to handle payment process after the reservation is confirmed. It gets information from TravelAgencyService when the payment for a confirmed reservation is needed and sends the information back about accepted payment when the payment process is finished successfully.

## WebAPI
It is the entry point of backend side of our whole application. It acts as an API gateway for all client-side actions. It also handles the authentication and authorization process.

# TODO
put payment timeout responsibility in proper prace
update tour operator responsibilities