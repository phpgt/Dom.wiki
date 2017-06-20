Here is a list of all classes that make up DOM in alphabetical order with some basic usage examples:

+ [`Attr`](#Attr) Represents an attribute on an Element object.
+ [`CharacterData`](#CharacterData) Represents a Node object that contains characters.
+ [`ChildNode`](#ChildNode) (Trait) Contains methods that are particular to Node objects that can have a parent.
+ [`Comment`](#Comment) Represents textual notations within markup.
+ [`Document`](#Document) Represents any web page loaded in the browser and serves as an entry point into the web page's content.
+ [`DocumentFragment`](#DocumentFragment) Represents a minimal document object that has no parent.
+ [`DocumentType`](#DocumentType) Represents a Node containing a doctype.
+ [`Element`](#Element) The most general base class from which all objects in a Document inherit.
+ [`HTMLCollection`](#HTMLCollection) Represents a Node list that can only contain Element nodes.
+ [`HTMLDocument`](#HTMLDocument) Provides access to special properties and methods not present by default on a regular (XML) document.
+ [`LiveProperty`](#LiveProperty) (Trait) Internal trait used to allow getting and setting of properties representing live data structures.
+ [`Node`](#Node) A Node is an interface from which a number of DOM types inherit.
+ [`NonDocumentTypeChildNode`](#NonDocumentTypeChildNode) (Trait) Contains methods that are particular to Node objects that can have a parent but not suitable for DocumentType.
+ [`ParentNode`](#ParentNode) (Trait) Contains methods that are particular to Node objects that can have children.
+ [`Text`](#Text) Represents the textual content of Element or Attr.
+ [`TokenList`](#TokenList) Represents a set of space-separated tokens.
+ [`XMLDocument`](#XMLDocument) Provides access to special properties and methods not present by default on a regular document.

# Attr

[Jump to the Attr source code](https://github.com/PhpGt/Dom/blob/master/src/Attr.php)

[Read Attr specification](https://dom.spec.whatwg.org/#interface-attr)

This type represents a DOM element's attribute as an object. In most DOM methods, you will probably directly get or set an element's attribute as a string (e.g., [`Element.getAttribute()`](#Element.getAttribute).

## Properties

+ `name` (string) (Readonly) The attributes name.
+ `prefix` (?string) (Readonly) The namespace prefix of the attribute, or null if no prefix is specified.
+ `ownerElement` (Element) (Readonly) The element that the Attr is attached to.
+ `value` (string) The attribute's value.

# CharacterData

[Jump to the CharacterData source code](https://github.com/PhpGt/Dom/blob/master/src/CharacterData.php)

[Read CharacterData specification](https://dom.spec.whatwg.org/#interface-characterdata)

// TODO.

# ChildNode

// TODO.

# Comment

// TODO.

# Document

// TODO.

# DocumentFragment

// TODO.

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
