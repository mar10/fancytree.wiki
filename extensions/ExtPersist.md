*About Fancytree persistence extension.*

  * Status: production
  * [example](https://wwWendt.de/tech/fancytree/demo/sample-ext-persist.html)
  * [[Discussion|SpecPersistence]]


Store and restore tree status using local/session storage or cookies:

  * Store key of active and focused node as cookie.
  * Store key list of expanded and selected nodes as cookie.
  * Restore tree state from cookies when page is reloaded.

Persistence stores node keys, so the source data should contain reproducible
`node.key` values.

**Some notes about selection persistence**

We currently store only the key of selected *top* nodes using
`tree.getSelectedNodes(true)` and call `fixSelection3AfterClick()` for those
nodes when they are restored.

Also, the `overrideSource` option only considers nodes that have been
*selected* by the user and thus are persisted in the cookie.
In this case, a node will be selected in the reloaded tree, even if the Ajax
response contains `selected: false`.<br>
However, if the user *deselects* a previously selected node, this fact is not
stored in the cookie: the deselected keys are simply removed from the list, and
cannot be distinguisehd from nodes that where initially deselected.
Persistence for selection will work best, if the Ajax data does not contain
preselected nodes.


#### Options

- **cookieDelimiter**, type: {string}, default: '~'<br>
  Character used to join key strings.

- **cookiePrefix**, type: {string}, default: 'fancytree-&lt;treeId>-'<br>
  Used to generate storage keys.

- **cookie**, type: {object}, default: use a session cookie<br>
  Options passed to [`$.cookie` plugin](https://github.com/carhartl/jquery-cookie)
  (only if cookies are used; see also 'store' option).

- **expandLazy**, type: {boolean}, default: false<br>
  *true*: recursively expand and load lazy nodes.

- **expandOpts**, type: {object}, default: {noAnimation: false, noEvents: false}<br>
  Optional `opts` argument passed to setExpanded(true, opts).

- **fireActivate**, type: {boolean}, default: true<br>
  *false*: suppress `activate` event after active node was restored.

- **overrideSource**, type: {boolean}, default: true<br>
  *true*: persisted information will be used, even if source data is set to
  `true` or `false`.<br>
  *false*: persisted information will only be used if source data is `undefined`.

- **store**, type: {string|object}, default: 'auto'<br>
  Storage type<br>
  'local': [localStorage](https://developer.mozilla.org/docs/Web/API/Web_Storage_API),<br>
  'session': [sessionStorage](https://developer.mozilla.org/docs/Web/API/Web_Storage_API),<br>
  'cookie': use [js-cookie](https://github.com/js-cookie/js-cookie) (or legacy [jquery-cookie](https://github.com/carhartl/jquery-cookie) ) plugin.<br>
  'auto': use localStorage if available, fallback to 'cookie'.<br>
  Use 'local' (or 'cookie' with expiration settings) to store status over sessions.<br>
  Pass an object to define a custom storage provider. The provider must implement three methods. This example shows how the 'session' provider is implemented:<br>
  ```js
  store: {
    get: function(key){ return window.sessionStorage.getItem(key); },
    set: function(key, value){ window.sessionStorage.setItem(key, value); },
    remove: function(key){ window.sessionStorage.removeItem(key); }
  }  
  ```

- **types**, type: {string}, default: 'active expanded focus selected'<br>
  Which status types to store, separated by space.


#### Events

- **beforeRestore**<br>
  Fired before tree status is restored. Return `false` to prevent default processing.

- **restore**<br>
  Fired after tree status is restored.


#### Methods

- <del>`{void} tree.clearCookies(types)`</del><br>
  Deprecated. Use `clearPersistData(types)` instead.

- `{void} tree.clearPersistData(types)`<br>
  Reset persistence data store.<br>
  {string} [types='active expanded focus selected']

- `{object} tree.getPersistData()`<br>
  Return persistence information from storage.


### Example

In addition to jQuery, jQueryUI and Fancytree, include
[js-cookie](https://github.com/js-cookie/js-cookie)
(or
[jquery-cookie](https://github.com/carhartl/jquery-cookie)
) and `jquery.fancytree.persist.js`:

```html
  <script src="//code.jquery.com/jquery-3.4.0.min.js"></script>
  <script src="//cdnjs.cloudflare.com/ajax/libs/js-cookie/2.0.1/js.cookie.min.js"></script>

  <link href="skin-win8/ui.fancytree.css" rel="stylesheet">
  <script src="js/jquery-ui-dependencies/jquery.fancytree.ui-deps.js"></script>
  <script src="js/jquery.fancytree.js"></script>
  <script src="js/jquery.fancytree.persist.js"></script>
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
    expandLazy: false, // true: recursively expand and load lazy nodes
    expandOpts: undefined, // optional `opts` argument passed to setExpanded()
    overrideSource: true,  // true: cookie takes precedence over `source` data attributes.
    store: "auto",     // 'cookie': use cookie, 'local': use localStore, 'session': use sessionStore
    types: "active expanded focus selected"  // which status types to store
  },
  [...]
});
```

Clear all status types:

```js
$("#tree").fancytree("getTree").clearCookies();
// only selection data:
$("#tree").fancytree("getTree").clearCookies("selected");
```


### Persistence in a Lazy World

If the tree uses lazy loading, things may get complicated.
For example it may not be possible to re-activate a node on page reload, if this
node is not part of the initial tree.  
In this case we have to load all *parent* nodes before.

Two options are available:

  1. Use the `expandLazy` option to re-load nested nodes.
  2. Let the server evaluate the list of expanded nodes and return data accordingly.


##### 1. Use the `expandLazy` option

**Note** This option is great way for lazy programmers to flood a server with
Ajax requests ;-), so also have a look at the next section.  
**Note** This option requires that all nodes (includng the lazy responses) have
unique, *reproducible* keys.

```js
$("#tree").fancytree({
  extensions: ["persist"],
  persist: {
    expandLazy: true, // true: recursively expand and load lazy nodes
    overrideSource: true,  // true: cookie takes precedence over `source` data attributes.
    ...
  },
  [...]
});
```


##### 2. Let the server evaluate the list of expanded nodes

Given this tree
```js
$("#tree").fancytree({
  extensions: ["persist"],
  persist: {
    expandLazy: false,
    overrideSource: false,
    store: "cookie", // force using cookies!
    ...
  },
  source: {
    url: "getTreeNodes",
    data: {rootKey: "root"}
  },
  lazyLoad: {
    url: "getTreeNodes",
    data: {rootKey: data.node.key}
  },
  [...]
});
```

we could let the server handle persistence (*pseudo code, based on Python and CherryPy*).

The server reads the key list of expanded nodes from the cookie and adds these
child nodes to the response:
```py
def get_child_data_list(node_key, expanded_key_list):
    """Return an array of child definitions for a given parent key."""
    # Read `node` objects from our database
    child_node_list = get_child_nodes(node_key)
    # Convert nodes to an array of Fancytree data dicts
    result_list = []
    for node in child_node_list:
        data = {"title": node.name,
                "key": node.guid,
                "lazy": True}
        # If a node is listed in the cookie as expanded, also load its children
        # recursively
        if node.guid in expanded_key_list:
            data["expanded"] = True
            data["children"] = get_child_data_list(node.guid, expanded_key_list)
        result_list.append(data)

    return result_list

@cherrypy.exposed
def getTreeNodes(rootKey):
    """This is the web service handler, called by Fancytree's `lazyLoad`."""
    if rootKey == "root":
        # Client requests initial top level nodes: also deliver expanded children
        expanded_key_list = get_cookie_value("fancytree-1-expanded").split("~")
    else:
        # Client requests children of a lazy node
        expanded_key_list = []
    # Get the (potentially nested) array of child node definitions
    result_list = get_child_data_list(rootKey, expanded_key_list)
    # and return the result as JSON
    return to_json(result_list)
```

# Recipes

##### [Howto] ...
