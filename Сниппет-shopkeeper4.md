## Описание

Сниппет для вывода категорий, товаров, фильтров, хлебных крошек и т.д. из базы данных MongoDB приложения Shopkeeper4.

## Параметры

* ``action`` - действие. Возможные значения: ``categories, products, filters, pagination, breadcrumbs, render_placeholder_array``. По умолчанию: ``products``.
* ``rowTpl`` - название чанка одного элемента. 
* ``outerTpl`` - название чанка обертки для списка элементов. В этом чанке обычно находится плейсхолдер ``[[+wrapper]]``, который выводит список элементов.

## Примеры использования

Вывод категорий каталога и перенаправлением значения в плейсхолдер "topmenu". Вывод кэшируется для всех страниц один раз (параметр ``cacheKey``).
~~~
[[!shopkeeper4?
&action=`categories`
&outerTpl=`0`
&cacheKey=`cache_topmenu`
&toPlaceholder=`topmenu`
&rowTpl=`shk4_menuRowTpl`
]]

<ul class="dots-menu">
    [[+topmenu]]
    <li class="nav-item [[*id:eq=`4`:then=`active`:else=``]]">
        <a class="nav-link" href="[[~4]]">Контакты</a>
    </li>
</ul>
~~~