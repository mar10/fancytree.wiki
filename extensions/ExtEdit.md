*About Fancytree edit extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html)
  * [[SpecEdit]](Discussion)


Allow to change node titles using inline editing.

  * Edit titles by pressing F2
  * ...


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.edit.js`:

```html
  <script src="//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="//ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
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
      // data.input.val() contains the current user input text.
      // Return false to keep editor open, or
      // Return true to accept the user input. In this case we could use an ajax 
      // request to save data.input.val() to the backend.
      alert("save " + data.input.val());
    }
  }
});
```


# Recipes

##### [Howto] Use ext-edit together with ext-dnd

Fancytree uses the standard [jQuery UI draggable](http://jqueryui.com/draggable/)
which prevents mouse clicks from setting the focus 
([details](https://github.com/mar10/fancytree/wiki/ExtDnd)).

In combination with the ext-edit extension, this can prevent that keyboard input 
(such as [F2]) is delivered to the tree.<br>
Use the `dnd.focusOnClick: true` option in this case.

```js
$("#tree").fancytree({
  extensions: ["dnd", "edit"],
  dnd: {
    focusOnClick: true,  // Focus, although draggable cancels mousedown event
    ...
  },
 edit: {
    ...
 },
 [...]
});
```
