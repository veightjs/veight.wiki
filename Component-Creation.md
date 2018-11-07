Components are wrapped functions that can be called only in `app`s. (See [App Creation](https://github.com/veightjs/veight/wiki/App-Creation).)
```javascript
veight.component(String name, Function callback)
```
`callback` being the function, `name` being the name of the function.  Any parameters are supported, and can be called in an application.

```javascript
veight.component("test",function(param1,param2) {
  veight.write(param1 + param2)
})

veight.app("main",function(methods) {
 methods.test("Hello, ","world!")
})
// => Hello, world!
```