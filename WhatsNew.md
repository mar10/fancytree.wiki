*Design goals, new and changed features, compared to Dynatree 1.x.*

### Motivation

While [DynaTree 1.x](http://dynatree.googlecode.com) seems to work well for many 
users, bug-fixing and implementation of new features became increasingly 
difficult without breaking compatibility.

A new project name was chosen, so we can re-think and change the API, attribute 
names, events, default behavior, etc. - without confusing users that see references
to 'DynaTree' on [forums](https://groups.google.com/forum/#!forum/dynatree) or 
[stackoverflow](http://stackoverflow.com/questions/tagged/fancytree).

Still most concepts and implementations are based on DynaTree, so we start off 
with release 2.0.


### New Features

  * More robust on (parallel) asynchronous operations (using deferreds/promises)
  * Better maintainability using an extension-module pattern  
    The final design was inspired by [jsTree](http://www.jstree.com/), which 
    features a pretty cool plugin concept:<br>credits to Ivan Bozhanov!
  * More flexible initialization (unified `source` option)
  * More consistent API, using naming conventions and best practice from jQuery UI widgets.
  * Table tree support ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-table.html))
  * Inline editsupport ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-edit.html))
  * The tree now behaves more like a form control, i.e. it is 'tabbable' ([example](http://wwwendt.de/tech/fancytree/demo/sample-form.html))
  * Filter support ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html))
  * HTML markup changed (not using `<a>` tags anymore)
  * New skins (Windows 7, 8, [OS X] Lion, bootstrap, ...)


