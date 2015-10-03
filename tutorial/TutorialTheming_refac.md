*About customizing Fancytree appearance.*

See also the [online sample](http://wwwendt.de/tech/fancytree/demo/sample-theming.html).

**Preview / Proposal for v2.13 **

# Recipes

### [Howto] Customize icons

**Note:** the previous options `icons` (with trailing 's'), `iconClass`, and
`iconclass` have been deprecated since v2.13.

There are multiple ways to customize the standard icons or display icons 
depending on node types or attributes.
 
  1. If you want to change the overall look and feel, consider creating a new
     theme as described below.

  1. Hide icons altogether<br>
     The tree option `icon: false` will hide all icons (except for nodes that
     have the explicitly set the *node* option `icon: true`).

  1. Define icons based on initialization data<br>
     The node initialization data `icon: "customIcon1"` is evaluated:<br>
     If the icon definition contains a '.' or '/' character, it is considered
     to be an image URL and will result in an &lt;img src='...'> tag.<br>
     Otherwise (recommended), a &lt;span class='fancytree-custom-icon customIcon1'/>
     tag is created. We need to add some custom CSS to assign an image:
     ```css
     span.fancytree-custom-icon.customIcon1 {
       background-image: url("customDoc.png");
     }
     ```

  1. Define icons at runtime using the API<br>
     ```js
     node.icon = "customIcon1";
     node.renderTitle();
     ```

  1. Override standard CSS with custom rules<br>
    For example override the theme's default folder icons with this CSS:
    ```css
    span.fancytree-node.fancytree-folder > span.fancytree-icon {
      background-position: 0 0;
      background-image: url("customFolder.gif");
    }
    span.fancytree-node.fancytree-folder.fancytree-expanded > span.fancytree-icon {
      background-image: url("customFolderOpen.gif");
    }
    ```

  1. Customize node style depending on `extraClasses`<br>
    This is yet another option, as explained below.

  * render
  * `icon` node option
    http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#NodeData
  * `iconclass` node option (small caps)
    http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#NodeData

  * `icons` tree option
    http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions
  * `imagePath` tree option
    http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions
  * `iconClass` tree callback
    http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions



### [Howto] Customize node style depending on `extraClasses`

```js
node.extraClasses = "custom1";
// node.icon = "customDoc1.gif";
node.renderTitle();
```

```css
span.fancytree-node.custom1 > span.fancytree-title {
	color: maroon;
	font-family: "Audiowide";
}
span.fancytree-node.custom1 > span.fancytree-icon {
	background-image: url("skin-custom/customDoc2.gif");
	background-position: 0 0;
}
```


### [Howto] Change the checkbox icons

http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions

```css
#tree.pinCheckboxes span.fancytree-checkbox {
   background-position: 0 0;
   background-image: url("../app/img/pin_16x16_up.png");
}
#tree.pinCheckboxes span.fancytree-selected span.fancytree-checkbox {
   background-image: url("../app/img/pin_16x16_down.png");
}
#tree.pinCheckboxes span.fancytree-checkbox:hover {
   background-image: url("../app/img/pin_16x16_up_hover.png");
}
#tree.pinCheckboxes span.fancytree-selected span.fancytree-checkbox:hover {
   background-image: url("../app/img/pin_16x16_down_hover.png");
}
```

```html
<body>
    ...
    <div id="tree" class="pinCheckboxes">
    </div>
</body>
```


### [Howto] Define a new theme

Create a custom theme with custom css rules and sprites (icons.gif) in order to 
change the overall look and feel.

It is recommended to use the <a href="http://lesscss.org">Less CSS pre-processor</a>,
create a new theme folder, and add custom `ui.fancytree.less` file that includes 
<a href="https://github.com/mar10/fancytree/blob/master/src/skin-common.less">skin-common.less</a>

See here for an example: <a href="https://github.com/mar10/fancytree/tree/master/src/skin-custom-1">/src/skin-custom-1</a>
