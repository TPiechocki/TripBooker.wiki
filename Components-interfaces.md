# TransportService

## Queries (through a broker)

## Commands (through a broker)
* NewHotelReservation- command received through a broker, which allows creating a new reservation. The service validates the hotel availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelHotelReservation - command received through a broker, which cancels the reservation if it was already in the 'Accepted' or 'Confirmed' state. The rooms reserved for a given period are restored to the pool of free rooms in that period.
* ConfirmHotelReservation - command received through a broker, which confirms the reservation if it is in the 'Accepted' state. 

## Publishing events
* HotelReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the required rooms in the specified hotel were reserved for a given period of time.
* HotelReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free rooms in the requested period of time.


# TransportService

## Queries (through a broker)

## Commands (through a broker)
* NewTransportReservation - command received through a broker, which allows creating a new reservation. The service validates the transport availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelTransportReservation - command received through a broker, which cancels the reservation if it was already in the 'Accepted' or 'Confirmed' state. The places for such transport are restored to the pool of free places for transport.
* ConfirmTransportReservation - command received through a broker, which confirms the reservation if it is in the 'Accepted' state. 

## Publishing events
* TransportReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the places in transport were reserved for it.
* TransportReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free places in the requested transport.


# TravelAgency

## Queries (through a broker)
* Destinations - provides the list of all destinations for the trips.

## Commands (through a broker)
* SubmitOrder - command forwarded from API which initiates the Order saga. Further details about the saga can be found on the wiki page about Sagas.

## Consumers
* ManyTransportsViewContract - an event created by TransportService with an update containing information about available places for specific transports. This information is used to maintain the view for getting information about transports' availability.


# WebAPI

## Queries (through REST API)
* Destinations - provides the list of all destinations for the trips. The action is performed by TravelAgencyService.

## Command (through REST API)
* SubmitOrder - initializes the order process of the selected offer. This initiates the saga in the TravelAgencyService.


# TODO
payments
everything to final state at the end of the implementation