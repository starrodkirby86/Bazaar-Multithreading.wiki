# Introduction
A *Person* is an object that acts as the customer in the market, with behavior for buying and selling their products to try and earn money. While their actions are defined within the class, the thread actually dictates their behavior.

## Properties
* **Name:** This only acts as a unique ID to help differentiate from other Person objects.
* **Balance:** Their budget. Because they only have a limited budget, they cannot infinitely buy quantities of a product, especially if it's expensive.
* **buyThreshold:** Unused. But if it were used, it'd be behavior used where the customer would only buy the product if the price is less than a percentage of their current balance. That way, they won't foolishly buy something that's 90% of their money.
* **sellThreshold:** The percentage ratio necessary between the person's price bought at the time to the current market price. For instance, with a sellThreshold of 0.5, the customer will sell their Zucchini if the market price for Zucchini is 1.5x higher than the price they bought it for.
* **Orders:** Their current running orders, with how much they've purchased of the product. The particular stickler with the product is that it also contains the price they bought it for at the time of the market, which should help with keeping track of the sellThreshold.

## Functions
* **calculateSellThreshold**: Mutliplies (1+sellThreshold) of the Person object with the price of the product p that the Person bought at the time. This returns -1 if they did not purchase the item (i.e. it's not in their orders).
* **buyOrder:** Given the product p and a quantity of how much to purchase, the customer will check to see if they can afford the product, then if they can, will add the product to their orders along with the quantity, and their balance will be deducted accordingly. The function returns true if the customer successfully purchases the product, and it returns false if the customer either fails to afford it or if the product doesn't exist.
* **sellOrder:** The customer will sell the product given its current market price. A customer sells all of their quantity. This also removes the product from their orders.
* **canAfford:** Checks if balance is >= to the product's price multiplied by the quantity to purchase.
* **willSell:** Checks if the calculated sell threshold for the product is <= current price of the product in the market. If it is, the customer is willing to sell the product for a profit.