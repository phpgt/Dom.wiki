## CSS selectors in PHP

The library supports selector-based traversal through:

- [`querySelector()`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/querySelector)
- [`querySelectorAll()`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/querySelectorAll)
- [`closest()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest)
- [`matches()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches)

```php
$card = $document->querySelector(".product-card");
$buttons = $document->querySelectorAll("form[action] button");
$section = $card?->closest("section");
```

Internally, selectors are translated to XPath. In normal use that is an implementation detail, but it matters in one practical way: invalid selectors raise `XPathQueryException`.

## Live versus static collections

This library follows the DOM's distinction between live and static collections.

### `HTMLCollection` is live

Methods and properties such as these return a live `HTMLCollection`:

- [`children`](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/children)
- [`getElementsByTagName()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByTagName)
- [`getElementsByClassName()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByClassName)
- document-wide properties such as `forms`, `images`, `links`, and `scripts`

```php
$forms = $document->forms;
$document->body->appendChild($document->createElement("form"));

echo $forms->length; // now includes the new form
```

### `querySelectorAll()` returns a static `NodeList`

This matches browser behaviour:

```php
$items = $document->querySelectorAll("li");
```

If the document changes afterwards, that particular result set does not update.

### `getElementsByName()` returns a live `NodeList`

This is one of the places where the return type is `NodeList`, but the behaviour is live.

## Collection helpers

The collection objects are intentionally array-like and iterable in PHP:

```php
foreach($document->images as $image) {
	$image->loading = "lazy";
}

$first = $document->links[0] ?? null;
```

Useful MDN references:

- [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)
- [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList)

## Child and parent helpers

The server-side API includes the browser-style convenience methods:

- [`append()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/append)
- [`prepend()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/prepend)
- [`before()`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode/before)
- [`after()`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode/after)
- [`replaceWith()`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode/replaceWith)
- [`remove()`](https://developer.mozilla.org/en-US/docs/Web/API/ChildNode/remove)

```php
$notice = $document->querySelector(".notice");
$notice?->before($document->createElement("hr"));
$notice?->after("Updated just now");
```

These are often more pleasant than the older `insertBefore()`-style calls when we are doing small structural edits.

> [!TIP]
> In WebEngine applications, it is worth checking whether DomTemplate can express the page update before writing repeated manual selectors.

---

With traversal covered, the next page looks at the HTML-specific conveniences and the places where server-side DOM naturally differs from browser DOM: [[Working with HTML-specific helpers]].
