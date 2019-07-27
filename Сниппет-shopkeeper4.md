## Описание

Сниппет для вывода категорий, товаров, фильтров, хлебных крошек и т.д. из базы данных MongoDB приложения Shopkeeper4.

## Параметры

* ``action`` - действие. Возможные значения: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. Можно указать несколько действий через запятую. По умолчанию: ``products``.
* ``rowTpl`` - название чанка одного элемента. 
* ``outerTpl`` - название чанка обертки для списка элементов. В этом чанке обычно находится плейсхолдер ``[[+wrapper]]``, который выводит список элементов.
* ``cacheKey`` - название ключа кэша. Если указано, то вывод сниппета кэшируется для всех страниц, где используется этот ключ. Можно использовать плейсхолдеры для формирования ключа, например, `` &cacheKey=`catalog_filters[[*id]]` ``.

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