*About available Fancytree extensions.*

Part of Fancytree's functionality is factored out into separate modules, called
'extensions'.

This page lists available standard and 3rd-party Fancytree extensions.<br>
See also

* [[Using Fancytree extensions|TutorialExtensions]]
* [[Writing your own Fancytree extensions|ExtensionWriting]]


### Standard Fancytree Extensions

1. **ARIA tree grid Extension**<br>
  *Add ARIA compatible keyboard navigation to ext-table to support embedded `<input>` or
  `<select>` controls.*<br>
  **Status**: *beta*,
  **Details**: [[ExtTable]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-aria-treegrid.html),<br>
  **Deployment**: *jquery.fancytree.ariagrid.js and part of jquery.fancytree-all.js*

1. **Childcounter Extension**<br>
  Add counter badge to parent nodes.<br>
  **Status**: *beta*,
  **Details**: *n.a.*,
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-childcounter.html),<br>
  **Deployment**: *jquery.fancytree.childcounter.js and part of jquery.fancytree-all.js*<br>
  (This is mainly provided as a demo. see also the [annotated source of the 'childcounter' extension](https://wwWendt.de/tech/fancytree/doc/annotated-src/jquery.fancytree.childcounter.html)
  for an introduction to writing extension modules.)

1. **Clones Extension**<br>
  *Introduces `node.refKey`, which may occur multiple times in one tree (as
  opposed to `key`, which must be unique).
  New methods `node.isClone()`, `node.getCloneList()` and `tree.getNodesByRef()`.*<br>
  **Status**: *production*,
  **Details**: [[ExtClones]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-clones.html),<br>
  **Deployment**: *jquery.fancytree.clones.js and part of jquery.fancytree-all.js*

1. **Column View Extension**<br>
  *Render tree like a Mac Finder column view.*<br>
  **Status**: *experimental, not fit for production*,
  **Details**: [[ExtColumnView]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-columnview.html),<br>
  **Deployment**: *jquery.fancytree.columnview.js (**not** part of jquery.fancytree-all.js)*

1. **Drag'n'Drop Extension**, (jQuery UI based)<br>
  *Add Drag-and-Drop support.*<br>
  **Status**: *production*, *deprecated!*
  **Details**: [[ExtDnd]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-dnd.html),<br>
  **Deployment**: *jquery.fancytree.dnd.js and part of jquery.fancytree-all.js*

1. **Drag'n'Drop Extension (html5)**, (native HTML5 based)<br>
  *Add Drag-and-Drop support.*<br>
  **Status**: *production*,
  **Details**: [[ExtDnd5]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-dnd5.html),<br>
  **Deployment**: *jquery.fancytree.dnd5.js and part of jquery.fancytree-all.js*

1. **Edit Extension**<br>
  *Inline editing for node titles.*<br>
  **Status**: *production*,
  **Details**: [[ExtEdit]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-edit.html),<br>
  **Deployment**: *jquery.fancytree.edit.js and part of jquery.fancytree-all.js*

1. **Filter Extension**<br>
  *Dimm or hide unmatched nodes or sub-trees.*<br>
  **Status**: *production*,
  **Details**: [[ExtFilter]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-filter.html),<br>
  **Deployment**: *jquery.fancytree.filter.js and part of jquery.fancytree-all.js*

1. **Fixed Extension**<br>
  *Add fixed header rows and columns to ext-table.*<br>
  **Status**: *experimental*,
  **Details**: [[ExtFixed]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-fixed.html),<br>
  **Deployment**: *jquery.fancytree.fixed.js* (**not** part of jquery.fancytree-all.js)

1. **Glyph Extension**<br>
  *Use glyph-fonts, ligature-fonts, or SVG icons instead of icon sprites,
   so scalable vector icons like
  [Bootstrap Glyphicons](http://getbootstrap.com/components/)
  or [Font Awesome](http://fortawesome.github.io/Font-Awesome/) can be used.*<br>
  **Status**: *beta*,
  **Details**: [[ExtGlyph]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-glyph-bootstrap3.html),<br>
  **Deployment**: *jquery.fancytree.glyph.js and part of jquery.fancytree-all.js*

1. **Grid Extension**<br>
  *Simila to ext-table, but adds support for viewports and huge data models.<br>
  **Status**: *experimental*,
  **Details**: [[ExtTable]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-grid-ext.html),<br>
  **Deployment**: *jquery.fancytree.grid.js  (**not** part of jquery.fancytree-all.js)

1. **Gridnav Extension**<br>
  *Add keyboard navigation to ext-table to support embedded `<input>` or
  `<select>` controls.*<br>
  **Status**: *production* (may be replaced by ARIA tree grid extension),
  **Details**: [[ExtTable]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-multi-ext.html),<br>
  **Deployment**: *jquery.fancytree.gridnav.js and part of jquery.fancytree-all.js*

1. <strike>**Menu Extension**<br>
  *Attach context menu to nodes.*<br>
  **Note:** This extension may be removed from the distribution in the future!
  Consider using a standard menu plugin and bind it to the nodes instead.
  For example: https://github.com/mar10/jquery-ui-contextmenu<br>
  **Status**: *deprecated*,
  **Details**: *n.a.*,
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-menu.html),<br>
  **Deployment**: *jquery.fancytree.menu.js*</strike>

1. **Multi Extension**<br>
  *Allow selection of multiple nodes using keyboard/mouse and shift/control modifiers.*<br>
  **Status**: *experimental*,
  **Details**: [[ExtMulti]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-multi.html),<br>
  **Deployment**: *jquery.fancytree.multi.js* and part of jquery.fancytree-all.js

1. **Persistence Extension**<br>
  *Store and restore tree status in localStorage or cookies (active node, selection, expansion).*<br>
  **Status**: *production*,
  **Details**: [[ExtPersist]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-persist.html),<br>
  **Deployment**: *jquery.fancytree.persist.js and part of jquery.fancytree-all.js*

1. **Table Tree Extension**<br>
  *Render tree as a table (aka Tree Grid).*<br>
  **Status**: *production*,
  **Details**: [[ExtTable]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-table.html),<br>
  **Deployment**: *jquery.fancytree.table.js and part of jquery.fancytree-all.js*

1. **ThemeRoller Extension**<br>
  *Allow theming using [jQuery UI ThemeRoller](http://jqueryui.com/themeroller/)*<br>
  **Status**: *beta*,
  **Details**: [[ExtThemeroller]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-themeroller.html),<br>
  **Deployment**: *jquery.fancytree.themeroller.js and part of jquery.fancytree-all.js*

1. **Wide Extension**<br>
  *Stretch the selection bar to 100% of the container width.*<br>
  **Status**: *beta*,
  **Details**: [[ExtWide]],
  **Example**: [online demo](https://wwWendt.de/tech/fancytree/demo/sample-ext-wide.html),<br>
  **Deployment**: *jquery.fancytree.wide.js and part of jquery.fancytree-all.js*


### 3rd-party Fancytree Extensions

**Note:** these extensions are maintained by the respective authors only.<br>
Please direct feedback to the provided links.

See also the [[intro on writing your own Fancytree extensions|ExtensionWriting]]

> @contributors: feel free to edit and link to your work!

1. **bsbuttons**<br>
  *Generate bootstrap buttons for nodes.*<br>
  **Status**: *???*,<br>
  **Author**: [Louis-Sébastien Gac Artigas](https://github.com/LouisGac),<br>
  **Details**: https://github.com/LouisGac/fancytree-bootstrap-extensions

1. **bspopover**<br>
  *Generate bootstrap popovers for nodes.*<br>
  **Status**: *???*,<br>
  **Author**: [Louis-Sébastien Gac Artigas](https://github.com/LouisGac),<br>
  **Details**: https://github.com/LouisGac/fancytree-bootstrap-extensions

1. **bstooltip**<br>
  *Generate bootstrap tooltips for nodes.*<br>
  **Status**: *???*,<br>
  **Author**: [Louis-Sébastien Gac Artigas](https://github.com/LouisGac),<br>
  **Details**: https://github.com/LouisGac/fancytree-bootstrap-extensions
