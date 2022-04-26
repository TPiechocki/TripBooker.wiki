# OrderSaga
It is a saga used to process the trip order. It starts with submitting the reservation, continues with handling it and then closes successfully after positive payment.

## Saga steps
For the successful flow of the saga, the following steps would be executed:
1. SubmitOrder received - saga initiates after SubmitOrder event is received from the client.
2. Send NewTransportReservation for first transport - sends event to TransportService to create the reservation for transport
3. TransportReservationAccepted received for first transport - it confirms that there were available places, and they were reserved
4. Send NewTransportReservation for return transport - sends analogical event to TransportService to reserve return transport
5. TransportReservationAccepted received for return transport - return transport was reserved
6. Send NewHotelReservation to reserve hotel rooms - performs reservation of the hotel by sending an event to HotelsService
7. HotelReservationAccepted received - hotel rooms were reserved correctly
8. Send RequestPayment to set up a payment for the order - send event to PaymentsService to inform payment service about the need to pay for the order including its price
9. PaymentAccepted received - after succesful payment is done through the PaymentsService
10. Send ConfirmTransportsReservations - sends confirm event with both transport ids to durably occupy the places in them after the payment
11. Send ConfirmHotelReservation - analogical event to confirm occupation of the hotel rooms
After such actions, the order can be perceived as successfully completed.


## Saga data model
Saga state is fully described using the model with the following properties grouped by the moments when they are filled:

### Initially:
* OrderId - id of the order created automatically
* TransportId - id of the transport to be used to travel at the start of the trip
* ReturnTransportId - id of the return transport
* HotelId - id of the hotel to be used for the trip
* number of people in specific age ranges, which sum is used to get the number of places for transport or hotel
    * NumberOfAdults
    * NumberOfChildrenUpTo18
    * NumberOfChildrenUpTo10
    * NumberOfChildrenUpTo3

### After first transport is reserved
* TransportReservationId - id of the reservation which can be used e.g. to cancel the reservation
* TransportPrice - price of the transport itself

### Analogically after return transport is reserved
* ReturnTransportReservationId
* ReturnTransportPrice
