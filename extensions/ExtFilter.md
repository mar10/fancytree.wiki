*About Fancytree filter extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html)


Allow to dimm or hide nodes based on a matching expression.


#### Options

- **mode**, type: {'dimm' | 'hide'}, default: 'dimm'<br>
  Defines if unmatched nodes are grayed out or hidden.


#### Events

(n.a.)


#### Methods

- `{void} tree.clearFilter()`<br>
  Reset the filter.

- `{integer} tree.filterBranches(filter)`<br>
  Dimm or hide unmatched branches. Matching nodes are displayed *together with all descendants*.<br>
  `filter: {function | string} `

- `{integer} tree.filterNodes(filter, leavesOnly)`<br>
  Dimm or hide unmatched nodes.<br>
  `filter: {function | string}`<br>
  `leavesOnly {boolean}`, default: *false*. Defines if only end nodes should be considered for matching.


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.edit.js`:

```html
  <script src="//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="//ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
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
$("#tree").getTree().filterNodes("foo");

// Restrict search to end nodes:
$("#tree").getTree().filterNodes("foo", true);
```

For more complex searches, we can pass a compare function:

```js
var rex = new RegExp("foo", "i");
$("#tree").getTree().filterNodes(function(node) {
  return rex.test(node.title);
});

$("#tree").getTree().filterNodes(function(node) {
  return node.data.customFlag === true;
});
```

We can match whole branches too:

```js
$("#tree").getTree().filterBranches(function(node) {
  return node.key === "abc";
});
```


# Recipes

##### [Howto] ...

