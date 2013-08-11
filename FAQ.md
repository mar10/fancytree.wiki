## Fancytree FAQ (Frequently Asked Questions)

### Q: What statuses can a node have?

A node may be active, selected, focused, and/or hovered.

These states are independent, so one node can have all, some, or none of these 
states at the same time.

Inside a tree, only one (or no) node may be active, focused, or hovered.
However In selectMode 2 or 3, multiple nodes may be selected inside one tree.

A typical use case would be to use the tree for navigation, i.e. to display details of the *active* node in a separate pane.

Another use case would be to allow the user to *select* several elements out of a set of hierarchical options.

A node may have one, some, or any of these statuses:

  * active  
    ...
  * selected
  * hovered
  * focused


### Q: What's the difference between 'active' and 'selected'?

See 'What statuses can a node have?'


### Q: Why was Dynatree 2.0 renamed to 'Fancytree'?

Fancytree is a complete rewrite that also led to some bigger (and some subtle)
changes in the API.
I felt that this would lead to some confusion, when googling for solutions
or looking at code samples in Stackoverflow that refer to older versions
of Dynatree.
