## Description

Snippet to display categories, products, filters, bread crumbs, etc. from the MongoDB database of the Shopkeeper4 application.

## Options

* ``action`` - action. Possible values: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. Default: ``products``.
* ``rowTpl`` - the name of the chunk of a single item.
* ``outerTpl`` - the name of the wrapper chunk for the list of items. In this chunk, there is usually a placeholder ``[[+wrapper]]``, which lists the elements.

## Examples of using

