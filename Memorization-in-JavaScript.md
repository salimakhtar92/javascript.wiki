```
function myMemo(fn) {
	
  const res = {};
  
  return function(...args) {
  	const argsCache = JSON.stringify(args);
  	if(!res[argsCache]) {
    	res[argsCache] = fn(...args);
    }
    console.log(res)
    return res[argsCache];
  }

}

function Cal(a,b) {
	
  for(let i = 0; i<= 100000000; i++) {}
  return a*b;
}

const memoCal = myMemo(Cal);
console.time('fc1');
console.log(memoCal(10,20))
console.timeEnd('fc1');

console.time('fc2');
console.log(memoCal(11,20))
console.timeEnd('fc2');

console.time('fc3');
console.log(memoCal(10,20))
console.timeEnd('fc3');

console.time('fc4');
console.log(memoCal(100,200))
console.timeEnd('fc4');

console.time('fc5');
console.log(memoCal(111,2000));
console.timeEnd('fc5');

console.time('fc6');
console.log(memoCal(11,20))
console.timeEnd('fc6');
```
See the outputs here:

```
{[10,20]: 200}
200
fc1: 94.235107421875 ms

{[10,20]: 200, [11,20]: 220}
220
fc2: 102.60107421875 ms

{[10,20]: 200, [11,20]: 220}
200
fc3: 0.565185546875 ms

{[10,20]: 200, [11,20]: 220, [100,200]: 20000}
20000
fc4: 51.328125 ms

{[10,20]: 200, [11,20]: 220, [100,200]: 20000, [111,2000]: 222000}
222000
fc5: 52.9580078125 ms

{[10,20]: 200, [11,20]: 220, [100,200]: 20000, [111,2000]: 222000}
220
fc6: 1.034912109375 ms
```