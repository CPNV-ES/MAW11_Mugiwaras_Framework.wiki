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