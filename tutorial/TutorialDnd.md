*About Fancytree drag-and-drop extension.*

### This Page is Work In Progress!

**TODO**

  * Link to demo page
  * Link to API-Doc
    <http://www.wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeEvents>
  * Mention `event.originalEvent` to check if event was triggeed by a user click
  * return `false` to prevent default handling
  * Return values other than `true` or `false` must be passed in the `data.result` property:


### 
    ```js
    $("#tree").fancytree({
	  ...
      extensions: ["dnd"],
      dnd: {
        preventVoidMoves: true, // Prevent dropping nodes 'before self', etc.
        preventRecursiveMoves: true, // Prevent dropping nodes on own descendants
        autoExpandMS: 400,
        dragStart: function(node, data) {
          // check if Shift was pressed:
//        if( data.originalEvent.shiftKey ) ...          
          return true;
        },
        dragEnter: function(node, data) {
          // Prevent dropping a parent below another parent (only sort
          // nodes under the same parent)
//        if(node.parent !== data.otherNode.parent){
//              return false;
//        }

          // Don't allow dropping *over* a node (would create a child):
//        return ["before", "after"];

          return true;
        },
        dragDrop: function(node, data) {
          if( !data.otherNode ){
            // It's a non-tree draggable
            alert("dropped " + $(data.draggable.element).text());
            return;
          }
          data.otherNode.moveTo(node, data.hitMode);
        }
      }
	  ...
	});
``` 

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
    dragEnter: function(node, data) {
       return true;
    },
    dragDrop: function(node, data) {
      if( !data.otherNode ){
        // It's a non-tree draggable
        alert("dropped " + $(data.draggable.element).text());
        return;
      }
      data.otherNode.moveTo(node, data.hitMode);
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
    dragStart: function(node, data) {
      return true;
    },
                ...
  }
});
```

  