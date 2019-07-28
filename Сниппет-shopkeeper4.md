## Описание

Сниппет для вывода категорий, товаров, фильтров, хлебных крошек и т.д. из базы данных MongoDB. Для работы данного сниппета на вашем или удаленном сервере должно быть установлено приложение Shopkeeper 4 (https://github.com/andchir/shopkeeper4). Для корзины покупок нужно использовать сниппет [Shopping Cart](https://github.com/andchir/modx-shopping-cart) (сейчас в разработке).

## Параметры

* ``action`` - действие. Возможные значения: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. Можно указать несколько действий через запятую. По умолчанию: ``products``.
* ``rowTpl`` - название чанка одного элемента. 
* ``outerTpl`` - название чанка обертки для списка элементов. В этом чанке обычно находится плейсхолдер ``[[+wrapper]]``, который выводит список элементов.
* ``cacheKey`` - название ключа кэша. Если указано, то вывод сниппета кэшируется для всех страниц, где используется этот ключ. Можно использовать плейсхолдеры для формирования ключа, например, `` &cacheKey=`catalog_filters[[*id]]` ``.
* ``toPlaceholder`` - название плейсхолдера для вывода контента текущего действия.
* ``debug`` - режим отладки.
* ``tpl`` - название чанка, который содержит шаблоны для элемента списка и обертки. Действия - breadcrumbs, render_placeholder_array. Смотрите пример шаблона ниже.

## Действия

* **categories** - вывод категорий каталога.
* **products** - вывод товаров каталога.
* **filters** - вывод фильтров.
* **pagination** - постраничная навигация.
* **breadcrumbs** - хлебные крошки.
* **render_placeholder_array** - вывод списка из массива, который находится в ``$modx->placeholders``.

### Параметры для действия "products"
* ``parent`` - ID категории, из которой нужно вывести товары. По умолчанию - текущая категория.
* ``totalPlaceholder`` - имя плейсхолдера для вывода общего числа найденных товаров. По умолчанию: ``products_total``.
* ``limit`` - максимальное число товаров. По умолчанию берется первое число из системной настройки ``shopkeeper4.catalog_page_size``.
* ``orderBy`` - параметры сортировки товаров. По умолчанию берется значение из системной настройки ``shopkeeper4.catalog_default_order_by``. Пример значения: ``title_asc``.
* ``queryPrefix`` - префикс для параметров из строки запроса браузера. По умолчанию - пустая строка.
* ``skip`` - число пропуска товаров (не обязательный).

### Параметры для действия "categories"
* ``activeClassName`` - имя CSS класса текущей страницы. По умолчанию: ``active``.

### Параметры для действия "pagination"
* ``pageNavOuterTpl`` - код шаблона для обертки списка страниц.
* ``pagePrevTpl`` - шаблон ссылки на предыдущую страницу.
* ``pageNextTpl`` - шаблон ссылки на следующую страницу.
* ``pageNavTpl`` - шаблон ссылки на страницу.
* ``pageActiveTpl`` - шаблон текущей страницы.
* ``pageSkippedTpl`` - шаблон пропуска страниц (если страницы много, некоторые из них пропускаются).  

Смотрите пример вывода постраничной навигации ниже.

## Плейсхолдеры в шаблоне страницы, где вызывается сниппет **shopkeeper4**

* ``[[!+products_total]]`` - общее число товаров при использовании действия "products".
* ``[[!+shk4.queryCount]]`` - число запросов к базе данных MongoDB.

## Шаблоны с итерацией массива элементов

Для некоторых действий может применяться шаблон, который содержит в себе метки для итерации элементов массива.
Пример (вывод хлебных крошек):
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
В данном примере используется метод ``Shopkeeper4::renderTemplate()``, который отделяет блок внутри меток ``<!-- for -->`` и ``<!-- endfor -->`` для использования как шаблон одного элемента массива.

## Примеры использования

Вывод категорий каталога с сохранением значения в плейсхолдере ``topmenu``. Вывод кэшируется для всех страниц один раз (параметр ``cacheKey``).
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
        <a class="nav-link" href="[[~4]]">Контакты</a>
    </li>
</ul>
~~~

***

Несколько действий в одном вызове сниппета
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
