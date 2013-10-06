*Introdction to using Fancytree.*

### This Page is Work In Progress!

### Getting Started

Releases are [available for download](https://github.com/mar10/fancytree/releases):

  1. (recommended) Open a release from the [release list](https://github.com/mar10/fancytree/releases) 
     and download the production files by clicking the <kbd>jquery.fancytree-2.0.0-1.zip</kbd>
     button (or similar).
  2. You can also download the complete source tree with documentation, tests, etc. by clicking
     <kbd>Source code (zip)</kbd>.  
     You will find the library and CSS files in the `src` folder.  
     The source tree currently does *not* contain a `dist` folder with the production
     files. You have to run `npm install` and `grunt build` to build them.
  3. You can also  click <kbd>Download ZIP</kbd> at the [project page](https://github.com/mar10/fancytree/) 
     to get the latest development snapshot.

See [[HowtoContribute]] for details on how to install Fancytree for debugging and 
contributing.


### Understand the Core Concpets

This is *not* required for standard use cases, but you might want to come back 
to read about the main [[Concepts]] later on.


### Embed Fancytree on Your Web Page

The most simple way to create a tree is like that:

```html
<head>
  [...]
  <!-- Include jQuery and jQuery UI -->
  [...]
  <!-- Include Fancytree skin and library -->
  <link href="fancytree/skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="fancytree/jquery.fancytree-all.min.js" type="text/javascript"></script>
  <!-- Initialize the tree when page is loaded -->
  <script type="text/javascript">
    $(function(){
      // Create the tree inside the <div id="tree"> element.
      $("#tree").fancytree({ ... });
    });
  </script>
</head>
<body>
  [...]
  <!-- Define where the tree should appear -->
  <div id="tree">...</div>
  [...]
</body>
</html>	
```


### Configure Options

Additional options are passed to Fancytree during initialization:

```js
$("#tree").fancytree({
  source: {
    url: "ajax-tree-plain.json"
  },
  checkbox: true
});
```
Options can also be set *after* initialization using this syntax:
```js
$("#tree").fancytree("option", "checkbox", true);
```

For more information see also the complete 
[list of available options](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions) 
and the [Option Configurator](http://wwwendt.de/tech/fancytree/demo/sample-configurator.html).


### Define the Tree Data

There are several ways to define the actual tree data:

  1. Use the `source` option to pass a data structure, i.e. an array of nested objects:  
    ```js
      source: [
        {title: "Node 1", key: "1"},
        {title: "Folder 2", key: "2", folder: true, children: [
          {title: "Node 2.1", key: "3"},
          {title: "Node 2.2", key: "4"}
        ]}
      ],
      ...
    ```
    See also the [complete list of data properties](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#NodeData).

  2. Use the `source` option to load the data via ajax.  
    ```js
      source: {
        url: "/getTreeData",
		cache: false
      },
      ...
    ```
    The ajax service is expected to return [valid JSON](http://www.json.org/) data:
    ```json
    [{"title": "Node 1", "key": "1"},
     {"title": "Folder 2", "key": "2", "folder": true, "children": [
        {"title": "Node 2.1", "key": "3"},
        {"title": "Node 2.2", "key": "4"}
      ]}
    ]
    ```

  3. Define a `<ul>/<li>` markup structure inside the tree's `<div>` tag. 
    ```js
    $("#tree").fancytree();
    ```
    ```html
    <div id="tree">
      <ul id="treeData" style="display: none;">
        <li id="1">Node 1
        <li id="2" class="folder">Folder 2
          <ul>
            <li id="3">Node 2.1
            <li id="4">Node 2.2
          </ul>
      </ul>
    </div>
      ...
    ```
    
For more information see also [[TutorialLoadData]] and the 
online sample](http://wwwendt.de/tech/fancytree/demo/sample-source.html).


### Event Handling

Functionality can be added (and modified) by defining event handlers (i.e. 
callback functions).

Every event handler is passed a `data` argument, that contains information about 
the event target.

```js
  $("#tree").fancytree({
    ...
    activate: function(event, data){
      // A node was activated: display it's title:
      var node = data.node;
      $("#echoActive").text(node.title)
    },
    beforeSelect: function(event, data){
      // A node is about to be selected: prevent this, for 'folder'-nodes:
      if( data.node.isFolder() ){
		return false;
	  }
    }
  });
```

An alternative way to define event handlers is to bind them later to an 
initialized tree. Note that the event name must be converted to lower case and
prefixed with 'fancytree':
```js
  $("#tree").bind("fancytreebeforeselect", function(event, data){
    ...
  });
```


For more information see also [[TutorialEvents]],
the [online sample](http://wwwendt.de/tech/fancytree/demo/sample-events.html), 
and the complete 
[list of available events](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeEvents).


### Lazy Loading

Fancytree supports loading nodes *on demand*, i.e. only load data when a node is
expanded for the first time.
  
In order to enable this, we can mark nodes as `lazy`. 
```js
  $("#tree").fancytree({
    source: [...], // the initial tree data should contain some nodes marked as 'lazy'
    lazyload: function(event, data) {
      var node = data.node;
      data.result = {
        url: "/getBranchData",
        data: {key: node.key}
      }
    }
  });
```

For more information see [[TutorialLoadData]].


### API Access

Fancytree exposes an extensive, object oriented interface to query and manipulate
the data model.

  * async: use deferreds
  * node.setSelected() will update the markup, but changing properties directly (node.selected = true)
    may require a call to node.render()

For more information see also [[TutorialApi]],
the [online sample](http://wwwendt.de/tech/fancytree/demo/sample-api.html), 
and the reference of available
[Fancytree methods](http://wwwendt.de/tech/fancytree/doc/jsdoc/Fancytree.html)
and [FancytreeNode methods](http://wwwendt.de/tech/fancytree/doc/jsdoc/FancytreeNode.html).

### Selection and Checkboxes

### Theming
  * New skins (Windows 7, [OS X] Lion)

### Other Features

  * The tree now behaves more like a single form control, i.e. it is 'tabbable' ([example](http://wwwendt.de/tech/fancytree/demo/sample-form.html))
  * (experimental) [WAI-ARIA](http://www.w3.org/WAI/intro/aria.php) support

### Extensions

Fancytree is extensible using [extensions](https://github.com/mar10/fancytree/wiki/TutorialExtensions).  
The standard distribution already contains some extra functionality:

#### Awesome

Add classes to the nodes so scalable vector icons like 
[Font Awesome](http://fortawesome.github.io/Font-Awesome/) can be used.

  * Status: pre-alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-awesome.html)


#### Column View

Render tree like a Mac Finder column view.

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-columnview.html)


#### Drag'n'Drop

Add Drag-and-Drop support.

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-dnd.html)

```js
$("#tree").fancytree({
  extensions: ["dnd"],
  
  // .. other options...
  
  dnd: {
    preventVoidMoves: true, // Prevent dropping nodes 'before self', etc.
    preventRecursiveMoves: true, // Prevent dropping nodes on own descendants
    autoExpandMS: 400,
    onDragStart: function(node) {
      // This function MUST be defined to enable dragging for the tree.
      // Return false to cancel dragging of node.
      return true;
    },
    onDragEnter: function(node, sourceNode) {
      /* sourceNode may be null for non-fancytree droppables.
       * Return false to disallow dropping on node. In this case
       * onDragOver and onDragLeave are not called.
       * Return 'over', 'before, or 'after' to force a hitMode.
       * Return ['before', 'after'] to restrict available hitModes.
       * Any other return value will calc the hitMode from the cursor position.
       */
/*
        // Prevent dropping a parent below another parent (only sort
        // nodes under the same parent)
        if(node.parent !== sourceNode.parent){
          return false;
        }
        // Don't allow dropping *over* a node (would create a child)
        return ["before", "after"];
*/
       return true;
    },
    onDrop: function(node, sourceNode, hitMode, ui, draggable) {
      /** This function MUST be defined to enable dropping of items on
       *  the tree.
       */
      sourceNode.moveTo(node, hitMode);
    }
  }
});
```

#### Edit

Inline editing for node titles.

  * Status: pre-alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html)


#### Filter

Dimm or hide unmatched nodes.

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html)


#### Menu

Attach context menu to nodes.

  * Status: deprecated
    This extension may be removed from the distribution in the future.  
    Consider using a standard menu plugin and bind it to the nodes instead.
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-menu.html)


#### Persistance

Store ans restore tree status in cookies (active node, selection, expansion).

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-persist.html)


#### Table Tree

Render tree as a table (aka. Tree Grid).

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-table.html)


#### ThemeRoller

Allow theming using [jQuery UI ThemeRoller](http://jqueryui.com/themeroller/)

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-themeroller.html)


### Requirements

  * Required minimum versions for jQuery are jQuery 1.5+ (1.6+ recommended) and jQuery UI 1.8.6+

### Contribute

Checkout the source from GitHub, then in the project root folder run
```
$npm install
$grunt
```
