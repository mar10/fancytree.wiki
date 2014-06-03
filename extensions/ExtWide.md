*About Fancytree filter extension.*

  * Status: experimental
  * [example](http://wwwendt.de/tech/fancytree/demo/sample-ext-wide.html)


Stretch the selection bar to 100% of the container width.

This is done by stretching the title `<span>` accross the left `<ul>` limit.
We add then a padding-left to the title to adjust for level indentation.

**NOTE** The 'skin-win8-n' and 'skin-bootstrap-n' skins use the *node* `<span>` 
for highlighting, which also results in a wide selection bar, but with a left
indentation per level. However these variants don't require - or even work with -
the *ext-wide* plugin.


#### Options

- **iconWidth**, type: {string}, optional, default: *guess from css* (typically "16px")<br>
  Width of one single icon, e.g. '1em' or '32px'. Used to calculate the title 
  indentation.

- **iconSpacing**, type: {string}, optional, default: *guess from css* (typically "3px")<br>
  Width of margin between two icons, or right icon and title. Used to calculate 
  the title indentation.
  
- **levelOfs**, type: {string}, optional, default: *guess from css* (typically "16px")<br>
  Indentation per level. Used to calculate the title indentation.


#### Events

(n.a.)


#### Methods

(n.a.)


### Example

In addition to jQuery, jQuery UI, and Fancytree, include `jquery.fancytree.edit.js`:

```html
  <script src="//ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js" type="text/javascript"></script>
  <script src="//ajax.googleapis.com/ajax/libs/jqueryui/1/jquery-ui.min.js" type="text/javascript"></script>
  <link href="skin-win7/ui.fancytree.css" rel="stylesheet" type="text/css">
  <script src="js/jquery.fancytree.js" type="text/javascript"></script>
  <script src="js/jquery.fancytree.wide.js" type="text/javascript"></script>
```

```js
$("#tree").fancytree({
  extensions: ["wide"],
  wide: {
      margin: {left: 5, right: 5}
  },
  ...
});


# Recipes

##### [Howto] ...

