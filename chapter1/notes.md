## Bringing CSS and HTML Together

* HTML documents have an inherent structure.

* Documents are supposed to have internal strcutre which is altogether different than a visual structure.

* In our rush to create the coolest-looking pages on the web, we bent, warped and fenerally ignored the idea that pages should contain information with some structural meaning.

### The link Tag
```
<link rel ="stylesheet" type="text/css" href="sheet1.css" media="all">
```

* The basic purpose of a link tag is to allow HTML authors to associate other documents with the document containing the link tag. CSS uses it to link stylesheets to the coument.

* These stylesheets, which are not part of the HTML document but are still used by it, are referred to as external stylesheets. This is because they're stylesheets that are external to the HTML document.

* To successfully load an external stylesheet, `link` must be placed inside the `head` element. This will cause the web browser to locate and load the stylesheet and use whatever styles it contains to render the HTML document.

**Hints: _`@import` declaration must be placed at the beginning of the stylesheet that contains them_** 

**Note:** _An external stylesshet cannot contain any document markup at all, only CSS rules and CSS comments. The presence of markup in an external stylesheet can cause some or all of it to be ignored._


**Attributes**
The attributes and values for the `link` tag are fairly straightforward. `rel` stands for "relation," and in this case, the relations is `stylesheet.` The attribute type is always set to `text/css`. This value describes the type of data that will be loaded using the `link` tag. That way, the web browser knows that the stylesheet is a CSS stylesheet, a fact that will determine how the browser deals with the data it imports.

* Next, `href` attribute. The value of this attribute is the URL of your stylesheet. This URL can be either absolute or relative, depending on what works for you.

* Finally, we have the `media` attrribute. The value of this attribute is one or more media descriptors, which are rules regarding media types and the features of those media, with each rule seperated by a comma. Thus, for example, you can use a linked stylesheet in both screen and projection media.

```
<link rel="stylesheet" type="text/css" href="visual-sheet.css" media="screen, projection">
```

**Alternate Stylesheets**
It's also possible to define `alternate stylesheets.` These are defined by making the value of the `rel` set to `alternate stylesheet` and they are used in document presentation only if selected by the user.

Should a browser be able to use alternate stylesheet, it will use the values of the link element's `title` attribute to generate a list og style alternatives. So you could write the following:

```html
<link rel="stylesheet" type="text/css" href="sheet1.css" title="Default">

<link rel="alternate stylesheet" type="text/css" href="bigtext.css" title="Big Text" >

<link rel="alternate stylesheet" type="text/css" href="zany.css" title="Crazy colors!">
```

Users could thenm pick the style they want to use, and the browser would switch from the first one, labeled "Default" in the case to whichever the user picked.

### The style Element

* The `style` element is one way to include a stylesheet, and it appears in the document itself:

`<style type="text/css"> ... </style>`

* `style` should always use the attribute type; in the case of a CSS document, the correct value is "text/css", just as it was with the link element.

* The styles between the opening and closing `style` tags are reffered to as the _document stylesheet or the embedded stylesheet_. It contains many of the styles that will apply to the document, but it can also contain multiple links to external stylesheets using the `@import` directive.

### The `@import` Directive
* the `@import` directive is very similar to `link:`.

```css
@import url(sheet2.css);
```

* Just like `link`, `@import` can be used to direct the web browser to load an external stylesheet and use its styles in the rendering of the HTML document. The only major difference is the syntax and placement of the command.

* `@import` is found inside the `style` container. It must be placed before the other CSS rules or it won't work at all.

```html
<style type="text/css">
@import url(styles.css); /* import comes first */

h1 {
    color: gray;
}
</style>
```

* There can be more than one @import statement in a document. Unlike link, however, the stylesheets of every @import directive will be loaded and used; there is no way to designate alternate stylesheets with @import

* As with `link`, you can restrict imported stylesheets to one or more media by providing media descriptors after the stylesheet's URL

```css
@import url(sheet2.css) all;
@import url(blueworld.css) screen;
@import url(zany.css) projection, print;
```

