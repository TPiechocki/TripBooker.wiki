# TransportService

## Queries

## Commands
* NewTransportReservation - command received through broker, which allows creating new reservation. The service validates the transport availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelTransportReservation - command received through broker, which cancels the reservation if it was already in accepted state. The places for such transport are restored to the pool of free places for transport.

## Publishing
* TransportReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the places in transport were reserved for it
* TransportReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free places in the requested transport

# TODO