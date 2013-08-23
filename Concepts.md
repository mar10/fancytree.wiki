*Design goals and main concepts.*

Fancytree is a refactored version of Dynatree. Read [[WhatsNew]] for details 
and migraton hints.

## Main design goals

  * Efficient handling of *big* data structures.
  * Robust, consistent handling of parallel, asynchronous behavior.
  * Refactor to a more MVC-style design, so new features - like rendering as 
    tree-grid becomes easier.
  * Allow to develop extensions as separate modules.
  * Compliance with the current jQuery.UI widget style guide.
  * Good test coverage.

## Main concepts

Typically, jQuery Plugins wrap around an existing HTML element, tweak the 
appearance and add behavior.  
Fancytree (as well as DynaTree) take a different approach here:

We have a tree data structure as the backbone, i.e. a `Fancytree` object that
contains a hierarchical structure of `FancytreeNode`s.

This structure can be initialized by parsing a `<ul>` element, as well as 
sending an Ajax request or supplying a JavaScript data structure or generator 
function.

The tree can be accessed and modified using an extensive API like `tree.findNode()` 
or `node.setExpanded()`.

The HTML markup is only rendered on demand. If a large tree with 10.000
nodes is partly expanded, only those visible nodes will have DOM elements.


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
  * New skins (Windows 7, [OS X] Lion)


## Other improvements

  * The tool chain was changed to use [node](http://nodejs.org), [grunt](http://gruntjs.com), and [QUnit](http://qunitjs.com/).
  * The code uses [strict mode](http://ejohn.org/blog/ecmascript-5-strict-mode-json-and-more/) and passes [JS Hint](http://www.jshint.com).
  * API documentation is based on [JSDoc 3](https://github.com/jsdoc3/jsdoc#readme) ([browse the API docs](http://wwwendt.de/tech/fancytree/doc/jsdoc/index.html)).
  * Test coverage was improved ([run unit tests](http://wwwendt.de/tech/fancytree/test/unit/test-core.html)).
  * Most asynchronous methods now return [`$.promise`](http://api.jquery.com/deferred.promise/) so handling deferred responses is easy:
    ```js
    node.setExpanded().done(function(){
        alert("expand animation has finished");
    });
    ```

## Requirements

  * Required minimum versions for jQuery are jQuery 1.5+ (1.6+ recommended) and jQuery UI 1.8.6+
