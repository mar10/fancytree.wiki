*An introduction to Fancytree.*

### Main Features

  * Lazy loading and very efficient and performant handling of large data sets
  * Keyboard navigation
  * (Hierarchical) selection and checkboxes
  * Table view (gridview)
  * Drag and drop
  * Persistence of expansion, selection and active state
  * Inline editing
  * Themable (comes with WinXP, Win7, Win8, OS X Lion, and Glyph samples)
  * The tree behaves like a single form control, i.e. it is 'tabbable' 
    ([example](http://wwwendt.de/tech/fancytree/demo/sample-form.html))
  * Rich object oriented API
  * Extensible modular design
  * and more ...


### Try the Demos

Have a look at the [Example Browser](http://wwwendt.de/tech/fancytree/demo/)
to play with live demos.
Click the `View source` link at the bottom of every page to see what's
going on.


### Getting Started

Requirements:

  * jQuery 1.7+ (1.11+ recommended)
  * jQuery UI 1.8.6+ (1.11+ recommended)<br>
    If a [custom download](https://jqueryui.com/download/) is used, 
    at least the follwing components should be included:<br>
    'UI Core',<br>
    'Effects': 'Effects Core', 'Blind Effect'<br>
    The dnd extension also requires 'Interactions': 'Draggable', 'Droppable'


There are several ways to get the latest Fancytree release:

  1. If you use [bower](http://bower.io/), a simple <kbd>$ bower install fancytree</kbd> will
     download the latest stable release.
  1. If you use [npm Registry](https://www.npmjs.org/package/jquery.fancytree), 
     a simple <kbd>$ npm install jquery.fancytree</kbd> will download the latest 
     stable release.
  1. Include a CDN link to [jsdelivr](http://www.jsdelivr.com/#!jquery.fancytree) 
     or [cdnjs](https://cdnjs.com/libraries/jquery.fancytree) on your page.
  1. Open a release from the [release list](https://github.com/mar10/fancytree/releases)
     and download the complete source tree with documentation, tests, etc. by clicking
     <kbd>Source code (zip)</kbd>.
     You will find the production library and CSS files in the `dist/` folder.
  1. You can also  click <kbd>[Download ZIP](https://github.com/mar10/fancytree/archive/master.zip)</kbd>
     at the [project page](https://github.com/mar10/fancytree/)
     to get the latest development snapshot.
     Note that the `dist/` folder still contains the latest *released* version.
     You have to run `npm install` and `grunt build` to create current minified
     files in the `build/` folder (see [[here|HowtoContribute]] for details).

Currently we deliver
```
fancytree/
├─ demo/                                 Example browser
├─ src/                                  Current development code ('nightly build')
├─ test/                                 Unit tests and triage
└─ dist/                                 Latest released version:
   ├─ jquery.fancytree.js                  Core library (no extensions)
   ├─ jquery.fancytree.min.js              Same as above, minified
   ├─ jquery.fancytree-all.js              Library with most extensions (uncompressed)
   ├─ jquery.fancytree-all.min.js          Library with most extensions, minified 
   │                                         and with AMD support. This is what you 
   │                                         would use for production 
   │                                         (maybe removing unwanted extensions)
   ├─ skin-common.less                     Shared CSS, used by stock themes
   ├─ src/                                 This folder contains all single extensions
   ├─ skin-NAME/                           CSS styles for the stock theme NAME
   └─ skin-custom-1/                       Starting point for a custom theme
```

See [[HowtoContribute]] for details on how to install Fancytree for debugging and
contributing.


### Understand the Core Concepts

This is *not* required for standard use cases, but you might want to come back
to read about the [[Main Concepts|Concepts]] later on.


### Embed Fancytree on Your Web Page

The most simple way to create a tree is like that:

```html
<head>
  [...]
  <!-- Include jQuery and jQuery UI -->
  <script src="//code.jquery.com/jquery-1.12.0.min.js" type="text/javascript"></script>
  <script src="//code.jquery.com/ui/1.11.4/jquery-ui.min.js" type="text/javascript"></script>
  <!-- Include Fancytree skin and library -->
  <link href="fancytree/skin-win8/ui.fancytree.min.css" rel="stylesheet" type="text/css">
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

There are several ways to define the actual node structure:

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
    // Initial node data that sets 'lazy' flag on some leaf nodes
    source: [
      {title: "Child 1", key: "1", lazy: true},
      {title: "Folder 2", key: "2", folder: true, lazy: true}
    ],
    lazyLoad: function(event, data) {
      var node = data.node;
      // Issue an ajax request to load child nodes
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

Some more info [[here|TutorialTheming]].


### Extensions

Fancytree is extensible using [extensions](https://github.com/mar10/fancytree/wiki/TutorialExtensions).
The standard distribution already contains some extra functionality:

1. **Childcounter Extension**<br>
  Add counter badge to parent nodes.<br>
  **Status**: *beta*,
  **Details**: *n.a.*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-childcounter.html),<br>
  **Deployment**: *jquery.fancytree.childcounter.js and part of jquery.fancytree-all.js*<br>
  (This is mainly provided as a demo. see also the [annotated source of the 'childcounter' extension](http://wwwendt.de/tech/fancytree/doc/annotated-src/jquery.fancytree.childcounter.html) 
  for an introduction to writing extension modules.)
  
1. **Clones Extension**<br>
  *Introduces `node.refKey`, which may occur multiple times in one tree (as 
  opposed to `key`, which must be unique).
  New methods `node.isClone()`, `node.getCloneList()` and `tree.getNodesByRef()`.*<br>
  **Status**: *beta*,
  **Details**: [[ExtClones]],
  **Status**: *beta*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-clones.html),<br>
  **Deployment**: *jquery.fancytree.clones.js and part of jquery.fancytree-all.js*

1. **Column View Extension**<br>
  *Render tree like a Mac Finder column view.*<br>
  **Status**: *experimental, not fit for production*,
  **Details**: *n.a.*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-columnview.html),<br>
  **Deployment**: *jquery.fancytree.columnview.js and part of jquery.fancytree-all.js*

1. **Drag'n'Drop Extension**<br>
  *Add Drag-and-Drop support.*<br>
  **Status**: *beta*,
  **Details**: [[ExtDnd]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-dnd.html),<br>
  **Deployment**: *jquery.fancytree.dnd.js and part of jquery.fancytree-all.js*

1. **Edit Extension**<br>
  *Inline editing for node titles.*<br>
  **Status**: *beta*,
  **Details**: [[ExtEdit]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html),<br>
  **Deployment**: *jquery.fancytree.edit.js and part of jquery.fancytree-all.js*

1. **Filter Extension**<br>
  *Dimm or hide unmatched nodes or sub-trees.*<br>
  **Status**: *beta*,
  **Details**: [[ExtFilter]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html),<br>
  **Deployment**: *jquery.fancytree.filter.js and part of jquery.fancytree-all.js*

1. **Glyph Extension**<br>
  *Add classes to the node's `<span>` tags, so scalable vector icons like
  [Bootstrap Glyphicons](http://getbootstrap.com/components/)
  or [Font Awesome](http://fortawesome.github.io/Font-Awesome/) can be used.*<br>
  **Status**: *alpha*,
  **Details**: *n.a.*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-bootstrap.html),<br>
  **Deployment**: *jquery.fancytree.glyph.js and part of jquery.fancytree-all.js*

1. **Gridnav Extension**<br>
  *Add keyboard navigation to ext-table to support embedded `<input>` or 
  `<select>` controls.*<br>
  **Status**: *alpha*,
  **Details**: [[ExtTable]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-multi-ext.html),<br>
  **Deployment**: *jquery.fancytree.NAME.js and part of jquery.fancytree-all.js*

1. **Menu Extension**<br>
  *Attach context menu to nodes.*<br>
  **Note:** This extension may be removed from the distribution in the future!
  Consider using a standard menu plugin and bind it to the nodes instead.
  For example: https://github.com/mar10/jquery-ui-contextmenu<br>
  **Status**: *deprecated*,
  **Details**: *n.a.*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-menu.html),<br>
  **Deployment**: *jquery.fancytree.menu.js*

1. **Persistence Extension**<br>
  *Store and restore tree status in localStorage or cookies (active node, selection, expansion).*<br>
  **Status**: *beta*,
  **Details**: [[ExtPersist]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-persist.html),<br>
  **Deployment**: *jquery.fancytree.persist.js and part of jquery.fancytree-all.js*

1. **Table Tree Extension**<br>
  *Render tree as a table (aka. Tree Grid).*<br>
  **Status**: *beta*,
  **Details**: [[ExtTable]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-table.html),<br>
  **Deployment**: *jquery.fancytree.table.js and part of jquery.fancytree-all.js*

1. **ThemeRoller Extension**<br>
  *Allow theming using [jQuery UI ThemeRoller](http://jqueryui.com/themeroller/)*<br>
  **Status**: *alpha*,
  **Details**: *n.a.*,
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-themeroller.html),<br>
  **Deployment**: *jquery.fancytree.themeroller.js and part of jquery.fancytree-all.js*

1. **Wide Extension**<br>
  *Stretch the selection bar to 100% of the container width.*<br>
  **Status**: *experimental*,
  **Details**: [[ExtWide]],
  **Example**: [online demo](http://wwwendt.de/tech/fancytree/demo/sample-ext-wide.html),<br>
  **Deployment**: *jquery.fancytree.wide.js and part of jquery.fancytree-all.js*
