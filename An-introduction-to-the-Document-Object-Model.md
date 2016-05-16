The Document Object Model (DOM) is a hierarchical data structure for representing and interacting with elements of HTML and XML documents. A good overview of the DOM can be found in the [Mozilla Web APIs documentation][mozilla-dom].

PHP natively bundles [libxml][libxml], a very portable XML parser, upon which this project is built. As standard, libxml fully implements [DOM Level 2 Core][dom-2] which includes base concepts such as Nodes, Elements, Documents and NodeLists, and this project aims to bring [DOM Level 4][dom-4] and beyond to PHP.

## Quick-hit feature list.

1. Using [title][title], [querySelector][querySelector] and [textContent][textContent], change the page title to the contents of the first `H1` on the page.

```php
$document->title = $document->querySelector("h1")->textContent;
```

2. Using [querySelectorAll][querySelectorAll] and [classList][classList], add the 'selected' class to the navigation link that matches the current request URI.

```php
$document->querySelectorAll(
    "body>nav li>a[href='$_SERVER[REQUEST_URI]']"
)->classList->add("selected");
``` 

## Why perform DOM manipulation on the server?

When working on non-trivial web projects, being able to manipulate the page as a tree of elements can speed up the render time and also greatly enhances development efficiency and maintainability of projects. Being able to traverse the page via its element hierarchy means areas of code can manipulate the page in isolation from each other, without having to re-parse and re-render the page for each edit (like many mainstream frameworks do).

[mozilla-dom]: https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model
[libxml]: http://www.xmlsoft.org
[dom-2]: http://www.w3.org/TR/DOM-Level-2-Core
[dom-4]: https://www.w3.org/TR/dom
[title]: https://developer.mozilla.org/en-US/docs/Web/API/Document/title
[querySelector]: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector
[textContent]: https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
[querySelectorAll]: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll
[classList]: https://developer.mozilla.org/en-US/docs/Web/API/Element/classList