*Fancytree HOWTO (cookbook for frequent tasks).*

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

#### Append a sibling node after an existing node

```js
var tree = $("#tree").fancytree("getTree"),
	node = tree.getActiveNode(),
	newData = {title: "New Node"},
	newSibling = node.getParent().addChildren(newData, node.getNextSibling());
```


### Drag'n'Drop

#### Accept standard jQuery UI draggables as drop source

```html
<p class="draggable">
	Draggable.
</p>
```

Connect  the draggable to the tree:

```js
$(".draggable").draggable({
	revert: true, //"invalid",
	cursorAt: { top: -5, left: -5 },
	connectToFancytree: true,   // let Fancytree accept drag events
});
```

and handle drop events:

```js
$("#tree").fancytree({
	extensions: ["dnd"],
	...
	dnd: {
		...
		onDragEnter: function(node, sourceNode) {
		   return true;
		},
		onDrop: function(node, sourceNode, hitMode, ui, draggable) {
			if( !sourceNode ){
				// It's a non-tree draggable
				alert("dropped " + $(draggable.element).text());
				return;
			}
			sourceNode.moveTo(node, hitMode);
		}
	}
});
```


#### Accept Fancytree nodes as source for a standard droppable

Assuming the tree has the dnd extension enabled, you can access the original
source node like so:

```html
<p class="droppable">
	Droppable.
</p>
```

```js
$(".droppable").droppable({
	drop: function(event, ui){
		var sourceNode = $(ui.helper).data("ftSourceNode");
		alert("Dropped source node " + sourceNode);
	}
});
```

```js
$("#tree").fancytree({
	extensions: ["dnd"],
	...
	dnd: {
		...
		onDragStart: function(node) {
			return true;
		},
		onDragEnter: function(node, sourceNode) {
			return true;
		},
		onDrop: function(node, sourceNode, hitMode, ui, draggable) {
			if( !sourceNode ){
				// It's a non-tree draggable
				alert("dropped " + $(draggable.element).text());
				return;
			}
			sourceNode.moveTo(node, hitMode);
		}
	}
});

```