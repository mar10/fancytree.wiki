**TODO**

  * Link to demo page
  * Sample for JS object
    Which properties go to 'node.NAME'? All others are stored as 'node.data.NAME'
  * Sample for <ul>/<li>  --> which properties can be passed as `class`?
    see sample-events: uses data-foo=... and data-json
  * Link to API-Doc
    <http://www.wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions>
    <http://www.wwwendt.de/tech/fancytree/doc/jsdoc/global.html#NodeData>


## Getting Started

The most simple way to create a tree is like that:

  1 Include jQuery, jQuery UI, and the Fancytree library
  1 Define a `<div>` element where the tree should appear
  1 On page load, inititialze the Fancytree plugin and pass additional options


```html
<!DOCTYPE html>
<html>
<head>
  <title>Fancytree - Example</title>
  <!-- Include jQuery and jQuery UI -->
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
  <!-- Include Fancytree -->
  <link href="../src/skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="../src/jquery.fancytree.js" type="text/javascript"></script>
  <!-- Initialize the tree when page is loaded -->
  <script type="text/javascript">
    $(function(){
      // Create the tree inside the <div id="tree"> element.
      // Using the default options, so the tree nodes are constructed from the nested <ul>/<li> elements.
      $("#tree").fancytree();
    });
  </script>
</head>

<body>
  <!-- Define where the tree should appear-->
  <div id="tree">
    <ul style="display: none;">
      <li id="id1" class="folder">Root node
        <ul>
          <li id="id1.1">Sub-item 1.1
          <li id="id1.2">Sub-item 1.2
        </ul>
    </ul>
  </div>
</body>
</html>	
```

## References
