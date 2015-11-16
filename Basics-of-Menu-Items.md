Adding Items to Menus
=====================
Add menu items through the `add()` method:

```php
Menu::make('example', function($menu) {
    $menu->add('Home', '/');
    $menu->add('About', '/about');
    $menu->add('Blog', '/blog');
    $menu->add('Contact Me', '/contact-me');
});
```

When a menu item is added, it'll automatically be assigned both a `slug` and `ID` that it can be referenced by in the future if the need arises. The `slug` is determined by the title that you assign an item, in camel case form. So the above menu items would have the following slugs:

| Item Title | Item Slug  |
|------------|------------|
| Home       | `home`     |
| About      | `about`    |
| Blog       | `blog`     |
| Contact Me | `contactMe`|

> **Note:** If you have a menu item where the title consists of all capital letters, the item slug will consist of the first letter being lower-case. This is due to the slug being auto-generated through a camel case helper method.
>
> | Item Title | Item Slug |
> |------------|-----------|
> | SEO        | `sEO`     |
> | FBI        | `fBI`     |
> | MOBA       | `mOBA`    |

Referencing Menu Items
======================
Let's look at how we can reference our menu items below! These methods can be used both within the context of `Menu::make()` as well as outside via `Menu::get()`.

Get All Items
-------------

```php
Menu::get('example')->all();

// or

$menu->all();
```

Get By Slug
-----------
The `get()` method has a facade of `item()` as well, to make it more readable if referencing it directly from `Menu::get()`. They both achieve the same thing.

```php
Menu::get('example')->item('contactMe');

// or

$menu->item('contactMe');

// or

$menu->get('contactMe');
```

Get By ID
---------

```php
Menu::get('example')->find(1);

// or

$menu->find(1);
```

Get the First Item
------------------

```php
Menu::get('example')->first();

// or

$menu->first();
```

Get the Last Item
-----------------

```php
Menu::get('example')->last();

// or

$menu->last();
```

Get All Active Items
--------------------

```php
Menu::get('example')->active();

// or

$menu->active();
```

Routing
=======
Caffeinated Menus gives you various ways to link to your resources from your menus. Let's go over each method below.

---

URLs
----
This is as easy and basic as it goes. You may simply assign a URL to your menu item by passing the URI as the second parameter when `add`ing your menu item:

```php
...

$menu->add('Blog', 'blog');

...
```

Named Routes
------------
If you make use of the named routes functionality of Laravel, why not do the same for your menu items as well? Simply pass an array referencing the route in the second parameter, like so:

```php
...

$menu->add('Blog', array('route' => 'blog.page'));

...
```

If your need to pass parameters to the route
Simply pass an array to the route parameter, like so:

```php
...

$menu->add('Blog', array('route' => array('blog.page', 'id' => 56)));

...
```

Controller Actions
------------------
You may also link directly to controller actions in a similar manner as named routes:

```php
...

$menu->add('Blog', array('action' => 'BlogController@index'));

...
```

### Named Route and Controller Action Parameters
If you need to pass along additional parameters to either the named routes or controller actions methods, simply utilize an array in place of a string like so:

```php
...

// Named Route
$menu->add('Blog', array('route' => array('blog.page', 'slug' => 'lorem-ipsum-dolor')));

// Controller Action
$menu->add('Blog', array('action' => array('BlogController@index', 'slug' => 'lorem-ipsum-dolor')));

...
```

Sub-Items
=========
Menu items can have as many child items as you need, and it's super simple to do.

```php
Menu::make('example', function($menu) {
    $menu->add('Espresso', '/espresso');
        $menu->espresso->add('Americano', '/espresso/americano');
        $menu->espresso->add('Breve', '/espresso/breve');
        $menu->espresso->add('Cappuccino', '/espresso/cappuccino');
        $menu->espresso->add('Latte', '/espresso/latte');
});
```

You may also assign menu items to a variable when adding them, and reference them that way. This makes it possible to add sub-items to items in other languages.

```php
Menu::make('example', function($menu) {
    $profile = $menu->add('プロフィール', '#');
        $profile->add('プロファイル編集', 'profile/edit');
});
```