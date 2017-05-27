*An introduction to Fancytree.*

### Main Features

  * Lazy loading and efficient and performant handling of large data sets
  * Keyboard navigation
  * WAI-ARIA compliant
  * Table view support (aka tree grid)
  * (Hierarchical) selection and checkboxes
  * Drag and drop (html5 or jQuery UI based)
  * Inline editing
  * Searching and filtering
  * Persistence of expansion, selection, and active state
  * Themable (comes with WinXP, Win7, Win8, OS X Lion, and Glyph samples)
  * The tree behaves like a single form control, i.e. it is 'tabbable' 
    ([example](http://wwwendt.de/tech/fancytree/demo/sample-form.html))
  * Rich object oriented API
  * Extensible modular design
  * and more... see [[the list of available extensions|ExtensionIndex]]


### Try the Demos

Have a look at the [Example Browser](http://wwwendt.de/tech/fancytree/demo/)
to play with live demos.
Click the `View source` link at the bottom of every page to see what's
going on.


### Getting Started

Requirements:

  * jQuery 1.8.6+ (3.x recommended)
  * The distribution contains jquery.fancytree-all-deps.min.js, which already 
    includes the minimal required subset of jQuery UI dependencies.
    So the only external depency is jQuery.<br>
    Optionally, if your project is already including jQuery UI anyway, use 
    jquery.fancytree-all.min.js instead.<br>
    If a [custom download](https://jqueryui.com/download/) is used, 
    at least the follwing components should be selected:<br>
    'UI Core',<br>
    'Effects': 'Effects Core', 'Blind Effect'<br>
    The `ext-dnd` extension also requires 'Interactions': 'Draggable', 'Droppable',
    however the `ext-dnd5` extension does not have this dependencies.


There are several ways to get the latest Fancytree release:

  1. If you use [bower](http://bower.io/), a simple <kbd>$ bower install fancytree</kbd> will
     download the latest stable release.
  1. If you use [npm Registry](https://www.npmjs.org/package/jquery.fancytree), 
     a simple <kbd>$ npm install jquery.fancytree</kbd> will download the latest 
     stable release.
  1. Include a CDN link to [jsdelivr](http://www.jsdelivr.com/#!jquery.fancytree), 
     [cdnjs](https://cdnjs.com/libraries/jquery.fancytree), or
     [UNPKG](https://unpkg.com/jquery.fancytree@latest/dist/)
     on your page.
  1. With a little configuration, Fancytree can also be 
     [included using AMD / require.js](https://github.com/mar10/fancytree/issues/603#issuecomment-279638693)
     .<br>
     It is recommended to use `jquery.fancytree-all-deps.min.js`, so the distinct
     jQuery UI dependencies don't need to be listed as external requirement.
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
   │                                         would use for production IF you want
   │                                         to include jQuery UI separately.
   │                                         (maybe removing unwanted extensions)
   ├─ jquery.fancytree-all-deps.min.js     This library additionally includes the
   │                                         required parts of jQuery UI.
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
  <script src="//code.jquery.com/jquery-3.2.1.min.js"></script>
  <script src="//code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>
  <!-- Include Fancytree skin and library -->
  <link href="fancytree/skin-win8/ui.fancytree.min.css" rel="stylesheet">
  <script src="fancytree/jquery.fancytree-all.min.js"></script>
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
[online demo](http://wwwendt.de/tech/fancytree/demo/sample-source.html).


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


### Dynamic Options

Some node options can be defined in a flexible way using a dynamic pattern.

Consider for example the `checkbox` option, which may be true, false, or
"radio". If ommitted, it will default to false.
Globally enabling checkboxes for all nodes can be configured like so:

```js
  $("#tree").fancytree({
    checkbox: true,
    source: {url: "/mySource"},
    ...
```

This global setting may be overridden per node by the concrete source data, 
if a property of the same name is present:

```json
[{"title": "Node 1"},
 {"title": "Node 2", "checkbox": false},
 {"title": "Node 3", "checkbox": "radio"}
 ]
```

If the global setting is a callback, it will be called for every node, thus
allowing to dynamically define option values:

```js
  $("#tree").fancytree({
    checkbox: function(event, data) {
      return data.node.isFolder() ? false : true;
    },
    tooltip: function(event, data) {
      return data.node.title + " (" + data.node.key + ")";
    },
    ...
```

Currently the following options are evaluated as dynamic options:
`checkbox`, `icon`, `tooltip`, `unselectable`, `unselectableIgnore`,
`unselectableStatus`.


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
  $("#tree").on("fancytreebeforeselect", function(event, data){
    if( data.node.isFolder() ){
      return false;
    }
  });
```


For more information see also [[TutorialEvents]],
the [online demo](http://wwwendt.de/tech/fancytree/demo/sample-events.html),
the complete
[list of available events](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeEvents),
and a
[description of the 'data' object](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#EventData).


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

Fancytree supports three modes:
  1. `selectMode: 1`: single selection<br>
     Only one node is selected at any time.
  2. `selectMode: 2`: multiple selection (default)<br>
     Every node may be selected independently.
  3. `selectMode: 3`: hierarchical selection<br>
     (De)selecting a node will propagate to all descendants. Mixed states will be
     displayed as *partially selected* using a tri-state checkbox.

While the *selected* state of a node is indepependant of a checkbox icon, we would
typically enable checkboxes for the tree using the `checkbox: true` option.
(The special value `"radio"` turns checkoxes into radio buttons.)

Propagation in select mode 3 can be controlled using `unselectable`, `unselectableStatus`,
and `unselectableIgnore` options.<br>
The node option `radiogroup` enables single-select for its child nodes.

See the [online demo](http://wwwendt.de/tech/fancytree/demo/sample-select.html) and
[details](https://github.com/mar10/fancytree/wiki/SpecSelect).


### Theming

Some skins are part of the distribution (Win-XP, Windows 7, Windows 8, OS X Lion, ...).
Use the <kbd>Skin</kbd> combobox on the
[online demo](http://wwwendt.de/tech/fancytree/demo/sample-default.html),
to try them out.

Some more info [[here|TutorialTheming]].


### Extensions

Fancytree is extensible using _extensions_.
The standard distribution already contains some extra functionality in this way, 
such as table-support, inline editing, filtering, etc.

Read more about

* [[List of existing Fancytree extensions|ExtensionIndex]]
* [[Using Fancytree extensions|TutorialExtensions]]
* [[Writing your own Fancytree extensions|ExtensionWriting]]
