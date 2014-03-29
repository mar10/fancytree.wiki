*A Fancytree Tutorial.*

### Try the Demos

Have a look at the [Example Browser](http://wwwendt.de/tech/fancytree/demo/) to play with 
live demos.  
Click the `View source` link at the bottom of every page to see what's 
going on.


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

Required minimum versions for jQuery are jQuery 1.5+ (1.6+ recommended) and 
jQuery UI 1.8.6+

See [[HowtoContribute]] for details on how to install Fancytree for debugging and 
contributing.


### Understand the Core Concepts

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
  checkbox: true,
  [...]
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
[online sample](http://wwwendt.de/tech/fancytree/demo/sample-source.html).


### Event Handling

Functionality can be added (and modified) by defining event handlers (i.e. 
callback functions).

Every event handler is passed a `data` argument, that contains information about 
the event target.

```js
  $("#tree").fancytree({
    ...
    activate: function(event, data){
      // A node was activated: display its title:
      var node = data.node;
      $("#echoActive").text(node.title)
    },
    beforeSelect: function(event, data){
      // A node is about to be selected: prevent this, for folder-nodes:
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
the complete 
[list of available events](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeEvents),
and a 
[description of the 'data' object](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#EventData).


### Lazy Loading

Fancytree supports loading nodes *on demand*, i.e. only load data when a node is
expanded for the first time.
  
In order to enable this, we can mark nodes as `lazy`. 
```js
  $("#tree").fancytree({
    source: [...], // the initial tree data should contain some nodes marked as 'lazy'
    lazyLoad: function(event, data) {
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
the data model:
```js
  var tree = $("#tree").fancytree("getTree"),
      activeNode = tree.getActiveNode();
    
  // Sort children of active node:
  activeNode.sortChildren();
  // Expand all tree nodes
  tree.visit(function(node){
    node.setExpanded(true);
  });
  // Append a new child node
  activeNode.addChildren({
    title: "Document using a custom icon",
    icon: "customdoc1.gif"
  });
```

For more information see [[TutorialApi]].


### Selection and Checkboxes

See the [online sample](http://wwwendt.de/tech/fancytree/demo/sample-select.html), 


### Theming

Some skins are part of the distribution (Win-XP, Windows 7, Windows 8, OS X Lion, ...).  
Use the <kbd>Skin</kbd> combobox on the 
[online sample](http://wwwendt.de/tech/fancytree/demo/sample-default.html), 
to try them out.


### Extensions

Fancytree is extensible using [extensions](https://github.com/mar10/fancytree/wiki/TutorialExtensions).  
The standard distribution already contains some extra functionality:


##### Column View Extension

Render tree like a Mac Finder column view.

  * Status: pre-alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-columnview.html)


##### Clones Extension

Introduces `node.refKey`, which may occur multiple times in one tree (as opposed 
to `key`, which must be unique).  
New methods `node.isClone()`, `node.getCloneList()` and `tree.getNodesByRef()`.

  * Status: experimental
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-clones.html)


##### Drag'n'Drop Extension

Add Drag-and-Drop support.

  * Status: beta
  * [Example](http://wwwendt.de/tech/fancytree/demo/sample-ext-dnd.html)
  * Details: [[ExtDnd]]


##### Edit Extension

Inline editing for node titles.

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html)
  * Details: [[ExtEdit]]


##### Filter Extension

Dimm or hide unmatched nodes.

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html)
  * Details: [[ExtFilter]]


##### Glyph Extension

Add classes to the node's `<span>` tags, so scalable vector icons like 
[Bootstrap Glyphicons](http://getbootstrap.com/components/) 
ot [Font Awesome](http://fortawesome.github.io/Font-Awesome/) 
can be used.

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-bootstrap.html)


##### Gridnav Extension

Add keyboard navigation to ext-table to support embedded `<input>` or `<select>`
controls.

  * Status: preliminary - may be eventually integrated into ext-table
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-multi-ext.html)
  * Details: [[ExtTable]]


##### Menu Extension

Attach context menu to nodes.

  * Status: deprecated
    This extension may be removed from the distribution in the future.  
    Consider using a standard menu plugin and bind it to the nodes instead.  
    For example: https://github.com/mar10/jquery-ui-contextmenu
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-menu.html)


##### Persistance Extension

Store ans restore tree status in cookies (active node, selection, expansion).

  * Status: beta
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-persist.html)
  * Details: [[ExtPersist]]


##### Table Tree Extension

Render tree as a table (aka. Tree Grid).

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-table.html)
  * Details: [[ExtTable]]


##### ThemeRoller Extension

Allow theming using [jQuery UI ThemeRoller](http://jqueryui.com/themeroller/)

  * Status: alpha
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-themeroller.html)
  * Details: [[ExtThemeroller]]
