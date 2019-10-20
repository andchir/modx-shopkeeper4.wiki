## Description

A universal snippet for creating a shopping cart in an online store. Also, a snippet can be used to temporarily store any data, for example, favorites functionality, etc. Data is saved to the database, you can configure the storage time. You can control the addition of goods to the cart and edit the contents using JavaScript functions (without dependencies).

Extra in MODX repository:  
https://modx.com/extras/package/shoppingcart

## Snippet options shoppingCart

* **rowTpl** - The name of the chunk of the cart contents row.
* **outerTpl** - The name of the cart wrapper chunk.
* **emptyTpl** - Chunk name of an empty cart.
* **action** - Action. Possible values: print - display the contents of the basket. If not specified, performs the actions passed in the request.
* **currency** - Currency of goods.
* **lifeTime** - The lifetime of the cart data in the database in seconds. Default: 172800 (48 hours).
* **contentType** - The name of the content type.

Example HTML-code of the product form for adding to the cart:
~~~
<div class="shk-item">
    <form id="shk-form" action="[[~6]]" method="post">
        <input type="hidden" name="item_id" value="[[*id]]">
        <!-- Field "category_id" is needed only for Shopkeeper4 -->
        <input type="hidden" name="category_id" value="[[*parent]]">
        <input type="hidden" name="type" value="shop">
        <div>
            <div class="my-3">
                [[*description]]
            </div>
            <div class="my-3">
                Price:
                <span class="big shk-price">[[*price:numFormat]]</span>
                <span class="shk-currency">[[+shk4.currency]]</span>
            </div>
            <div class="my-3">
                <input type="number" class="form-control d-inline-block text-center mr-2" value="1" min="1" step="1" name="count" style="width: 100px;">
                <button type="submit" class="btn btn-primary" name="submit_button">
                    Add tot cart
                </button>
            </div>
        </div>
    </form>
</div>
~~~

If there is a field in the form ``<input type="hidden" name="type" value="shop">``, then the value of the parameter "contentType" is taken from this field.

Snippet call example:
~~~
[[!shoppingCart?
&action=`print`
&contentType=`shop`
&rowTpl=`shoppingCart_rowTpl`
&outerTpl=`shoppingCart_outerTpl`
&emptyTpl=`shoppingCart_emptyTpl`
]]
~~~
Calling a snippet with a property set (recommended):
~~~
[[!shoppingCart@shoppingCartFull]]
~~~

### Placeholders in chunk "outerTpl"

* ``[[+wrapper]]`` - HTML code with a list of products (chunk "rowTpl").
* ``[[+priceTotal]]`` - The total price of the items in the cart.
* ``[[+countTotal]]`` - The total number of items in the cart.
* ``[[+countTotalUnique]]`` - The total number of unique items in the cart.
* ``[[+currency]]`` - currency.

### Placeholders in chunk "rowTpl"

* ``[[+item_id]]`` - Product identifier.
* ``[[+title]]`` - Product name.
* ``[[+name]]`` - The alias of the product.
* ``[[+uri]]`` - URI address of the product.
* ``[[+count]]`` - The number of units of one product.
* ``[[+price]]`` - Price.
* ``[[+priceTotal]]`` - The total price, including the price of product parameters.
* ``[[+options.x]]`` - Any parameter from the array "options". Example for ``$options['color']``: ``[[+options.color]]``.
* ``[[+index]]`` - Row index (от 0).
* ``[[+num]]`` - Row number (от 1).

### Placeholders available in the template in which the "shoppingCart" snippet is called

* ``[[+shopping_cart.price_total]]`` 
* ``[[+shopping_cart.items_total]]`` 
* ``[[+shopping_cart.items_unique_total]]`` 
* ``[[+shopping_cart.delivery_price]]`` 
* ``[[+shopping_cart.delivery_name]]`` 
* ``[[+shopping_cart.ids]]`` 

## shoppingCart plugin

The plugin removes obsolete shopping carts from the database when the MODX cache is cleared, and also saves the user ID in the cart data during authorization.

Events: **OnCacheUpdate**, **OnWebLogin**.

## shoppingCartShopkeeper4 plugin

Plugin that generates product data from MongoDB database [Shopkeeper4 application](https://github.com/andchir/shopkeeper4). The plugin is also used to save order data to the MongoDB database. To display a list of products on the catalog page, you can use [Shopkeeper4 snippet](https://modx.com/extras/package/shopkeeper4integration).

Events: **OnShoppingCartAddProduct**, **OnShoppingCartCheckoutSave**.

## shoppingCartModResource plugin
A plugin that generates product data from the MODX resource. For the price, you can use an additional field (TV). If you use MODX resources (documents) as products, make sure that this plugin is activated.

Events: **OnShoppingCartAddProduct**, **OnShoppingCartCheckoutSave**.

Properties:
* **tvNamePrice** - The name of the additional field (TV) for the price of the product. Default: "price".



