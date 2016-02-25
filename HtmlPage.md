HtmlPage represents a html page, in order to create and print htmlpage with title Hello world you just do:

```
$html_page = new HtmlPage('Hello world');
$html_page->PrintHtml();
```

It's defined in psf/includes/htmlpage.php and it's contained in the default class set.

Variables
=================

'''Title''': title of a page
'''Body''':  body of a page (not a full html source code, but user defined body), in most cases you never need to directly use this

Functions
=================

'''PrintHtml''': Prints a html source code of a page into stdout
