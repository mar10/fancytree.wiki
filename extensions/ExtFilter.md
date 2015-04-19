*About Fancytree filter extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html)


Allow to dimm or hide nodes based on a matching expression.


#### Options

- **autoApply**, type: {boolean}, default: true<br>
  Re-apply filter on lazy loading.

- **mode**, type: {'dimm' | 'hide'}, default: 'dimm'<br>
  Defines if unmatched nodes are grayed out or hidden.


#### Events

(n.a.)


#### Methods

- `{void} tree.clearFilter()`<br>
  Reset the filter.

- `{integer} tree.filterBranches(filter, opts)`<br>
  Dimm or hide unmatched branches. Matching nodes are displayed *together with all descendants*.<br>
  `filter: {function | string}`<br>
  `opts {object}`, default: `{autoExpand: false}`.<br>
  &nbsp;&nbsp;autoExpand: Temporarily expand matching node parents, while filter is active.

- `{integer} tree.filterNodes(filter, opts)`<br>
  Dimm or hide unmatched nodes.<br>
  `filter: {function | string}`<br>
  `opts {object}`, default: `{autoExpand: false, leavesOnly: false}`.<br>
  &nbsp;&nbsp;autoExpand: Temporarily expand matching node parents, while filter is active.<br>
  &nbsp;&nbsp;leavesOnly: Defines if only end nodes should be considered for matching.


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.filter.js`:

```html
  <script src="//code.jquery.com/jquery-1.11.1.min.js" type="text/javascript"></script>
  <script src="//code.jquery.com/ui/1.11.2/jquery-ui.min.js" type="text/javascript"></script>
  <link href="skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.filter.js" type="text/javascript"></script>
```

```js
$("#tree").fancytree({
  extensions: ["filter"],
  ...
});
// Case insensitive search for titles containing 'foo':
$("#tree").fancytree("getTree").filterNodes("foo");

// Pass additional options in order to restrict search to end nodes or 
automatically expand matching nodes:
$("#tree").fancytree("getTree").filterNodes("foo", {autoExpand: true, leavesOnly: true});
```

For more complex searches, we can pass a compare function instead of a string:

```js
var rex = new RegExp("foo", "i");
$("#tree").fancytree("getTree").filterNodes(function(node) {
  return rex.test(node.title);
});

$("#tree").fancytree("getTree").filterNodes(function(node) {
  return node.data.customFlag === true;
});
```

We can match whole branches too, i.e. matching nodes include all descendants:

```js
$("#tree").fancytree("getTree").filterBranches(function(node) {
  return node.key === "abc";
});
```


# Recipes

##### [Howto] ...
