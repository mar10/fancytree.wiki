## Vision
Fancytree should be controllable using the keyboard. 
When embedded into a web form, it should be have like a control (e.g. a listbox).

## Status
There is an *experimental* extension ([see demo](http://wwwendt.de/tech/fancytree/demo/sample-form.html)).

Yet there are still open questions, so this feature is open for discussion and the API is subject to change.

**Please discuss here: <https://github.com/mar10/fancytree/issues/71>**

## Requirements

The option `keyboard: true` should be used to control if standard keyboard navigation is enabled. 
This assumes that the tree can be made 'keyboard-active' in some way, in case you have other trees or controls on the page. (Not necessarily the browsers system ':focus'. Maybe by adding a 'focus' class to the container or maintaining a global 'focusTree' variable).

The `tabbable: true` option was added to control the behavior when the tree is part of a web form.
If you TAB through a form with a tree and other controls, the tree should *behave like a listbox*, i.e.

- be entered / exited using TAB, i.e. be part of the tab index chain
- set focus to the active node when entered using TAB
- activate first node when entered using TAB and no node was active
- gray our active node when exited

If we have an implementation for `keyboard: true` that also satisfies these requirements (and makes all users happy), we can remove the tabbable option.

#### Must Have
- 
#### Should Have
- html-compliant
- It should not break tabbable=true mode.
- it should work, if the nodes contain tabbable elemts (like `<a>` or `<input>`).
  This does *not* mean, that all node markup always uses `<a>` tags for titles, since this may cause Problems on IE (i.e. auto-scrolling to the left sometimes , when user click on a node).
- A tree should be controllable using a keystrokes
- [[SpecMarkup]]
- WAI-ARIA See [[SpecAria]]

We should also consider that later we want to support

- WAI-ARIA compliance
- embedded HTML elements in the nodes like `<a>` and `<input>`
- the table extension (nice to have)

## Diskussion
### Resources
- 

### Problems
- https://github.com/mar10/fancytree/issues/71


### Proposal
(TODO)
These alternatives come to my mind:

- add a dummy element with a tabindex
- make `tree.hasFocus()` smarter, i.e. record if the tree is focused in tabbable=false mode. Then we could `return false` in the keyboard handler for inactive trees, which should solve the issue.
- improve 'tabbable=true' behavior (why do one want to disable it)?


## Current Specification

The plain markup () is enriched by ARIA roles and attributes.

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