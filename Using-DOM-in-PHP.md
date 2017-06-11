The easiest way to use DOM in your PHP application is to install it as a dependency via [Composer][composer].

From your project's root directory, assuming you have Composer installed:

```
composer require phpgt/dom
```

Composer will download and install DOM and its dependencies into your project within the `vendor/` directory. Inside that directory is the Composer autoloader script, which can be used to magically load any class you have installed.

Once DOM is installed using Composer:

```php
<?php
require "vendor/autoloader.php";
$document = new Gt\Dom\HTMLDocument("<!doctype html><h1>Hello, World!</h1>");
$h2 = $document->createElement("h2");
$h2->textContent = "Goodbye, World!";
$document->body->appendChild($h2);

echo $document->saveHTML();
```

# Without Composer

All releases are available in [zip and tar format for downloading][releases]. Of course you can clone the git repository too. Once you have this library's PHP scripts in your project you can use a simple autoloader function to load the classes as they are referenced in your code. This library follows the [PSR-4 standard for autoloading][psr4], so a simple function can be used as follows:

```php
// TODO: Document simple PSR-4 autoloader.
```

# Loading and rendering a page

A webpage's lifespan begins with an HTTP request from a browser and ends with a corresponding HTTP response back to the browser. For example, a request might be to get `/quote-of-the-day` and a corresponding response might be `<!doctype html><h1>Quote of the day</h1><p id="output">Don't waste your time, or time will waste you.</p>`. What occurs between the request and response can be as simple as transferring a static file directly to the browser, or any number of complex operations in producing dynamic content on-the-fly.

The DOM is an indispensable tool when working with webpages, but requires hooking up to the request-reponse lifecycle with some code in order to make it useful.

## Loading HTML into a new DOM

// TODO: file_get_contents

## Rendering DOM contents to the browser

// TODO: echo (string)$document;

## Routing requests

// TODO: file_get_contents("page/$uri");

## Separating logic

// TODO: executing page logic PHP in context of page view. Note WebEngine here.

[composer]: https://getcomposer.org/
[releases]: https://github.com/PhpGt/Dom/releases
[psr4]: http://www.php-fig.org/psr/psr-4/