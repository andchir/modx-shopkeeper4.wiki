## Description

Snippet to display categories, products, filters, bread crumbs, etc. from the MongoDB database. For this snippet to work, Shopkeeper 4 (https://github.com/andchir/shopkeeper4) must be installed on your or remote server. For the shopping cart you need to use the snippet [Shopping Cart](https://github.com/andchir/modx-shopping-cart) (now in development).

## Options

* ``action`` - action. Possible values: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. You can specify multiple actions separated by commas. Default: ``products``.
* ``rowTpl`` - the name of the chunk of a single item.
* ``outerTpl`` - the name of the wrapper chunk for the list of items. In this chunk, there is usually a placeholder ``[[+wrapper]]``, which lists the elements.
* ``cacheKey`` - cache key name. If specified, the snippet output is cached for all pages where this key is used. You can use other placeholders to create a key, for example, `` &cacheKey=`catalog_filters[[*id]]` ``.
* ``toPlaceholder`` - placeholder name for output.
* ``debug`` - debug mode.
* ``tpl`` - the name of the chunk that contains the templates for the list item and the wrapper. Actions - breadcrumbs, render_placeholder_array. See sample template below.

## Actions

* **categories** - output catalog categories.
* **products** - output catalog items.
* **filters** - output filters.
* **pagination** - page navigation.
* **breadcrumbs** - bread crumbs.
* **render_placeholder_array** - list output from array which is in ``$modx->placeholders``.

### Parameters for the action "products"
* ``parent`` - ID of the category from which you want to display products. The default is the current category.
* ``totalPlaceholder`` - placeholder name to display the total number of items found. Default: ``products_total``.
* ``limit`` - maximum number of items. The default is the first number of the system setting ``shopkeeper4.catalog_page_size``.
* ``orderBy`` - products sorting options. The default value is taken from the system setting ``shopkeeper4.catalog_default_order_by``. Example value: ``title_asc``.
* ``queryPrefix`` - prefix for parameters from the browser's query string. The default is an empty string.
* ``skip`` - the number of skipping products (optional).

### Parameters for the action "categories"
* ``activeClassName`` - CSS clas name of the current page. Default: ``active``.

### Parameters for the action "pagination"
* ``pageNavOuterTpl`` - template code for the wrapper page list.
* ``pagePrevTpl`` - template link to the previous page.
* ``pageNextTpl`` - template link to the next page.
* ``pageNavTpl`` - page link template.
* ``pageActiveTpl`` - current page template.
* ``pageSkippedTpl`` - page skip template (if there are many pages, some of them are skipped).  

See pager navigation example below.

## Placeholders in the template of the page where the snippet **shopkeeper4** is called

* ``[[!+products_total]]`` - The total number of products when using the "products" action.
* ``[[!+shk4.queryCount]]`` - The number of requests to the MongoDB database.

## Templates with iteration of an array of elements

For some actions, a template can be used that contains tags for iterating the array elements.
Example (bread crumb output):
~~~
<div class="btn-group btn-breadcrumb mb-3">
    <a href="/" class="btn btn-secondary">
        <i class="icon-home"></i>
    </a>
    <!-- for -->
    <a href="[[+uri]]" class="btn btn-secondary">[[+title]]</a>
    <!-- endfor -->
</div>
~~~
This example uses the ``Shopkeeper4 :: renderTemplate ()`` method, which separates the block inside the ``<!-- for -->`` and ``<!-- endfor -->`` tags for use as a template single array element.

## Examples of using

Displays catalog categories with saving the value in the ``topmenu`` placeholder. The output is cached for all pages once (``cacheKey`` option).
~~~
[[!shopkeeper4?
&action=`categories`
&outerTpl=`0`
&cacheKey=`cache_topmenu`
&toPlaceholder=`topmenu`
&rowTpl=`shk4_menuRowTpl`
]]

<ul class="top-menu">
    [[+topmenu]]
    <li class="nav-item [[*id:eq=`4`:then=`active`:else=``]]">
        <a class="nav-link" href="[[~4]]">Contacts</a>
    </li>
</ul>
~~~

***

Multiple actions in one snippet call
~~~
[[!shopkeeper4?
&action=`categories,breadcrumbs,products,filters,pagination`

&categories_outerTpl=`0`
&categories_toPlaceholder=`topmenu`
&categories_cacheKey=`cache_topmenu`
&categories_rowTpl=`shk4_menuRowTpl`

&breadcrumbs_tpl=`shk4_breadcrumbs`
&breadcrumbs_toPlaceholder=`breadcrumbs`

&products_toPlaceholder=`products`
&products_rowTpl=`shk4_productsRowTpl`

&filters_rowTpl=`shk4_filterBlockTpl`
&filters_outerTpl=`shk4_filterOuterTpl`
&filters_toPlaceholder=`filters`
&filters_cacheKey=`catalog_filters[[*id]]`

&pagination_pageNavOuterTpl=`<div><ul class="pagination pagination-rounded">[[+wrapper]]</ul></div>`
&pagination_pagePrevTpl=`<li class="page-item"><a class="page-link" href="[[+href]]"><span aria-hidden="true">&laquo;</span></a></li>`
&pagination_pageNextTpl=`<li class="page-item"><a class="page-link" href="[[+href]]"><span aria-hidden="true">&raquo;</span></a></li>`
&pagination_pageNavTpl=`<li class="page-item"><a class="page-link" href="[[+href]]">[[+pageNo]]</a></li>`
&pagination_pageActiveTpl=`<li class="page-item active"><a class="page-link" href="[[+href]]">[[+pageNo]]</a></li>`
&pagination_pageSkippedTpl=`<li class="page-item disabled"><a class="page-link" href="#" tabindex="-1">...</a></li>`
&pagination_toPlaceholder=`pagination`
]]

[[+breadcrumbs]]

...
[[+filters]]

...
[[+products]]

...
[[+pagination]]
~~~
