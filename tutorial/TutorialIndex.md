### Getting Started

Download the project from GitHub. You will find the library and skins in the `src` and `dist` folders.


### Embed Fancytree on the Web Page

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

For more information see also the [complete list of available options](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions) and the [Option Configurator](http://wwwendt.de/tech/fancytree/demo/sample-configurator.html).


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
        url: "ajax-tree-plain.json"
      },
      ...
    ```
    The ajax service is expected to return valid JSON data:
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
    
For more information see also [[TutorialInitialize]] and the 
online sample](http://wwwendt.de/tech/fancytree/demo/sample-source.html).


### Event Handling
```js
  $("#tree").fancytree({
    ...
    activate: function(event, data){
      // acces node attributes
      var node = data.node;
      $("#echoActive").text(node.title)
    },
    expand: function(event, data){

    }
  });
```
For more information see also [[TutorialEvents]],
the [online sample](http://wwwendt.de/tech/fancytree/demo/sample-events.html), 
and the [complete list of available events](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeEvents).


### Lazy Loading

```js
  $("#tree").fancytree({
    source: {
      url: "/mytreedata",
      cache: false
    },
    lazyload: function(e, data) {
      var node = data.node;
      data.result = {
        url: "/getBranchData",
        data: {key: node.key}
      }
    }
  });
```


### API Access 

### Selection and Checkboxes

### Theming

### Extensions

#### Drag'n'drop

#### Table Tree

