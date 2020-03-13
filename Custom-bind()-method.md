First we need to add ```customBind``` method in ```Function.prototype```
```
Function.prototype.customBind = function(thisObject){
    const firstArg = [...arguments];
    const that = this;
    return function() {
        const arg = [...firstArg.slice(1),...arguments];
        return that.call(thisObject,...arg) 
    };
}

function foo(x, y) {
   return this.a + x + y;
}

foo.customBind({a: 10})(5,3) //It will return 18

foo.customBind({a: 10},5)(5) //It will return 20

foo.customBind({a: 10},5)(5, 10) //It will also return 20

foo.customBind({a: 10}, 20, 30)() //It will return 60

foo.customBind({a: 10}, 20, 30)(100, 300) //It will also return 60

```