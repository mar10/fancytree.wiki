## Vision
Fancytree should be controllable using the keyboard. 
When embedded into a web form, it should behave like a control (e.g. a listbox).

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
- Support multiple trees on one page
- A disabled tree should ignore keystrokes
- Don't break key handling for other controls on the same page (see https://github.com/mar10/fancytree/issues/71 )
- Setting `keyboard: false` will disable keyboard navigation for the tree.
  (??? but keep it in the TAB-chain?)
- Allow implementation of WAI-ARIA support (see [[SpecAria]])
- Should work if the node titles contain tabbable elemts (like `<a>` or `<input>`).

#### Should Have
- Use valid HTML
- Setting `tabbable: false` will remove the tree from the tab chain.
- Consider navigation in the table extension

## Diskussion
### Resources
- [[SpecMarkup]]
- [[SpecAria]]
 

### Problems
- 


### Proposal
(TODO)

#### Variant 1: Bind key handler to container to document (current implementation)
- tree.$container.bind("focusin" + ns + " focusout" + ns, function(event){
			tree.debug("Tree container got event " + event.type);
			tree.treeOnFocusInOut.call(tree, event);
		}).delegate("span.fancytree-title", selstartEvent + ns, function(event){
			// prevent mouse-drags to select text ranges
			tree.debug("<span> got event " + event.type);
			event.preventDefault();
		});
		// keydown must be bound to document, because $container might not
		// receive these events

- $(document).bind("keydown" + ns, function(event){


#### Variant 2: Bind key handler to container
- add a dummy element with a tabindex

#### Variant 3: Bind key handler to nodes

Dynatree (the predecessor) uses `<a>` tags for titles, which get the system focus on click.
However this may cause Problems on IE (i.e. auto-scrolling to the left sometimes , when user click on a node).

- make `tree.hasFocus()` smarter, i.e. record if the tree is focused in tabbable=false mode. Then we could `return false` in the keyboard handler for inactive trees, which should solve the issue.
- improve 'tabbable=true' behavior (why do one want to disable it)?


## Current Specification

TODO

```html
<div id="tree">
  <ul class="fancytree-container" tabindex="0" >
  </ul>
</div>
```