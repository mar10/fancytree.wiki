*About Fancytree edit extension.*

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html)
  * [[SpecEdit]](Discussion)


Allow to change node titles using inline editing.

  * Edit titles by pressing F2
  * ...


### Example

In addition to jQuery, jQueryUI and Fancytree, include `query.fancytree.edit.js`:

```html
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>

  <link href="skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.edit.js" type="text/javascript"></script>
```

Enable `edit` extension and pass options:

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

For example:

```js
$("#tree").fancytree({
  extensions: ["edit"],
  ...
  edit: {
    beforeClose: function(event, data){
      // data.input is available, e.g. `data.input.val()` is the current text.
      // Return false to prevent cancel/save (data.input is available)
    },
    beforeEdit: function(event, data){
      // Return false to prevent edit mode
    },
    close: function(event, data){
      // Editor was removed
    },
    edit: function(event, data){
      // Editor <input> element was created (available as data.input) and contains
      // the current node.title
    },
    save: function(event, data){
      // data.node.title still contains the original value.
      // `data.input.val()` contains the current user input text.
      // Return false to keep editor open, or
      // save data.input.val() to your backend and return true. In this case 
      // the input control is removed and node.title will be updated.
      alert("save " + data.input.val());
    }
  }
});
```


# Recipes

##### [Howto] Append a new sibling node after an existing node

```js
var tree = $("#tree").fancytree("getTree"),
    node = tree.getActiveNode(),
    newData = {title: "New Node"},
    newSibling = node.getParent().addChildren(newData, node.getNextSibling());
```