* `@import` can be very useful if you have an external stylesheet that needs to use the styloes found in other external stylesheets.

```css
@import url(http://example.org/library/layout.css);
@import url(basic-text.css);
@import url(printer.css) print;

body {
    color: red;
}

h1 {
    color: blue;
}
```

### Inline Styles
* For cases where you want to just assign a few styles to one individual element, without the need for embedded or external stylesheets, emply the HTML attribute `style` to set an inline style:

```html
<p style="color: gray"> The most wonderful of all breakfast foods is the waffle-a ridged and cratered slab of home-cooked, fluffy goodness...
</p>
```

* Use of the `style` attribute is not generally recommended. Indeed, it is very unlikely to appear in XML langauges other than HTML. Many of the primary advantages of CSS - the ability to organize centralized styles that control an entire document's appearance or the apearance of all documents on a web server - are negated when you place styles into a `style` attribute. In mnay ways inline styles are not much better than the font tag, although they do have a good deal more flexibility in terms of what visual effects they can apply.

## Stylesheet Contents

**Few Top Level things to cover regarding what can or can't go into a stylesheet**

### Markup
* _There is no markup in stylesheet_. The one exception is HTML comment markup, which is permitted inside `style` elements for historical reasons:

```html
<style type="text/css"> <!--
h1 {
    color: maroon;
}
body {
    background: yellow;
}

--></style>
```
That's it.

### Vendor prefixing
* Pieces of CSS declarations with dashes and labels in front of them, like this: `-o-border-image`. These are called _vendor prefixes_, and are a way to tell browser vendors to mark properties, values, or other bits of CSS as being experimental or propriety (or both). 

**Examples**
-epub-  :   International Digital Publishing Forus epub format

-moz-   :   Mozilla-based browsers (e.g firefox)

-ms-    :   Microsoft Internet Explorer

-o-     :   Opera-based browsers

-webkit- :  Webkit-based browsers (e.g safari and Chrome)

* Vendors started out as a way for browser vendors to test out new features, without worrying about being locked into legacy behaviors that were incompatible with other browsers.

* Be aware that now, it is entirely possible that you'll never write prefixed CSS, but you may encounter it int he wild, or inherit it in a legacy codebase.

### Whitespace Handling
* CSS is basically insentitive to rules, and largely insensitive to whitespace within rules, although there are a few exceptions.

* CSS treats whitespace just like HTML does: any sequence of whitespace characters is collapsed to a single space for parsing purposes.

* Whitespace can be largely omitted. Indeed, this is usually the case with _minified_ CSS, which is CSS that's had every last possible bit of extraneous whitespace removed.

### CSS Comments
* CSS does allow for comments. They're surrounded by /* */:

```
/* This is a CSS1 comment */
```
* It is important to note that CSS comments cannot be nested.

```css
/* This is a comment, in which we find
another comment, which is WRONG
    /* Another comment */
and back to the first comment. */

```

* CSS comments are treated by the CSS parser as if they do not exist at all, and so do not count as whitespace for parsing purposes.

### Media Queries
With _media queries_, an author can define the media environment in which a given stylesheet is used by the browser.

### Simple Media Queries
Suppose we want some differing styles for situations where the styles are shown in a projection setting, such as a slide show. Here are two very simple bits of CSS:

```css
h1 {color: maroon;}

@media projection {
    body {
        background: yellow;
    }
}
```

### Media Types
* The most basic form of media queries are _media types_, which first appeared in CSS2. 

These are simple labels for different kinds of media:

`all`
    Use in all presentational media.

`print`
    Use when printing the document for sighted users and also when displaying print preview of the document.

`screen`
    Use when presenting the document in a screen medium like a desktop computer monitor. All web browsers running on such systems are screen-medium user agents.

### Feature Queries

* Between 2o15 ·nd and 2016, CSS gained the ability to apply blocks of CSS when certain CSS propety-value combinations were supported by user agent. These are known as _feature queries_.

* They are very similar to media queries in structure. Consider a situation where you want to apply color to element if `color` is a supported property. That would look like this:

