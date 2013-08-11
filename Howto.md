## Fancytree HOWTO (cookbook for frequent tasks)

### Initialization

This section contains ...

#### Initialize the tree using a callback
```js
$("#tree").fancytree({
	source: function(event, data) {
		data.result = [
			{title: "node 1", key: "1"},
			{title: "node 2", key: "2", folder: true},
			];
	},
});
```


### Event handling

This section contains ...

#### Retrieve a FancytreeNode in a fancytree event handler
```js
$("#tree").fancytree({
	[...]
	click: function(event, data) {
		var node = data.node,
			tt = $.ui.fancytree.getEventTargetType(event.originalEvent);
	},
});
```

#### Retrieve a FancytreeNode in an arbitrary event handler

```js
$(document).click(function(event, data) {
	var node = $.ui.fancytree.getNode(event),
		tt = $.ui.fancytree.getEventTargetType(event);
});
```
