# Price
Price can be divided into three different parts which are summed:
`PriceOfTransport + PriceOfReturn + PriceOfHotelStay`

## Price of both transports
TODO

## Price of a hotel stay
The price of a hotel stay is the price of one day in the hotel multiplied by the number of days.
The price of one day in the hotel can be divided into 2 subcomponents:
* Price for the rooms
* Price of the meals

### Price of the rooms
The price of the rooms is calculated based on the number and type of rooms.
The price of the given room type is calculated using the formula:
`BaseRoomPrice * PriceModifierOfHotel * PriceModifierOfRoomType` 

### Price of the Meals
The price of the meals is calculated based on chosen meal option and the number and age of people taking part in the stay.

There are 3 meal options available:
* No meals
* Continental Breakfast
* All-inclusive

The price for Continental Breakfast is calculated in the following way:
`BaseBreakfeastPrice * PriceModifierOfHotel`

Similarly price for all-inclusive meal option is calculated:
`BaseAllInclusivePrice * PriceModifierOfHotel`

'No meals' option is free. It means no meal at the hotel for people taking part in the stay.

Adults pay the full price of the meal. For children from 10 to 18 years old, only 75% of the price is charged. For younger children, the price is half of the original.

 