```css
@supports (color: black) {
    body {color: black;}
    h1 {color: purple;}
    h2 {color: navy;}
}
```

* Feature queries are a perfect way to progressively enhance your styles. That says, in effect, "If you recognize and can do something with property-value combination `color: black`, apply these style. Otherwise, skip these styles."



# Chapter 2 - Selectors

* One of the primary advantages of CSS is its ability to easily apply a set of styles to all elements of the same type.

## Basic Style Rules
* A central feature of CSS is its ability to apply certain rules to an entire set of element types in a document.

* CSS allows you to create rules that are simple to change, edit, and apply to all the text elements you define.

```css
h2 {color: gray;}
```
### Element Selectors
* An element selector is most often an HTML element, but not always

```css
html {color: black;}
h1 {color: gray;}
h2 {color: silver;}
```

### Declarations and Keywords
* The declaration block contains one or more declarations.
* A value is either a single keyword or a space-seprated list of one or more keywords that are permitted for that property.
* There are also some keywords that are separated by commas. When declaring multiple values, such as multiple background images, transition properties, and shadows, the declarations are separated with commas. Additionally, parameters in functions such as linear gradient and transforms, are comma separated, as the following examples shows:

```css
.box {
    box-shadow: inset -1px -1px white, 3px 3px 3px rgba(0,0,0,0.2);
    background-image: url(myimage.png), linear-gradient(180deg, #FFF 0%, #000 100%);
    transform: translate(100px, 200px);
}

a:hover {transition: color, background-color 200ms ease-in 50ms;}
```

### Grouping
What if you want the same style to apply to multiple elements? If that's the case, you'll want to use more than one selector or apply more than one style to an element or group of elements.

### Grouping Selectors
Let's say you want `h2` and `p` elements to have gray text. The easiest way to accomplish this is to use the following declaration:

h2, p {
    color: gray;
}

* `(color: gray)` applies to the elements referenced by both selectors. The comma tells the browser that there are two different selectors involved in the rule. Leaving out the comma will give the rule a completely different meaning.

Note: They are no limits to how many selectors you can group.

## Class and ID Selectors
* Element selectors are fine to a point, but there are times when you need something a little more specialized.

* In addition to raw document elements, there are class selectors and ID selectors, which let you assign styles in a way that is independent of document elements. These selectors can be used on their own or in conjunction with element selectors.

### Class Selectors
* The most common way to apply styles without having to worry about the elements involved is to use _class selector_. 

### Multiple Classes
* In HTML document, it's possible to have spave-separated list of words in a single `class` value.

* By chaining two class selectors together, you can select only those elements that both class names, in any order. 

