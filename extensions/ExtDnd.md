*About Fancytree drag-and-drop extension.*

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-dnd.html)


Add Drag-and-Drop support:

  * Drag nodes inside one tree, i.e. re-order.
  * Drag nodes between trees.
  * Drop standard [jQuery UI draggables](http://jqueryui.com/draggable/) on tree nodes.
  * Drop tree nodes on standard [jQuery UI droppables](http://jqueryui.com/droppable/).


### Example

```js
$("#tree").fancytree({
  extensions: ["dnd"],
  
  // .. other options...
  
  dnd: {
    preventVoidMoves: true, // Prevent dropping nodes 'before self', etc.
    preventRecursiveMoves: true, // Prevent dropping nodes on own descendants
    autoExpandMS: 400,
    dragStart: function(node, data) {
      // This function MUST be defined to enable dragging for the tree.
      // Return false to cancel dragging of node.
//    if( data.originalEvent.shiftKey ) ...          
      return true;
    },
    dragEnter: function(node, data) {
      /* data.otherNode may be null for non-fancytree droppables.
       * Return false to disallow dropping on node. In this case
       * dragOver and dragLeave are not called.
       * Return 'over', 'before, or 'after' to force a hitMode.
       * Return ['before', 'after'] to restrict available hitModes.
       * Any other return value will calc the hitMode from the cursor position.
       */
/*
        // Prevent dropping a parent below another parent (only sort
        // nodes under the same parent)
        if(node.parent !== data.otherNode.parent){
          return false;
        }
        // Don't allow dropping *over* a node (would create a child)
        return ["before", "after"];
*/
       return true;
    },
    dragDrop: function(node, data) {
      /** This function MUST be defined to enable dropping of items on
       *  the tree.
       */
      data.otherNode.moveTo(node, data.hitMode);
    }
  }
});
```

All API function are passed a `data` object:
```js
{
    node: ...,
    tree: ...,
    options: ...,
    originalEvent: ...,
    otherNode: ..., 
    ui: ..., 
    hitMode: ..., 
    draggable: ...,
}
```


# Recipes

#### [Howto] Allow Scrolling inside the tree container while dragging

The Fancytree dnd extension enables the standard [jQuery Draggable](http://api.jqueryui.com/draggable/#option-scroll) options for auto scrolling:
```js
scroll: true,
scrollSpeed: 7,
scrollSensitivity: 10,
```

but depending on the the surrounding markup, it may also be necessary to add some CSS to mark the Fancytree container as 'position: relative':

```css
#tree .fancytree-container {
    position: relative;
}
```


#### [Howto] Drop on a lazy node

Dropping a node onto a lazy folder may not work as expected: The item that is 
dragged will appear in that folder but it stops the node from performing the 
ajax request.  
This is 'works as designed': lazy folders only generate an ajax reques, if
the `children` property is null or undefined in order to prevent lazy-loading a 
second time.  

We could however expand the node *before* adding the drop-node.  
Note that we use `.alwyays()` instead of `.done()`, which is also triggered when 
the target node has no children:
```js
dragDrop: function(node, data) {
  node.setExpanded(true).always(function(){
    // Wait until expand finished, then add the additional child
    data.otherNode.moveTo(node, data.hitMode);
  });
}
```

#### [Howto] Accept standard jQuery UI draggables as drop source

```html
<p class="draggable">
  Draggable.
</p>
```

Connect the draggable to the tree:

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


#### [Howto] Accept Fancytree nodes as source for a standard droppable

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