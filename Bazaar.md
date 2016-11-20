# Introduction
Welcome! The *Bazaar* is the main facilitator of goods. Customers don't directly interact with the bazaar from their class definitions. They interact with it from the thread behavior instead. In this text, bazaar and market are interchangeable terms.

## Properties
* **Goods**: The list of products that are available in the market. For more details, see the section on the product struct.

## Functions
* **addProduct**: This adds the product, as long as it's not already in the market. In retrospect, I probably could have used an unordered map / dictionary to facilitate that behavior better...
* **removeProduct**: Pretty straightforward. Note that the price does not play a role in necessitating equality, and it's only the name of the product.
* **getProduct**: Either you can pass in the name of the product to get the full current information of the product, or you can pass in the customer's current purchase order (which is of the data type product) and get the latest information as well.
* **getValue**: A finer thing that grabs only the price. In retrospect, this is a good use of the function, but it's not actually used in calculations because parameters demand a product type instead. Oops.
* **setValue**: Updates the price of the product. Very important to create simulation of market fluctuations.
* **printGoods**: Displays all the products in the list, including their names and prices.

## Product
*product* is a struct that contains the name and price of the item. A unique property of the product is equality -- the product only checks if the names are the same and does not put the price of the products into account. This is because the price is a volatile thing.