##### Other Improvements

  * The tool chain was changed to use [node](http://nodejs.org), [grunt](http://gruntjs.com), and [QUnit](http://qunitjs.com/).
  * Using a [DVCS](http://en.wikipedia.org/wiki/Distributed_revision_control) (i.e. Git) instead of Subversion
  * Moved from Google Code to GitHub.
  * The code uses [strict mode](http://ejohn.org/blog/ecmascript-5-strict-mode-json-and-more/) and passes [JS Hint](http://www.jshint.com).
  * API documentation now based on [JSDoc 3](https://github.com/jsdoc3/jsdoc#readme) ([browse the API docs](http://wwwendt.de/tech/fancytree/doc/jsdoc/index.html)).
  * Test coverage was improved ([run unit tests](http://wwwendt.de/tech/fancytree/test/unit/test-core.html)).
  * Use [LESS](http://lesscss.org) for CSS


##### Dropped features

  * Required minimum versions for jQuery have been lifted to jQuery 1.7+ and 
    jQuery UI 1.8.6+


# Migration from Dynatree 1.x

> Please help to improve this document: send suggestions or edit this Wiki, to 
clarify things.

  * Most attribute names, event names and method signatures have changed.
  ```js
  // Fancytree 2.x            | DynaTree 1.x
  // -------------------------+------------------------------
  // Requirements
  jQuery 1.7+                   jQuery 1.4+  
  jQuery UI 1.8.6+              jQuery UI 1.7+

  // Class names
  Fancytree                     DynaTree
  FancytreeNode                 DynaTreeNode

  // Attributes
  node.expanded                 node.bExpanded 
  node.selected                 node.bSelected
  node.children                 node.childList
  node.key                      node.data.key
  node.title                    node.data.title
  node.extraClasses             node.data.addClass
  node.lazy                     node.data.isLazy
  node.folder                   node.data.isFolder
  ...
  tree.root                     tree.tnToot
  ...

  // Note: it is reccomended to use access methods instead:
  node.isFolder()
  tree.getRootNode()
  ...

  // Methods
  tree = $("#tree").fancytree("getTree");
                                tree = $("#tree").dynatree("getTree");
 
  node.toggleSelected()         node.toggleSelect() 
  node.setSelected()            node.select()
  node.setActive()              node.activate()
  ...

  // Events
  beforeExpand(event, data)     onQueryExpand(flag, node)
  select(event, data)           onSelect(flag, node)
  ...

  // Options
  source                        initAjax, init
  ...

  // <ul>/<li> initialization
  <li class='expanded'>         <li class='expand'>
  ```
  See the [API Reference](http://www.wwwendt.de/tech/fancytree/doc/jsdoc/).

  * Some functionality is now implemented as extension and has to be enabled
    like this:
  ```js
    $("#tree").fancytree({
      extensions: ["persistence", "dnd"],
      [...]
    });
  ```
  See the [details](https://github.com/mar10/fancytree/wiki/TutorialExtensions).

  * New `source` option  for generalized initialization:
  ```js
    $("#tree").fancytree({
      // source may be Ajax options, a pointer to a <ul> element, a callback, ...
      source: {
        url: "/getTopLevelNodesAsJson"
      },
      lazyLoad: function(event, data){
        // return a source in 'data.result'
        data.result = {
          url: "/getChildrenAsJson",
          data: {key: data.node.key}
        };
      },
      [...]
    });
  ```
  See the [details](https://github.com/mar10/fancytree/wiki/TutorialLoadData).

  * All events have been renamed according to common jQuery widget style.
 Event arguments have been unified to `data`.
 ```js
    activate: function(event, data) {
        var node = data.node;
        alert("activated #" + node.key);
    },
    beforeSelect: function(event, data) {
        logEvent(event, data, "current state=" + data.node.isSelected());
        // return false to prevent default behavior (i.e. selecting or deselecting)
        if( data.node.isFolder() ){
            return false;
        }
    },
    select: function(event, data) {
        logEvent(event, data, "current state=" + data.node.isSelected());
        var s = data.tree.getSelectedNodes().join(", ");
        $("#echoSelected").text(s);
    },
 ```
  See the [details](https://github.com/mar10/fancytree/wiki/TutorialEvents).

  * Most asynchronous methods now return [`$.promise`](http://api.jquery.com/deferred.promise/) so handling deferred responses is easy:
    ```js
    node.setExpanded().done(function(){
        alert("expand animation has finished");
    });
    ```

  * The generated markup has changed (structure and class names).  
    Check your custom CSS.

<table>
<thead>
  <tr><th colspan=2> More Examples </th></tr>
  <tr><th>Fancytree 2.x</th><th>DynaTree 1.x</th></tr>
</thead>
<tbody>
<tr>
  <td><pre>node.setActive(true, {noEvents: true})</pre></td>
  <td><pre> node.activateSilently(); </pre></td>
</tr>

<tr><td><pre>
  $("#tree").fancytree("disable");
</pre></td> <td><pre>
  tree.disable();
</pre></td></tr>

<tr><td><pre>
  tree.reload().done(function(){
    // Root node was reloaded
  }).fail(function(){
    // Reload failed
  });
</pre></td> <td><pre>
  tree.reload(function(status){
    // Root node was reloaded
  });
</pre></td></tr>

<tr><td><pre>
  node.addChildren({
    title: "n.a.", 
    hideCheckbox: true, 
    icon: false, 
    selected: true, 
    nodeStatus: "empty", 
    key: "_empty" 
  });
</pre></td> <td><pre>
  rootNode.addChild({
    title: "n.a.", 
    hideCheckbox: true, 
    icon: false, 
    select: true, 
    nodeStatus: "empty", 
    key: "_empty" 
  });
</pre></td></tr>

<tr><td><pre>
$("#tree").fancytree({
  extensions: ["clones", "edit"],
  autoCollapse: true,
    // Pass an array of nodes (and child nodes)
    source: [
      {title: "Node 1", folder: true, lazy: true, 
        treeMode: "variant", 
        keyType:"root", key: "_famtree_", 
        refKey: "_famtree_", 
        extraClasses: "scioFamilyTree" },
      {title: "Node 2", folder: true, lazy: true, 
        treeMode: "struct", 
        keyType: "root", key: "_structtree_", 
        refKey: "_structtree_", 
        extraClasses: "scioStructureTree" }
  ],
  init: function(event, data){
  },
  beforeActivate: function(event, data) {
  },
  click: function(event, data) {
  },
  activate: function(event, data) {
    var node = data.node,
        isUserEvent = event.originalEvent 
                && event.originalEvent.type === "click";
    if( !node.data.isFolder ){
              node.setExpanded(true);
    }
  },
  deactivate: function(event, data) {
  },
  expand: function(event, data) {
  },
  lazyLoad: function(event, data){
      var node = data.node;
          data.result = $.getJSON("tree/getChildren", {
            mode: node.data.treeMode,
            keyType: node.data.keyType,
            key: node.refKey
          });
  },
  render: function(event, data) {
    var node = data.node;
  },
});
</pre></td> <td><pre>
$("#tree").dynatree({
  fx: { height: "toggle", duration: 200 },
  autoCollapse: true,
  noLink: true,
    // Pass an array of nodes (and child nodes)
    children: [
      {title: "Node 1", isFolder: true, isLazy: true, mode: "variants", 
        keyType:"root", key: "_famtree_", addClass: "scioFamilyTree" },
      {title: "Node 2", isFolder: true, isLazy: true, mode: "struct", 
        keyType: "root", key: "_structtree_", addClass: "scioStructureTree" }
    ],
    onQueryActivate: function(dtnode) {
      return broadcastEvent("queryModelDeactivate") !== false;
    },
    onClick: function(dtnode, event) {
    },
    onActivate: function(dtnode) {
    },
    onDeactivate: function(dtnode) {
    },
    onExpand: function(flag, dtnode) {
    },
    onLazyRead: function(dtnode){
      dtnode.appendAjax({
        url: "tree/getChildren",
          data: {mode: dtnode.data.mode,
            keyType: dtnode.data.keyType,
            key: dtnode.data.key
          }
      });
    },
    onRender: function(node, span) {
    },
});
</pre></td></tr>

</tbody>
</table>
