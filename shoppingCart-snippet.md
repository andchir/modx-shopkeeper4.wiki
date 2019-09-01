## Description

A universal snippet for creating a shopping cart in an online store. Also, a snippet can be used to temporarily store any data, for example, favorites functionality, etc. Data is saved to the database, you can configure the storage time. You can control the addition of goods to the cart and edit the contents using JavaScript functions (without dependencies).

## Snippet options shoppingCart

* **rowTpl** - The name of the chunk of the cart contents row.
* **outerTpl** - The name of the cart wrapper chunk.
* **emptyTpl** - Chunk name of an empty cart.
* **action** - Action. Possible values: print - display the contents of the basket. If not specified, performs the actions passed in the request.
* **currency** - Currency of goods.
* **lifeTime** - The lifetime of the cart data in the database in seconds. Default: 172800 (48 hours).
* **contentType** - The name of the content type.
