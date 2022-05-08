# App components

## TransportService
Service to handle data related to transport options. This service is the source of information about available transports. It is responsible to check the availability of free places for transport in reservation process, saves such reservation if possible and removes the reserved spots from the pool of available places.

## HotelService
Service analogical to transport service, but handles the data about hotels and room reservations. It is the source of information about hotels, their metadata like room types, available boards etc. It also is the source of the information about the number of free rooms. On the command side, it is responsible to validate the reservation against the current state of the hotel rooms' availability and persisting such reservation if possible.

## TravelAgencyService
This service aggregates the data from a tour operator (possibly it could be related to multiple tour operators, but we have a single one in our case). On the query side, it aggregates the data about transports and hotel, so it allows searching for offers. And on the command side, it is an entry point for making reservations. So this service is responsible for managing saga related to the reservation and buy process, which aggregates information about hotel reservation, transport reservations and payment.

## PaymentService
Service to handle payment process after the reservation is confirmed. It gets information from TravelAgencyService when the payment for a confirmed reservation is needed and sends the information back about accepted payment when the payment process is finished successfully. It also tracks the time of the payment process and times out the payment which are not completed within one minute.

## TourOperatorService
This service represents the tour operator. In our case, this service only receives the information about successful orders of the trips.

## WebAPI
It is the entry point of backend side of our whole application. It acts as an API gateway for all client-side actions. It also handles the authentication and authorization process.

## Frontend
It is the user interface which uses only the data and actions available through the API.