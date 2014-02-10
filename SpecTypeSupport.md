## Vision
Fancytree should ...

## Status


**Please discuss here: <https://github.com/mar10/fancytree/issues/136>**

## Requirements
- TODO

## Diskussion

Now i do it this way, not easy, not DSL-like:
```js
postProcess: function(event,data) {
    $.each(data.response,function(i,e){
		if ( e.icon !== undefined ) {
			e.iconclass = 'icon-' + e.icon + ' ico-' + e.color;
			delete e.icon;
			delete e.color;
		}
    });
    if ( -1 !== $.inArray(data.node.data.t,['root','contract']) ) {
        $.each(data.response,function(i,e){
            $.extend(e,{
                folder: true,
                lazy: true
            });
        });
    }
},

lazyload: function(event, data) {
	var
		node = data.node,
		t = node.data.t,
		resultDefault = {
			data: {key: node.key}
		},
		map = {
			root: {
				url: "/contract/list"
			},
			contract: {
				url: "/contract-sub-data/list",
				data: { contract: node.key }
			},
			contractSubData: {
				url: "/contract-sub-data-tier-2/list",
				data: { 'contractSubData': node.key }
			}
		}
	;
	data.result = $.extend(resultDefault,map[t]);
},
...
```

### Resources
### Problems
### Proposal
```js
// TODO. For example
$("#tree").fancytree({
    ...
    typeDefaults: {
        contract: ...
    }
});
```
## Current Specification
