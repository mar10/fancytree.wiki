*Design goals, new and changed features, compared to Dynatree 1.x.*

# NOTE: this document is work in progress

## Motivation to spawn Fancytree 

While [DynaTree 1.x](http://dynatree.googlecode.com) seems to work well for many users, bug-fixing 
and implementation of new features becomes increasingly difficult without breaking compatibility.

A new project name was chosen, so we can re-think and change the API, attribute 
names, events, default behavior, etc. - without confusing users that see references
to 'DynaTree' on mailing lists, or stackoverflow.

Still most concepts and implementations are based on DynaTree, so we start off 
with release 2.0.


# What's New (compared to Dynatree)
## New features

*Note:* Not all of this is yet finished.

  * More robust on (parallel) asynchronous operations (using deferreds/promises)
  * Better maintainability using an extension-module pattern<br>The final design was inspired by [jsTree](http://www.jstree.com/), which features a pretty cool plugin concept:<br>credits to Ivan Bozhanov!
  * More flexible initialization (unified `source` option)
  * More consistent API, using naming conventions and best practice from jQuery UI widgets.
  * Table tree support ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-table.html))
  * Mac-style [column view] support ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-columnview.html))
  * The tree now behaves more like a form control, i.e. it is 'tabbable' ([example](http://wwwendt.de/tech/fancytree/demo/sample-form.html))
  * Filter support ([example](http://wwwendt.de/tech/fancytree/demo/sample-ext-filter.html))
  * [WAI-ARIA](http://www.w3.org/WAI/intro/aria.php) support
  * HTML markup changed (not using `<a>` tags)
  * New skins (Windows 7, 8, [OS X] Lion)


## Other improvements

  * The tool chain was changed to use [node](http://nodejs.org), [grunt](http://gruntjs.com), and [QUnit](http://qunitjs.com/).
  * Using a [DVCS](http://en.wikipedia.org/wiki/Distributed_revision_control) (i.e. Git) instead of Subversion
  * Moved from Google Code to GitHub.
  * The code uses [strict mode](http://ejohn.org/blog/ecmascript-5-strict-mode-json-and-more/) and passes [JS Hint](http://www.jshint.com).
  * API documentation now based on [JSDoc 3](https://github.com/jsdoc3/jsdoc#readme) ([browse the API docs](http://wwwendt.de/tech/fancytree/doc/jsdoc/index.html)).
  * Test coverage was improved ([run unit tests](http://wwwendt.de/tech/fancytree/test/unit/test-core.html)).
  * smaller?
  * faster?


## Dropped features

  * Required minimum versions for jQuery have been lifted to jQuery 1.5+ (1.6+ recommended) and jQuery UI 1.8.6+
  * `onDeactivate` event was removed (use `activate` and check `data.node.isActive()` instead).


# Migration from Dynatree 1.x


  * Most attribute names, event names and method signatures have changed.
```js
// Fancytree              vs DynaTree
// Attributes
node.expanded             <= was node.bExpanded 

// Methods
node.toggleSelected()     <= was node.toggleSelect() 
node.setSelected()        <= node.select()

// Events
queryexpand(event, data)  <= onQueryExpand(flag, node)
select(event, data)       <= onSelect(flag, node)

// Options
source                    <= initAjax, init
```

  * Some functionality is enabled as extension:
  ```js
    $("#tree").fancytree({
      extensions: ["persistence", "dnd"],
      [...]
    });
  ```
  * New `source` option  for generalized initialization:
  ```js
    $("#tree").fancytree({
      // source may be Ajax options, a pointer to a <ul> element, a callback, ...
      source: {
        url: "/getTopLevelNodesAsJson"
      },
      lazyload: function(e, data){
        // return a source in 'data.result'
        data.result = {
          url: "/getChildrenAsJson",
          data: {key: data.node.key}
        };
      },
      [...]
    });
  ```
  * All events have been renamed according to common jQuery widget style.
 Event arguments have been unified to `data`.
 ```js
    activate: function(event, data) {
        var node = data.node;
        alert("activated #" + node.key);
    },
    queryselect: function(event, data) {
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
  * The generated markup has changed (structure and class names).
  * Most asynchronous methods now return [`$.promise`](http://api.jquery.com/deferred.promise/) so handling deferred responses is easy:
    ```js
    node.setExpanded().done(function(){
        alert("expand animation has finished");
    });
    ```

# Fancytree 2 Migration

Requirements
  DynaTree 1:
    jQuery 1.4+
    jQuery UI 1.7+ (?)
  Fancytree 2:
    jQuery 1.5+ (1.6+ recommended)
    jQuery UI 1.8.6+

node.data removed:
  DynaTree 1:
    node.bExpanded = true  // current status
    node.bSelected = true 
    node.data.expand = false  // status read from initialization source
  Fancytree 2:
    node.expanded = true  // current status


Class names for initialization are now unified with node property names:
  DynaTree 1:
    <li class='expand'>
  Fancytree 2:
    <li class='expanded'>


Node data
---------
Most properties of FancytreeNode are renamed moved from the data object to top
level. 
  DynaTree 1:                 Fancytree 2:

  node.childList              node.children
  node.hasSubSel              node.partsel
  node.bExpanded              node.expanded
  node.bSelected              node.selected
  node.data.key               node.key
  node.data.isFolder          node.folder
  node.data.isLazy            node.lazy
  node.data.addClass          node.extraClasses
  node.data.unselectable      ?
  node.data.activate          (initDict.active is used to set tree.activeNode)
  node.data.focus             -
  node.data.expand            -
  node.data.select            -
  node.data.href              node.href
  node.data.target            ?
  node.data.tooltip           node.tooltip
  node.data.hideCheckbox      ?
  node.data.isStatusNode      ?
  node.data.icon              ?

  tree.tnFocus                 ? (focus is dirctly set via events)
  tree.activeNode              tree.activeNode
  tree.tnRoot                  tree.root


### Events
All events have been renamed according to common jQuery widget style.
Event arguments have been unified to `data`.

Events cannot return values (except for `false` to prevent default handling).
The return value must be assigned to `data.result` instead.

TODO: `this` == FancytreeNode?

Events with flags have changed (applies to (onSelect, onQuerySelect, ...)

  DynaTree 1:

      onQueryExpand: function(flag, node){
        if(flag === true && node.data.isFolder) 
          return false;
      },
      onSelect: function(flag, node){
        if(flag){
          node.activate();
        }
      }

  Fancytree 2:

      queryexpand: function(data){
        if(data.node.expanded === false && data.node.folder) 
          return false;
      },
      select: function(ctx){
        if(ctx.node.selected){
          ctx.node.activate();
        }
      }


Lazy loading handling has changed:

  DynaTree 1:

    $("#tree").fancytree({
      initAjax: {
        url: "/getTopLevelNodesAsJson"
      },
      onLazyRead: function(node){
        node.appendAjax({
          url: "/getChildrenAsJson",
          data: {key: node.data.key}
        });
      },

  Fancytree 2:

    $("#tree").fancytree({
      source: {
        url: "/getTopLevelNodesAsJson"
      },
      lazyload: function(e, data){
        data.result = {
          url: "/getChildrenAsJson",
          data: {key: data.node.key}
        };
      },


### Misc.
- DynaTree was renamed to Fancytree (also DynaTreeNode was renamed to FancytreeNode).
- node.icon is no longer supported
- onDeactivate was removed (use activate and check ctx.node.active instead).
- DND no longer requires to implement onDragStart / onDrop (dnd is enabled if the extension is used)
- node.getEventTargetType(event)
  -> $.ui.fancytree.getEventTargetType(event)
- node.toggleSelect() --> node.toggleSelected()
  node.select() --> node.setSelected()
- class fancytree-radio must be set for the container (not node)
- $("#tree2").fancytree("getRoot") --> $("#tree2").fancytree("getRoot")


### New features
- Extensions
- Deferreds
- preload
- 


### CSS
- fancytree-connector has been removed


### Removed features
- clickFolderMode was
