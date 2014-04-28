*About Fancytree filter extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html)


Allow to dimm or hide nodes based on a matching expression.


#### Options

- **mode**, type: {'dimm' | 'hide'}, default: 'dimm'  
  Defines if unmatched nodes are grayed out or hidden.

- **leavesOnly**, type: {boolean}, default: *false*  
  Defines if only end nodes should be considered for matching.


#### Events

(n.a.)


#### Methods

- `{integer} tree.applyFilter(filter)`  
  Dimm or hide nodes.
  `filter: {function | string} `

- `{void} tree.clearFilter()`  
  Reset the filter.


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.edit.js`:

```html
  <script src="//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="//ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
  <link href="skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.filter.js" type="text/javascript"></script>
```

For example:
##### String example
```js
$("#tree").fancytree({
  extensions: ["filter"],
  ...
});

$("#tree").getTree().applyFilter("foo");
```
##### Function example
```js
$("#tree").fancytree({
  extensions: ["filter"],
  ...
});

$("#tree").getTree().applyFilter(function(node) {
  if(new RegExp("foo", "i").test(node.title)) {
    return true;
  }
  else {
    return false;
  }
});
```


# Recipes

##### [Howto] ...