### ID Selectors
* In some ways, ID selectors are similar to class selectors, but there are a few crucial differences. First, ID selectors are preceded by an octothorpe (#) - also known as a pound sign (in the US), hash sign etc.

`#first-para {font-weight: bold;}`

* The second difference is that instead of referencing values of the class attributes, ID selectors refer, unsurprisingly, to values found in id attributes.

* Another similarity between classes and IDs is that IDs can be selected independently of an element. You know only that it will exist in each document, occur in an arbitrary element, and appear no more than once.

### Deciding Between Class and ID
* You may assign classes to any number of elements, as demostrated earlier. IDs, on the other ahdn, should be used once, and only once, within an HTML document. Therefore, if you have an element with an `id` value of `lead-para`, no other element in that document should have an `id` value of `lead-para`.

* Having more than one of the same ID value in a document makes DOM scripting difficult, since functions like `getElementById()` depend on there being one, and only one, element with a give ID value.

* Unlike class selectors, ID selectors can't be combined with other IDs, since ID attributes do not permit a space-separated list of words.

* Another difference between class and `id` names is that IDs carry more weight when you're tyring to determine which styles should be applied to a given element.

* Also note that class and ID selectors may be case-sensitive, depending on the document language. HTML defines class and ID values to be case-sensitive.

## Attribute Selectors
* When it comes to both class and ID selectors, what you're really doing is selecting values of attributes. 

* In other markup languages, these class and ID selectors may not be available. To address this issue, CSS2 introduced _attribute selectors_, which can be used to select elements based on their attributes and the values of those attributes.

* There are four general types of attribute selectors: _simple attribute selectors_, _exact attribute value selectors_, _partial-match attribute selectors_, and _leading-value attribute selectors._

### Simple Attribute Selectors
* If you want to select elements that have a certain attribute, regardless of that attribute's value, you can use a _simple attribute selector_. 

* For example to select all `h1` elements that have a class attribute with any value and make their text silver

```css
h1[class] {
    color: silver;
}

img[alt] {
    ... : ...
}

a[href][title] {
    ... : ...
}
```

### Selection Based on Exact Attribute Value
* You can further narrow the selection process to encompass only those elements whose attributes are a certain value.

* For example, let's say you want to boldface any hyperlink that points to a certain document on the web server. This would look like something like:

```css
a[href="http://www.css-discuss.org/about.html"] {
    font-weight: bold;
}
```

### Selection Based on Partial values
* Odds are that you'll want to select elements based on portions of their attribute values, rather than the full value. For such situations, CSS actually offers a variaty of options for matching substrings in an attributes's value.

- [ ~= ] : Select elements whose value "contains" in a sepreated list of words
- [ *= ] : Select elements whose value "contains" the substring
- [ ^= ] : Select element whose value "begins" with
- [ $= ] : Select elements whose values "ends" with
- [ |= ] : Selects any element whose value "starts" with or "exactly" equal to.

### The Case Insensitveity Identifier
* CSS selectors level 4 introduces a case-insensitivity option to attribute selectors. Including `i` before the closing bracket will allow the selector to march attribute value case-insensitivity, regardless of docment language rules.

* For example, suppose we want to select all links to PDF documents, but you don't know if they'll end in .pdf, .PDF, or even .Pdf. Here's how

```css
a[href$='.PDF' i]
```

* The case insensitivity option is available for all attribute selectors.


## Using Document Structure
* CSS is powerful because it uses the structure of documents to determine appropriate styles and how to apply them.

### Understanding the Parent-Child Relationship
* Much of the power of CSS is based on the _parent-child relationship_ of elements.

* HTML documents are based on hierarchy of elements, which is visible in the "tree" view of the document.

* Every element in the document is either the _parent_ or the _child_ of another element.

* The terms "parent" and "child" are specific applications of the terms _ancestor_ and _descendant_. There's a difference between them: In tree view, if an element is exactly one level above or below another, then they have a parent-child relationship. If the parth from one element to another is traced through two or more levels, the elements have an ancestor-descendant relationship, but not a parent-child relationship.

* The `html` element is also called the _root element_.

### Descendant Selectors
* Descendant selectors are also known as _contextual selectors_.
* Defining descendant selectors is the act of creating rules that iperate in certain structural circumstances.

```css
h1 em {
    color: gray;
}
```
* This rule will make gray any text in an `em` element that is the descendant of an `h1` element.

* In a descendant selector, the selector side of a rule is composed of two or more space-seperated selectors. The space between the selectors is an example of a _combinator_. Each space combinator can be translated as "***found within***", "**_which is part of_**", or "**_that is a descendant of_**"

* `h1 em` can be read as "Any `em` element that is a descendant of an `h1` element."

### Selecting Children
* You might want to narrow your range to select an element that is a child of another element. To do this, you use the **child combinator**, which is the greater-than symbol (>)

```css
h1 > strong {
    color: red
}
```

### Selecting Adjacent Sibling Elements
* To select an element that immediately follows another element with the same parent, you use the _adjacent-sibling combinator_, represented as a plus symbol (+). 

```css
/* To remove the top margin from a paragraph immediately following an h1 element write */
h1 + p {
    margin-top: 0;
}
```

### Selecting Following Siblings
* Selectors level 3 introduced a new sibling combinator called the `general` sibling combinator. This lets you select any element that follows another element when both element share the same parent, represented using the tilde (~) combinator

## Pseudo-Class Selectors
* Pseudo class selects elements based on state or characteristics that are not present in the document tree

* Pseudo-class selectors let you assign styles to what are, in effect, phantom classes that are inferred by the state of certian elements, or makrup patterns within the document, or even by the state of the document itself.

### Combining Pseudo-Classes
* CSS makes it possible to combine ("chain") pseudo-classes together. For examples, you can make unvisited links red when they're hovered and visited links maroon when they're hovered:

```css
a:link:hover {
    color: red;
}

a:visited:hover {
    color: maroon;
}
```

* Note, a link cannot be both visited and unvisited, so a `:link:visited` doesn't make any sense and will never match anything.

### Structural Pseudo-Classes
* The majority of pseudo-classes are structural in nature; that is, they refer to the markup structure of the document. Most of them depend on patterns within the markup, such as choosing every third child paragraph, but others allow you to address specific types of elements.

* All pseudo-classes, without exceptions, are a word preceded by a single colon (:), and they can appear anywhere in a selector.

* Pseudo-classes always refer to the element to which they're attached, and no other.

#### **Selecting the root element**
* The pseudo-class `:root` selects the root element of the document.

```css
:root {
    border: 10px dotted gray;
}

body {
    border: 10px solid black;
}
```

* In HTML documents, you can always select the `html` element directly, without having to use the `:root` pseudo-class. 

**Note:** _There's a difference between the `html` and `:root` selectors in terms of specificity_

#### **Selecting empty elements**
* With pseudo-class `:empty`, you can select any element that has no children of any kind, including **text nodes**, which covers both text and whitespace.

```css
p:empty {
    display: none;
}
```

* As of late 2017, `:empty` is unique in that it's the only CSS selector that takes text nodes into consideration when determining matches. Every other type in Selectors level 3 considers only elements, and ignores text nodes entirely.

#### **Selecting unique children**
* If you've every wanted to select all the images that are wrapped by a hyperline lement, the `:only-child` pseudo-class is for you. It selects elements when they are the ONLY CHILD element of another element.

```css
img:only-child {
    border: 1px solid black;
}

/* only-of-type */
a[href] img:only-of-type {
    border: 5px solid black;
}
```

* Note: The difference is that `:only-of-type` will match any element that is the only of its type among all its siblings, whereas `:only-child` will only match if an element has no siblings at all.

* The following code can be very useful in cases such as selecting images within paragraphs without having to worry about the presence of hyperlinks or other inline elements

```css
p > img:only-of-type {
    float: right;
    margin: 20px;
}
```

* You can also use this pseudo-class to apply extra styles to ann `h2` when it's the only one in a section of a document, like this:
```css
section > h2:only-of-type {
    font-size: 2.4rem;
}
```

* One more thing to make clear, which is that `:one-of-type` refers ONLY to elements and nothing else. Consider the following
```css
p.unique:one-of-type {
    color: red;
}
```

```html
<div>
    <p class="unique"> This paragraph has a 'unique' class. </p>
    <p> This paragraph doesn't have a class at all. </p>
</div>
```

* In the above case, neither of the paragraphs will be selected. Because, there are two paragraphs that are descendants of the `div`, so neither of them can be the only one of their type.

#### **Selecting first and last children**
* The pseudo-class :first-child and :last-child is used to select elements that are the first children of other elements.

* It's very common to want to apply special styling to the first and last child of an element.

```css
p:first-child {
    /* ...:... */
}

li:last-child {
    background-color: red;
}
```

#### ** Selecting first and last of a type
* In a manner similar to selecting the first and last children of an element, you can select first or last type of element within another element. This permits things like selecting the first table inside a given element, regardless of whatever elements come before it.

```css
table:first-of-type {
    border-top: 2px solid gray;
}
```

#### **Selecting every nth child**
* Rather than define a literally infitnite number of named pseudo-classes, CSS has the `nth-child()` pseudo-class. By filling integers or even simple algebraic expressions into the parentheses, you can select any arbitrarily numbered child elements you like.

* `:first-child` equivalent of `:nth-child` is the `nth-child(1)`