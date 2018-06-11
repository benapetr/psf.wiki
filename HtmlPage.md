HtmlPage represents a html page, in order to create and print htmlpage with title Hello world you just do:

```
$html_page = new HtmlPage('Hello world');
$html_page->PrintHtml();
```

It's defined in psf/includes/htmlpage.php and it's contained in the default class set.

Variables
=================

**Title**: title of a page

**Body**:  body of a page (not a full html source code, but user defined body), in most cases you never need to directly use this

**UseTidy**: if set to true the output HTML code will be formatted using PHP tidy module. This module must be installed on server for this to work.

Functions
=================

**AppendHtmlLine($html, $indent = -1)**: Insert a line of html into body of a page (to bottom of the body). If $indent contains anything else than -1 it's indented by that value, if it's -1 the indentation is automatic.

**IndentText($text, $in)**: Static function, returns a block of text defined in $text indented by value $in.

**PrintHtml()**: Prints a html source code of a page into stdout

Internal resource loading
=================
Each page object has attributes (array):

* InternalCss
* InternalJs

Appending to these will generate appropriate header code to include CSS / JS into webpage.