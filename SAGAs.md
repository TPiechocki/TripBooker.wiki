# OrderSaga
It is a saga used to process the trip order. It starts with submitting the reservation, continues with handling it and then closes successfully after positive payment. Data of the saga instances is stored inside MongoDB.

## Saga steps
For the successful flow of the saga, the following steps would be executed:

1. `SubmitOrder` received - saga initiates after the `SubmitOrder` event is received from the client, with all the details about the wanted reservation.
   
2. Send `NewTransportReservation` for first transport - sends an event to `TransportService` to create the reservation for transport. It will happen only if the client wants to reserve the transport, otherwise, we skip to step 4.
   
3. `TransportReservationAccepted` received for first transport - it confirms that there were available places and that they were reserved on the `TransportService` side.

    a) When a reservation is not possible, then `TransportReservationRejected` is received. In such a case, the saga transits to the `Rejected` final state with the proper `FailureMessage` set. No compensation has to be performed in this case.
    b) Having a transport reservation accepted, introduces the compensation step, which consists of sending the `CancelTransportReservation` event with the reservation id received within the `TransportReservationAccepted` event.

4. Send `NewTransportReservation` for return transport - sends an analogical event to `TransportService` to reserve return transport
   
5. `TransportReservationAccepted` received for return transport - return transport was reserved successfully

    a) Analogically, when a reservation is not possible, then `TransportReservationRejected` is received. The saga then transits to the `Rejected` final state with the proper `FailureMessage` set. We compensate the saga with steps, described in 3b.
    b) New compensation step: send `CancelTransportReservation` event with return reservation id received within `TransportReservationAccepted` event.

6. Send `NewHotelReservation` to reserve hotel rooms - performs reservation of the hotel by sending an event to `HotelsService`
   
7. `HotelReservationAccepted` received - hotel rooms were reserved correctly

    a) Alternatively, `HotelReservationRejected` is received, when the reservation was not possible. The saga then transits to the `Rejected` final state with the proper `FailureMessage` set. We compensate the saga with steps described in 3b and 5b.
    b) New compensation step: send `CancelHotelReservation` event with hotel reservation id received within `HotelReservationAccepted` event.

8. Send `RequestPayment` to set up a payment for the order - send an event to `PaymentsService` to inform the payment service about the need to pay for the order, including its full price.
   
9.  `PaymentAccepted` received - after successful payment is done through the `PaymentsService`

    a) Alternatively, `PaymentTimeout` is received from `PaymentsService`, when the user does not pay for the order within one minute. The saga then transits to the `Rejected` final state with the proper `FailureMessage` set. We compensate the saga with steps described in: 3b, 5b and 7b.

10. Send `ConfirmTransportReservation` - sends confirm the event with the transport reservation id to change the status of the reservation into a confirmed state inside `TransportService`.
    
11. Send `ConfirmTransportReservation` for return transport - analogical confirm the event with return transport reservation id.
    
12. Send `ConfirmHotelReservation` - analogical event to confirm occupation of the hotel rooms, but it is naturally sent to `HotelsService` with hotel reservation id.
    
13. Send `TourOperatorReport` - event with full data about the confirmed order to be received by TourOperator.

After such actions, the order can be perceived as successfully completed and is in `Confirmed` state.


## Saga data model
Saga state is fully described using the model with the following properties grouped by the moments when they are filled:

### Initially:
* OrderId - id of the order created automatically when the new order arrives
* TransportId - id of the transport to be used to travel at the start of the trip, it is optional as the client can travel to the hotel on his own
* ReturnTransportId - id of the return transport, it is optional as the client can return from the hotel on his own
* HotelCode - unique code of the hotel to be used for the trip
* HotelDays - list of ids of hotel days to reserve
* Number of people in specific age ranges, which sum is used to get the number of places for transport or hotel
    * NumberOfAdults
    * NumberOfChildrenUpTo18
    * NumberOfChildrenUpTo10
    * NumberOfChildrenUpTo3
* Number of rooms to reserve
    * RoomsStudio
    * RoomsSmall
    * RoomsMedium
    * RoomsLarge
    * RoomsApartment
* MealOption - a type of board during the hotel stay - it can be 'no meals', or only breakfast or all-inclusive
* DiscountCode - if correct, then the price will be reduced (e.g. `RSSW` code gives a 10% discount)

### After first transport is reserved
* TransportReservationId - id of the reservation which can be used e.g. to cancel the reservation as a compensation
* TransportPrice - the price of the transport itself

### Analogically after return transport is reserved
* ReturnTransportReservationId
* ReturnTransportPrice

### Analogically after successful hotel reservation
* HotelReservationId
* HotelPrice

### Other
* FailureMessage - indicates the reason for rejected order, e.g. rejected transport reservation when there were not enough places
