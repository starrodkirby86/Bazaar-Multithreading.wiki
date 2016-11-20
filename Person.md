# Introduction
A *Person* is an object that acts as the customer in the market, with behavior for buying and selling their products to try and earn money. While their actions are defined within the class, the thread actually dictates their behavior.

## Properties
* *Name:* This only acts as a unique ID to help differentiate from other Person objects.
* *Balance:* Their budget. Because they only have a limited budget, they cannot infinitely buy quantities of a product, especially if it's expensive.
* *buyThreshold:* Unused. But if it were used, it'd be behavior used where the customer would only buy the product if the price is less than a percentage of their current balance. That way, they won't foolishly buy something that's 90% of their money.
* *sellThreshold:* The percentage ratio necessary between the person's price bought at the time to the current market price. For instance, with a sellThreshold of 0.5, the customer will sell their Zucchini if the market price for Zucchini is 1.5x higher than the price they bought it for.
* *Orders:* Their current running orders, with how much they've purchased of the product. The particular stickler with the product is that it also contains the price they bought it for at the time of the market, which should help with keeping track of the sellThreshold.

## Functions