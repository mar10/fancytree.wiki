    ## Getting Started

The most simple way to create a tree is like that:

```html
<head>
  [...]
  <!-- Include Fancytree -->
  <link href="../src/skin-win8/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="../src/jquery.fancytree.js" type="text/javascript"></script>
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
</body>
</html>	
```

See also [initialization details](TutorialInitialize) and the 
[online sample](http://wwwendt.de/tech/fancytree/demo/sample-source.html).


## Lazy Loading

## Event Handling

## Selection and Checkboxes

## Theming

## Extensions

### Drag'n'drop

### Table Tree

