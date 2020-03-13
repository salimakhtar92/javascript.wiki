First we need to add ```customMap``` function in ```Array.prototype```

See the code. 
```
Array.prototype.customMap = function(callback) {
    const array = this;
    const newArray = [];
    array.forEach((el, i) => {
        const newEl = callback(el, i);
        newArray.push(newEl);
    });
    return newArray;
}
```
Here ```callback``` is function that will pass as a argument at the time of calling ```customMap```

Let’s see the example:
```
const arr = [1,2,3,4,5];
const newArr = arr.customMap(el => el*10);
console.log(newArr) //[10,20,30,40,50]

```