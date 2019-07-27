## Description

Snippet to display categories, products, filters, bread crumbs, etc. from the MongoDB database of the Shopkeeper4 application.

## Options

* ``action`` - action. Possible values: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. You can specify multiple actions separated by commas. Default: ``products``.
* ``rowTpl`` - the name of the chunk of a single item.
* ``outerTpl`` - the name of the wrapper chunk for the list of items. In this chunk, there is usually a placeholder ``[[+wrapper]]``, which lists the elements.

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