## What is a Veight app?
A Veight app is a wrapped function that will execute when the window loads, meaning that `document.getElementById` or similar will never return ```null``` unless the wanted element doesn't exist.
```javascript
veight.app(String name, Function callback)
```
`callback` has the parameter `components` that returns a table of all created components.

```javascript
veight.app("wikiApp",function(MODULES) {});
```
Although, it is not suggested that you call the parameter `components` "components" because it is a reserved word in the framework.