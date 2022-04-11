# TransportService

## Queries

## Commands
* NewTransportReservation - command received through broker, which allows creating new reservation. The service validates the transport availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelTransportReservation - command received through broker, which cancels the reservation if it was already in accepted state. The places for such transport are restored to the pool of free places for transport.

## Publishing
* TransportViewContract - event to inform about change of the availability of single transport. It is published when new transport is created, of number of free seats have changed for the specific transport. Such events can be consumed to create the view for getting the information about the available transports for querying with some acceptable delay of the real state.
* TransportReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the places in transport were reserved for it
* TransportReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free places in the requested transport

# TODO