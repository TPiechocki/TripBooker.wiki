# HotelService

## Commands (through a broker)
* NewHotelReservation- command received, which allows creating a new reservation. The service validates the hotel availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelHotelReservation - command received, which cancels the reservation if it was already in the 'Accepted' or 'Confirmed' state. The rooms reserved for a given period are restored to the pool of free rooms in that period.
* ConfirmHotelReservation - command received, which confirms the reservation if it is in the 'Accepted' state and transits it to 'Confirmed' state

## Publishing events (through a broker)
* HotelOccupationViewContract - contains information about the current state of the concrete day in the hotel for the views which allow querying such data. It includes information like hotel and its basic metadata, date, number of free rooms of different types, prices for rooms and other options.
* HotelReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the required rooms in the specified hotel were reserved for a given period of time.
* HotelReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free rooms in the requested period of time.


# TransportService

## Commands (through a broker)
* NewTransportReservation - command, which allows creating a new reservation. The service validates the transport availability and responds asynchronously with the 'accepted' or 'rejected' event.
* CancelTransportReservation - command, which cancels the reservation if it was already in the 'Accepted' or 'Confirmed' state. The places for such transport are restored to the pool of free places for transport.
* ConfirmTransportReservation - command, which confirms the reservation if it is in the 'Accepted' state and moves reservation to 'Confirmed' state. 

## Publishing events (through a broker)
* TransportViewContract - contains information about the current state of the concrete transport for the views which allow querying such data. It includes information like date, number of free seats, price, destination and departure location.
* TransportReservationAccepted - asynchronous response for new reservation which informs that reservation was accepted, and the places in transport were reserved for it.
* TransportReservationRejected - asynchronous response for new reservation which informs that reservation could not be accepted because e.g. there were not enough free places in the requested transport.


# TravelAgency

## Queries (through a broker) for API (more detailed description for WebApi)
* DestinationsQuery - provides the list of all destinations for the trips.
* TripsQuery - returns the list of all available hotels, filtered among others by the destination and dates.
* TipOptionsQuery - provides the available hotel rooms and transports for the selected hotel and dates.
* TripQuery - checks availability and gives price if available for the selected hotel, transport options, number of people etc.
* OrderStatusQuery - returns status of the order saga.

## Commands (through a broker)
* SubmitOrder - command forwarded from API which initiates the Order saga. Further details about the saga can be found on the wiki page about Sagas.

## Consumers
* TransportsViewContractConsumer - an event created by TransportService with an update containing information about available places for specific transports. This information is used to maintain the view database for getting information about transports' availability and pricing.
* HotelOccupationViewContractConsumer - an event created by HotelsService with an update containing information about available rooms for specific hotel days. This information is used to maintain the view database for getting information about hotels' availability and pricing.


# WebAPI

## Queries (through REST API)
* Destinations - provides the list of all destinations for the trips. The action is performed by TravelAgencyService.
* Trips - provides the list of all available hotels for the selected destination, start date, number of days, number of people and place of departure. Result list contains hotels and minimal prices for selected options. The action is performed by TravelAgencyService.
* Trip/Options - provides available trip options for selected hotel, start date and number of days. It provides hotel metadata including the availability of hotel rooms for the selected dates, available transport in both ways and prices for all options. The action is performed by TravelAgencyService.
* Trip - it provides the information about the availability of all selected option for the trip. It takes the number of people, selected rooms, type of meals, selected transports and discount code and returns whether such offer is available. If it is, then the price of the offer is presented. Otherwise, it has an error message containing information about the validation error is presented. The action is performed by TravelAgencyService.
* Order - it takes order id and return the full status of the order and its payment. The action provides combined information from TravelAgencyService and PaymentsService.

## Command (through REST API)
* Order/Submit - initializes the order process of the selected offer. Data such number of people, selected rooms, dates and selected tranposrt are needed for this action. This initiates the order saga in the TravelAgencyService.
* Order/Pay - pay for the order by id which was submitted earlier. Action is performed by PaymentsService and can be done only, if the Order is waiting for the payment after successful reservation. 


# PaymentService

## Command (through broker)
* NewPayment - receive information about the needed payment for order. The service persists such information in the database and waits for the user to do an actual payment.
* PaymentCommand - received when user tries to pay for the order. As a result, payment may be accepted and rejected and its status is updated. Command returns empty response after the payment status is changed to "InProgress".

## Query (through broker)
* PaymentStatusQuery - is used by API to get the data about the payment. It includes status of the payment and the full price of the order.

# TourOperator

## Consumers
* TourOperatorReportConsumer - consumes TourOperatorReport events created at the end of OrderSaga and logs them.