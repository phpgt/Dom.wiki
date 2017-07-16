Here is a list of all classes that make up DOM in alphabetical order with some basic usage examples:

+ [`Attr`](#attr) Represents an attribute on an Element object.
+ [`CharacterData`](#characterdata) Represents a Node object that contains characters.
+ [`ChildNode`](#childnode) (Trait) Contains methods that are particular to Node objects that can have a parent.
+ [`Comment`](#comment) Represents textual notations within markup.
+ [`Document`](#document) Represents any web page loaded in the browser and serves as an entry point into the web page's content.
+ [`DocumentFragment`](#documentfragment) Represents a minimal document object that has no parent.
+ [`DocumentType`](#documenttype) Represents a Node containing a doctype.
+ [`Element`](#element) The most general base class from which all objects in a Document inherit.
+ [`HTMLCollection`](#htmlcollection) Represents a Node list that can only contain Element nodes.
+ [`HTMLDocument`](#htmldocument) Provides access to special properties and methods not present by default on a regular (XML) document.
+ [`LiveProperty`](#liveproperty) (Trait) Internal trait used to allow getting and setting of properties representing live data structures.
+ [`Node`](#node) A Node is an interface from which a number of DOM types inherit.
+ [`NodeList`](#nodelist) Collections of Nodes referenced as properties or returned from methods of other Nodes.
+ [`NonDocumentTypeChildNode`](#nondocumenttypechildnode) (Trait) Contains methods that are particular to Node objects that can have a parent but not suitable for DocumentType.
+ [`ParentNode`](#parentnode) (Trait) Contains methods that are particular to Node objects that can have children.
+ [`Text`](#text) Represents the textual content of Element or Attr.
+ [`TokenList`](#tokenlist) Represents a set of space-separated tokens.
+ [`XMLDocument`](#xmldocument) Provides access to special properties and methods not present by default on a regular document.

# Attr

[Jump to the Attr source code](https://github.com/PhpGt/Dom/blob/master/src/Attr.php)

[Read Attr specification](https://dom.spec.whatwg.org/#interface-attr)

This type represents a DOM element's attribute as an object. In most DOM methods, you will probably directly get or set an element's attribute as a string (e.g., [`Element.getAttribute()`](#Element.getAttribute).

## Properties

+ `name` (string) (Readonly) The attributes name.
+ `prefix` (?string) (Readonly) The namespace prefix of the attribute, or null if no prefix is specified.
+ `ownerElement` (Element) (Readonly) The element that the Attr is attached to.
+ `value` (string) The attribute's value.

## Example `Attr` usage

### Moving an attribute between elements

```html
<!doctype html>
<ul id="shop-items">
	<li id="arduino">Arduino</li>
	<li id="raspberry-pi" class="special-offer special-offer-two-for-one">Raspberry Pi</li>
	<li id="class">PIC</li>
</ul>
```

```php
$arduinoElement = $document->getElementById("arduino");
$raspberryPiElement = $document->getElementById("raspberry-pi");

// Reference the attribute, remove it from its current parent, reattach it to new parent.
$attribute = $raspberryPiElement->getAttributeNode("class");
$raspberryPiElement->removeAttributeNode($attribute);
$arduinoElement->setAttributeNode($attribute);
```

# CharacterData

[Jump to the CharacterData source code](https://github.com/PhpGt/Dom/blob/master/src/CharacterData.php)

[Read CharacterData specification](https://dom.spec.whatwg.org/#interface-characterdata)

The CharacterData type represents a Node that contains a string of characters. This is an abstract type, implemented by [Text](#text) and [Comment](#comment) (see below).

# ChildNode

[Jump to the ChildNode source code](https://github.com/PhpGt/Dom/blob/master/src/ChildNode.php)

[Read ChildNode specification](https://dom.spec.whatwg.org/#interface-childnode)

The ChildNode trait contains methods that are particular to Node objects that have a parent. The trait is used by the following classes:

+ [Element](#element)
+ [DocumentType](#documenttype)
+ [CharacterData](#characterdata)

## Methods

+ `remove() : void` Removes this ChildNode from the children list of its parent
+ `before(DOMNode $node) : void` Inserts another Node into the children list of this ChildNode's parent, just before this ChildNode
+ `after(DOMNode $node) : void` Inserts another Node into the children list of this ChildNode's parent, just after this ChildNode
+ `replaceWith(DOMNode $replacement) : void` Replace this ChildNode in the children list of its parent with the supplied replacement node

## Example `ChildNode` usage

### Click one of three buttons to move it to the top of the list

```html
<!doctype html>
<form method="post">
	<button id="buttonA" name="order" value="A">A</button>
	<button id="buttonB" name="order" value="B">B</button>
	<button id="buttonC" name="order" value="C">C</button>
</form>
```

```php
// If a button has been clicked, its value will be in the POST `order` key
if(isset($_POST["order"])) {
	// Reference the form and its first button:
	$form = $document->forms[0];
	$firstButton = $form->firstEElementChild;

	// Reference the clicked button, then replace the first button with it.
	$clickedButton = $form->querySelector("[value='" . $_POST["order"] . "']");

	if($firstButton !== $clickedButton) {
		$firstButton->before($clickedButton);
	}

}
```

# Comment

[Jump to the Comment source code](https://github.com/PhpGt/Dom/blob/master/src/Comment.php)

[Read Comment specification](https://dom.spec.whatwg.org/#interface-comment)

The Comment interface represents textual notations within markup; although it is generally not visually shown, such comments are available to be read in the source view. Comments are represented in HTML and XML as content between '<!--' and '-->'. In XML, the character sequence '--' cannot be used within a comment.

## Methods

_This interface has no specific method, but inherits those of its parent, [CharacterData](#characterdata)._

## Example `Comment` usage

### Output a comment to the page to help developers track closing tags

```html
<!doctype html>
<h1>Below is a potentially very long element</h1>

<div class="c-long-container long">
	<header>
		...
	</header>
	<ul>
		...
	</ul>
	<footer>
		...
	</footer>
</div>
```

```php
// Loop over all "long" elements.
foreach($document->querySelectorAll(".long") as $longElement) {
// Set the value using createComment and appendData for explanatory purposes.
	$comment = $document->createComment("End: ");
	$comment->appendData($longElement->className);

// Insert the comment after the long element's closing tag.
	$longElement->after($comment);
}
```

Output HTML (with descriptive comment on ending tag):

```html
		...
	</footer>
</div><!-- End: c-long-container long -->
```

# Document

[Jump to the Document source code](https://github.com/PhpGt/Dom/blob/master/src/Document.php)

[Read Document specification](https://dom.spec.whatwg.org/#interface-document)

The Document base class is inherited by [HTMLDocument](#htmldocument) and [XMLDocument](#xmldocument), and describes the common properties and methods for any kind of document. It represents the whole web page that will be sent to the browser and serves as an entry point into the web page's content, which is the DOM tree.

The Document interface uses the [ParentNode](#parentnode) trait, as it contains the `head` and `body` elements.

# DocumentFragment

[Jump to the DocumentFragment source code](https://github.com/PhpGt/Dom/blob/master/src/DocumentFragment.php)

[Read DocumentFragment specification](https://dom.spec.whatwg.org/#interface-documentfragment)

A DocumentFragment is a Node of the document that exists on its own, without any parent node. It can be used to build up an isolated tree of nodes to append to an existing Node of the document. When a DocumentFragment is appended to the an existing Node, all of the fragment's children are moved into the children list of that Node, leaving an empty DocumentFragment with no children.

Because a DocumentFragment is not connected to the tree, all manipulation that occurs within nodes of a DocumentFragment have no performance overhead on the rest of the document. When working with large documents or performing "heavy lifting" operations on multiple nodes, performance gains can be achieved by doing the manipulation within a DocumentFragment.

## Example `DocumentFragment` usage

### Custom elements used to avoid repeating/nested HTML

#### shop.html

```html
<ul class="shop-item-list">
	<li>
		<shop-item id="123" name="Raspberry Pi" price="34.44"></shop-item>
	</li>
	<li>
		<shop-item id="456" name="Arduino" price="16.99"></shop-item>
	</li>
</ul>
```

#### template-shop-item.html

```html
<a href="/shop/item/">
	<h1>ITEM NAME</h1>
	<h2>£0.00</h2>
</a>
```

```php
$shopItemFragmentHtml = file_get_contents("template-shop-item.html");
$fragment = $document->createDocumentFragment();
$fragment->appendXML($shopItemFragmentHtml);
$shopItemList = $document->getElementsByTagName("shop-item");

foreach($shopItemList as $shopItemElement) {
// Create a clone of the fragment as a template element.
	$template = $fragment->cloneNode(true);
// Set the elements of the fragment to their correct values.
	$link = $template->querySelector("a");
	$h1 = $template->querySelector("h1");
	$h2 = $template->querySelector("h2");

	$link->href .= $shopItemElement->id;
	$h1->textContent = $shopItemElement->getAttribute("name");
	$h2->textContent = $shopItemElement->getAttribute("price");
// Replace the custom element with the contents of the fragment.
	$shopItemElement->replaceWith($template);
}
```

#### template

# DocumentType

// TODO.

# Element

// TODO.

# HTMLCollection

// TODO.

# HTMLDocument

// TODO.

# LiveProperty

// TODO.

# Node

// TODO.

# NodeList 

// TODO.

# NonDocumentTypeChildNode

// TODO.

# ParentNode

// TODO.

# Text

// TODO.

# TokenList

// TODO.

# XMLDocument

// TODO.
