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

Example HTML-code of the product form for adding to the cart:
~~~
<div class="shk-item">
    <form id="shk-form" action="[[~6]]" method="post">
        <input type="hidden" name="item_id" value="[[*id]]">
        <!-- Field "category_id" is needed only for Shopkeeper4 -->
        <input type="hidden" name="category_id" value="[[*parent]]">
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

