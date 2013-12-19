*About Fancytree persistence extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-persist.html)


Store and restore tree status using cookies:

  * Store key of active and focused node as cookie.
  * Store key list of expanded and selected nodes as cookie.
  * Restore tree state from cookies when page is reloaded.


### Example:

In addition to jQuery, jQueryUI and Fancytree, include `jquery.cookie.js` and
`query.fancytree.persist.js`:

```html
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
  <script src="js/jquery.cookie.js" type="text/javascript"></script>

  <link href="skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.persist.js" type="text/javascript"></script>
```

Enable `persist` extension and pass options:

```js
  $("#tree").fancytree({
    extensions: ["persist"],
    checkbox: true,
    persist: {
      // Available options with their default:
      cookieDelimiter: "~",    // character used to join key strings
      cookiePrefix: undefined, // 'fancytree-<treeId>-' by default
      cookie: { // settings passed to jquery.cookie plugin
        raw: false,
        expires: "",
        path: "",
        domain: "",
        secure: false
      },
      overrideSource: false,  // true: cookie takes precedence over `source` data attributes.
      types: "active expanded focus selected"  // which status types to store
    },
    source: {
      url: "ajax-tree-local.json"
    },
    lazyload: function(e, data) {
      data.result = {url: "ajax-sub2.json"}
    }
  });
```

Clear all status types:

```js
  $("#tree").fancytree("getTree").clearCookies("active expanded focus selected");
```


#### Persistence in a lazy world

If the tree uses lazy loading, things may get complicated. 
For example it may not be possible to re-activate a node on page reload, if this
node is not part of the initial tree.  
It may be neccessary to load all parent nodes before the final node can be 
activated.

Two options are available:

  1. Use the `loadKeyPath()` to re-load nested nodes 
  2. Let the server evaluate the cookies and return data accordingly

##### Use loadKeyPath()
TODO

##### Support persistence in the backend
TODO
```html
```
