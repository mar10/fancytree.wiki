## Vision
Fancytree should be WAI-ARIA compliant.

## Status

There is an experimental extension ([see demo](http://wwwendt.de/tech/fancytree/demo/sample-form.html)).

Yet there are still open questions, so this feature is open for discussion and the API is subject to change.

**Please discuss here: <https://github.com/mar10/fancytree/issues/999>**

## Requirements
- TODO

## Diskussion

**Resources**
- Discussion: https://groups.google.com/forum/#!topic/dynatree/bUvVMEWQltk
- Dynatree based sample: http://popmodels.cancercontrol.cancer.gov/gsr/search/
- http://test.cita.uiuc.edu/aria/tree/tree1.php

  * If the performance hit is reasonable, ´aria´ should be enabled by default.
  * Testing with ChromVox and VoiceOver: The reader does not work as expected (by me)
  * to which elements should we add role='tree item,' aria-selected, aria-activedescendant, etc.?

The dynatree based sample above works better than the current FT implementation.
Seems that focus changes using the keyboard are not recognices reliably.
Maybe because we dropped the `<a>` tags in the markup?
(We now use aria-activedescendant='true' instead).

### Proposal
(TODO)

## Current Specification

The plain markup (SpecMarkup) is enriched by ARIA roles and attributes.

```html
<div id="tree">
  <ul class="fancytree-container" tabindex="0" role="tree" aria-multiselectable="true">
    <li role="treeitem" aria-labelledby="ftal_id1" aria-selected="false" class="">
      <span class="fancytree-node fancytree-exp-n fancytree-ico-c" aria-labelledby="ftal_id1">
        <span role="button" class="fancytree-expander"></span>
        <span role="img" class="fancytree-icon"></span>
        <span class="fancytree-title" id="ftal_id1" title="Look, a tool tip!">item1 with tooltip</span>
      </span>
      <ul>
        <li role="treeitem" aria-labelledby="ftal_id1.1" aria-selected="false" class="">
          <span class="fancytree-node fancytree-active fancytree-has-children focused fancytree-exp-c fancytree-ico-c" aria-labelledby="ftal_id1.1">
            <span role="button" class="fancytree-expander"></span>
            <span role="img" class="fancytree-icon"></span>
            <span class="fancytree-title" id="ftal_id1.1">Sub-item 1.1</span>
          </span>
        </li>
      </ul>
    </li>
  </ul>
</div>
```