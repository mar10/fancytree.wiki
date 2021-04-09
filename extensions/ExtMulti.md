*About Fancytree multi selection extension.*

  * Status: experimental
  * [example](https://wwWendt.de/tech/fancytree/demo/sample-ext-multi.html)


Allow selection of multiple nodes using keyboard/mouse and shift/control modifiers,
similar to Windows File Explorer or Mac Finder:

  * <kbd>Click</kbd>: Select and activate clicked node and deselect all other nodes.
  * <kbd>Ctrl+Click</kbd>: Toggle selection, without deselecting other nodes.<br>
    The active node cannot be de-selected.
  * <kbd>Shift+Click</kbd>: Select range between active and clicked node.
  * <kbd>Up</kbd> / <kbd>Down</kbd>: Select and activate previous/next node and deselect
    all other nodes.
  * <kbd>Shift+Up</kbd> / <kbd>Shift+Down</kbd>: Select and activate previous/next node
    without deselecting other nodes.

**Note:** For best results, the `selectMode: 2` (multi select) option should be set for
the tree (which is the default).

#### Options

- **mode**, type: {string}, default: "sameParent"<br>
  NOT YET IMPLEMENTED!<br>
  Controls behavior of range selection:<br>
  <code>""</code>: No restrictions.<br>
  <code>"sameType"</code>: only allow nodes of the same `node.type` to be selected.<br>
  <code>"sameParent"</code>: only allow children of the same parent to be selected.<br>
  <code>"sameLevel"</code>: only allow nodes of the same indentation level to be selected.


#### Events

n.a.


#### Methods

n.a.


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.multi.js`:

```html
  <script src="//code.jquery.com/jquery-3.6.0.min.js"></script>

  <link href="skin-win8/ui.fancytree.css" rel="stylesheet">
  <script src="js/jquery-ui-dependencies/jquery.fancytree.ui-deps.js"></script>
  <script src="js/jquery.fancytree.js"></script>
  <script src="js/jquery.fancytree.multi.js"></script>
```

```js
$("#tree").fancytree({
  extensions: ["multi"],
  // Displaying checkboxes is optional:
  checkbox: true,  // optional
  checkboxAutoHide: true,  // optional
  // `unselectable` status is honored, so we may use it to restrict shift+click behavior:
  unselectable: function(event, data) {
    return data.node.isFolder();
  },
  multi: {
    mode: "sameParent"  // Restrict range selection behavior
  },
  ...
});
```


# Recipes

##### [Howto] ...
