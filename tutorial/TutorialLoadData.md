*About initializing Fancytree and implementing lazy loading.*

**This Page is Work In Progress.**


# Load Tree Data


  * Link to demo page
  * Mention tree.reload() and node.reload()
  * Sample for JS object
    Which properties go to 'node.NAME'? All others are stored as 'node.data.NAME'
  * Sample for <ul>/<li>  --> which properties can be passed as `class`?
    see sample-events: uses data-foo=... and data-json='...'  
	<li class="selected expanded folder active focus">
	```
	//Boolean attributes that can be set with equivalent class names in the LI tags
	CLASS_ATTRS = "active expanded focus folder lazy selected unselectable".split(" "),
	CLASS_ATTR_MAP = {},
	//	Top-level Fancytree node attributes, that can be set by dict
	NODE_ATTRS = "expanded extraClasses folder hideCheckbox key lazy selected title tooltip unselectable".split(" "),
	```
  * Link to API-Doc
    <http://www.wwwendt.de/tech/fancytree/doc/jsdoc/global.html#FancytreeOptions>


### Lazy loading

  * Link to demo page
  * Mention that format is same as 'source'
  * If `node.lazy` is true and `node.children` is `null` or undefined, the
    `lazyload` event is triggered.
    Note that a handler can return an empty array (`[]`) in order to mark the 
  node as 'no children available'. It then becomes a standard end-node which 
  is not expandable.


**Lazy Loading Sequence Diagram**
![Fancytree lazy loading](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRmFuY3l0cmVlIGxhenkgbG9hZGluZwoKVXNlci0-ABUJOiBPcGVuIHdlYiBwYWdlCgAuCS0-PlNlcnZlcjogQWpheCByZXF1ZXN0Cgpub3RlIHJpZ2h0IG9mIAAcCFJlYWQgAGoFcm9vdCBub2Rlcy5cbklmAAULIGhhdmUgY2hpbGRyZW4sXG5zZXQgJ2xhenknIGZsYWcuCgoAbQYtLT4AgRYMSlNPTiByZXNwb25zZQBxEACBPwtSZW5kZXIAgQAGd2l0aCBjb2xsYXBzZWRcbgCBDAoAgXATRXhwYW5kIGEAgiUGbm9kAIFJPwCBXgUAgXgMbm9kZSBoYXMgc3ViAIIWBgCBJVkAgWkLAHwLCg&s=default)



There are several ways to define the actual tree data:


### Use the `source` option to pass a data structure, i.e. an array of nested objects
```js
  source: [
    {title: "Node 1", key: "1"},
    {title: "Folder 2", key: "2", folder: true, children: [
      {title: "Node 2.1", key: "3"},
      {title: "Node 2.2", key: "4"}
    ]}
  ],
  ...
```
See also the [complete list of data properties](http://wwwendt.de/tech/fancytree/doc/jsdoc/global.html#NodeData).


### Use the `source` option to load the data via ajax

```js
  source: {
    url: "/getTreeData",
cache: false
  },
  ...
```
The ajax service is expected to return [valid JSON](http://www.json.org/) data:
```json
[{"title": "Node 1", "key": "1"},
 {"title": "Folder 2", "key": "2", "folder": true, "children": [
    {"title": "Node 2.1", "key": "3"},
    {"title": "Node 2.2", "key": "4"}
  ]}
]
```

**Passing Tree Meta Data**

It is possible to pass additional tree meta-data together with the list of children.

```json
{
  "foo": "bar",
  "baz": 17,
  "children": [
    {"title": "Node 1", "key": "1"},
    {"title": "Folder 2", "key": "2", "folder": true, "children": [
      {"title": "Node 2.1", "key": "3"},
      {"title": "Node 2.2", "key": "4"}
      ]
    }
  ]
}
```
The additional properties will be added to the trees `data` object:
```js
alert(tree.data.foo); // -> 'bar'
```

### Define a `<ul>/<li>` markup structure inside the tree's `<div>` tag

Note that this will be parsed and converted to the internal data format, 
so it is not the most efficient way to pass data.  
If Javascript is not available however, the UL markup will still be visible
to the user.

```js
$("#tree").fancytree();
```

```html
<div id="tree">
  <ul id="treeData" style="display: none;">
    <li id="1">Node 1
    <li id="2" class="folder">Folder 2
      <ul>
        <li id="3">Node 2.1
        <li id="4">Node 2.2
      </ul>
  </ul>
</div>
  ...
```


### Using a Callback

`source` may be callback that returns one of the above mentioned data formats.
```js
  source: function(){
    return [{title: "node1", ...}, ...];
  }
```

    
# Recipes

### Use a deferrred promise (as returned by `$.ajax()` or `$.getJSON()` ) as source

```js
$("#tree").fancytree({
  source: $.ajax({
    url: "/myWebService",
    dataType: "json"
  }),
  lazyload: function(e, data){
    data.result = $.getJSON("ajax-sub2.json");
  },
  [...]
});
```


### [Howto]  Handle data that is passed as 'd' property 

<http://flask.pocoo.org/docs/security/#json-security>

TODO


### [Howto] Use  `postProcess` event to modify Ajax return values

TODO
