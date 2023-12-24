# Controller

## What's its purpose

The controller class should be used in all your controllers. It allows you to have a default renderer instance and get the query builder instance in the constructor.

## How to use it

### Basic implementation

You can use `extends` to implement the controller class.

```php
namespace App\Controllers;

use Mugiwaras\Framework\Core\Controller;

class ArticleController extends Controller
{
  ...
}

```

# Renderer

## What's its purpose

The renderer class allows you to render views whilst passing in variables to the view, and also has a section feature to create components.

## How to use it

### Basic implementation

You have to create a new instance of the renderer class and pass in the path to the views' directory. Then, you can call the render method and pass in the name of the view and an array of variables to pass into the view.

```php
use Mugiwaras\Framework\Core\Renderer;

$renderer = new Renderer(dirname(__DIR__) . '/views');

$renderer->render('home', ['name' => 'Mugiwaras']);
```

In the view, you can access the variables passed in the render method.
To access the renderer method, you can use the `$this` variable.

The first line is setting a layout to use with the `layout()` method.
Then a section is created with the `section()` method to pass it to the layout.
The `startSection()` and `endSection()` methods are used to create a component that can be used in the layout.

```php
<?php $this->layout('layout');
$this->section('title', "Mugiwaras"); ?>

<?php $this->startSection("body"); ?>

<div>
    <h2><?= $name ?></h2>
</div>

<?php $this->endSection(); ?>

<?php $this->startSection("hello"); ?>
    <h1>Hello World !</h1>
<?php $this->endSection(); ?>
```

In the layout, you can access the sections with the `renderSection()` method.
It will render the section with the name passed as parameter. The order of the sections is not important.
You just have to know that you can't nest sections. Therefor, you can render a section in an open section.

```php
<html>

<head>
    <title>
        <?= $this->renderSection('title'); ?>
    </title>
</head>

<body>
    <?= $this->renderSection('hello'); ?>
    <?= $this->renderSection('body'); ?>
</body>

</html>
```

The following example is allowed.

```php
<html>

<head>
    <title>
        <?= $this->startSection("header"); ?>
            <?= $this->renderSection('title'); ?>
        <?= $this->endSection(); ?>
    </title>
</head>

<body>
    <?= $this->renderSection('hello'); ?>
    <?= $this->renderSection('body'); ?>
</body>

</html>
```

# Query Builder

## What's its purpose

The `Query Builder` allows you to query your database easily. It comes with a bunch of methods to let you build the query you'll need.

## How to use it

### Basic implementation

As the `Query Builder` is instanced in the Controller constructor as `$qb`, you can simply call its methods using `$this->qd` in your controller. There's only two things that must be respected every time you call methods on the `Query Builder`. You MUST call `table("tableName")` as the first method in the chain. Then, if you use any of the following methods: `save()`, `get()`, `update()`, `delete()`, it MUST be called at the end of your chain.

```php
$this->qb->table("articles")->get();
```

#### save()
The `save()` method accept as a parameter a key named array. It must follow the format ['columnName' => 'value']. It allows you to insert a new entry in the database.

```php
$this->qb->table("articles")->save(["title" => "Mugiwaras", "author" => "Benjamin FONTANA"])
```

#### get()
The `get()` method accept as a parameter an array containing the columns to select. By default, all columns are selected. It allows you to get rows from the database.

```php

```

#### update()
The `update()` method accept as a parameter a key named array. It must follow the format ['columnName' => 'value']. It allows you to update an entry of the database. You must chain a `where()` or `orWhere()` method.

```php

```

#### delete()
The `delete()`method allows you to delete an entry of your database. It must be chained with a `where()` or `orWhere()` method.

```php

```

#### where()
The `where()` method allows you to add a where condition to your query. This method accepts 4 parameters. Firstly, the column on which the research will be done. Then the operator use in the where clause. Then the value to "match". And finally, the type of the where clause which will be "AND" or "OR". If not specified, an "AND" clause will be used. If you wish to use an "OR" clause without having to specify the clause type, you can use the `orWhere()` method which calls `where()` specifying the clause type for you.

```php

```

#### desc()
The `desc()` method allows you to order the query result by "DESC".

```php

```

#### asc()
The `asc()` method allows you to order the query reslut by "ASC".

```php

```

#### limit()
The `limit()` method allows you to limit the number of result you'll get. An offset can be used to skip some entry before limiting the number of entries.

```php

```

#### join()
The `join()` method allows you to join a table to you query.

```php

```