# TransportService

## Queries (through broker)

## Commands (through broker)
* NewTransportReservation - command received through broker, which allows creating new reservation. The service validates the transport availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelTransportReservation - command received through broker, which cancels the reservation if it was already in 'Accepted' or 'Confirmed' state. The places for such transport are restored to the pool of free places for transport.

## Publishing events
* ManyTransportsViewContract - event to inform about change of the availability of multiple transports. It is published when new transport is created, or when the number of free seats have changed for the specific transport. It contains information about transport details such departure and destination, date of the transport, number of available places and current price. Such events can be consumed to create the view for getting the information about the available transports for querying with some acceptable delay to the real state.
* TransportReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the places in transport were reserved for it.
* TransportReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free places in the requested transport.


# TravelAgency

## Queries (through broker)
* Destinations - provides the list of all destinations for the trips.

## Commands (through broker)
* SubmitOrder - command forwarded from API which initiates the Order saga. Further details about the saga can be found on the wiki page about Sagas.

## Consumers
* ManyTransportsViewContract - event created by TransportService with update containing information about available places for specific transports. This information is used to maintain the view for getting information about transports' availability.


# WebAPI

## Queries (through REST API)
* Destinations - provides the list of all destinations for the trips. The action is performed by TravelAgencyService.

## Command (through REST API)
* SubmitOrder - initializes the order process of the selected offer. This initiates the saga in the TravelAgencyService.


# TODO
hotels 
payments
everything to final state at the end of implementation