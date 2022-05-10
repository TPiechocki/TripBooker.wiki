# Price
Price can be divided into three different parts which are summed:
`PriceOfTransport + PriceOfReturnTransport + PriceOfHotelStay`

## Price of both transports
`PriceOFTransport` and `PriceOfReturnTransport` is based on data retrieved using Scrapper. All transports available through page used for scrapping the data were flights, and we differentiate their prices using their flights durations, which we got using Scrapper. The final formula for the price of a single flight is equal to:

`50 + durationInMinutes/2`

It is also worth to mention that children up to 3 years old age have free flights as we assume that they would sit on parent's knees. Clients can also set no transport to travel on their own, then no price is calculated for transport.

## Price of a hotel stay
The price of a hotel stay is the price of one day in the hotel multiplied by the number of days.
The price of one day in the hotel can be divided into 2 subcomponents:

* Price for the rooms
* Price of the meals

### Price of the rooms
The price of the rooms is calculated during the data generation based on the number and type of rooms.
The price of the given room type is calculated using the formula:

`BaseRoomPrice * PriceModifierOfHotel * PriceModifierOfRoomType` 

`BaseRoomPrice` is constant and equal to 50. `PriceModifierOfHotel` factor is partially random and also takes hotel rating (1-5) into account. Its formula is equal to:

`1.2 - random() + hotelRating/10`

Finally, `PriceModifierOfRoomType` is constant and different for different kind of rooms.

### Price of the Meals
The price of the meals is calculated based on chosen meal option and the number and age of people taking part in the stay.

There are 3 meal options available:

* No meals
* Continental Breakfast
* All-inclusive

The price for Continental Breakfast is calculated in the following way:

`BaseBreakfeastPrice * PriceModifierOfHotel`, where base price is equal to 20 and modifier is the same as for the rooms.

Similarly, price for all-inclusive meal option is calculated:

`BaseAllInclusivePrice * PriceModifierOfHotel`, and this time base price equals 100.

'No meals' option is free. It means no meal at the hotel for people taking part in the stay.

Adults pay the full price of the meal. For children from 10 to 18 years old, only 75% of the price is charged. For younger children, the price is half of the original.

 




