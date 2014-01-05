*About Fancytree edit extension.*

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html)
  * [[SpecEdit]](Discussion)


Allow to change node titles using inline editing.

  * Edit titles by pressing F2
  * ...


### Example:

In addition to jQuery, jQueryUI and Fancytree, include `query.fancytree.edit.js`:

```html
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>

  <link href="skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.edit.js" type="text/javascript"></script>
```

Enable `persist` extension and pass options:

```js
$("#tree").fancytree({
  extensions: ["edit"],
  edit: {
    // Available options with their default:
    adjustWidthOfs: 4,   // null: don't adjust input size to content
    inputCss: {minWidth: "3em"},
    triggerCancel: ["esc", "tab", "click"],
    triggerStart: ["f2", "dblclick", "shift+click", "mac+enter"],
    beforeClose: $.noop, // Return false to prevent cancel/save (data.input is available)
    beforeEdit: $.noop,  // Return false to prevent edit mode
    close: $.noop,       // Editor was removed
    edit: $.noop,        // Editor was opened (available as data.input)
    save: $.noop         // Save data.input.val() or return false to keep editor open
  },
  [...]
});
```

Clear all status types:

```js
$("#tree").fancytree("getTree").clearCookies("active expanded focus selected");
```


### Persistence in a lazy world

If the tree uses lazy loading, things may get complicated. 
For example it may not be possible to re-activate a node on page reload, if this
node is not part of the initial tree.  
It may be neccessary to load all parent nodes before the final node can be 
activated.

Two options are available:

  1. Use the `loadKeyPath()` to re-load nested nodes.
  2. Let the server evaluate the cookies and return data accordingly.

##### Use loadKeyPath()
TODO

##### Support persistence in the backend
TODO

The server reads the key list of expanded nodes from the cookie and adds these 
child nodes to the response: 
(Python pseudo code)
```py
def get_child_data_list(node_key, expanded_key_list):
    result_list = []
    # Read `node` objects from our database
    child_node_list = get_child_nodes(node_key)
    # Convert nodes to Fancytree data dicts
    for node in child_node_list:
        data = {"title": node.name, 
                "key": node.guid,
                "lazy": True}
        if node.guid in expanded_key_list:
            data["expanded"] = True
            data["children"] = get_child_data_list(node.guid, expanded_key_list)
        result_list.append(data)
            
    return result_list

@cherrypy.exposed
def getTreeNodes(rootKey):
    """This is the web service handler"""
    if rootKey == "root":
        expanded_key_list = get_cookie_value("fancytree-1-expanded").split("~")
    else:
        expanded_key_list = []

    result_list = get_child_data_list(rootKey, expanded_key_list)
    return to_json(result_list)
```

```JS
$("#tree").fancytree({
  [...]
  source: {
    url: "getTreeNodes",
    data: {rootKey: "root"}
  }, 
  lazyLoad: function(e, data){
    url: "getTreeNodes",
    data: {rootKey: data.node.key}
  }, 
  [...]
});
```
