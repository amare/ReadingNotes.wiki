# Quick Navigator
* [Funciton](#Function)
  * [apply](#functionprototypeapplythisarg-argsarray)
  * [call](#functionprototypecallthisarg-arg1-arg2-)
  * [bind](#functionprototypebindthisarg-arg1-arg2-)

## Function
### [Function.prototype.apply(thisArg, [argsArray])](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
为存在的函数指定一个对象，结果就是用当前对象去调用该函数。也就是说，可以只写一次方法，然后在另一个对象中继承它，而不用在新对象中重复写该方法。
```javascript
// 将一个对象作为call和apply的第一个参数，this会被绑定到这个对象。
var obj = {a: 'Custom'};

// 这个属性是在global对象定义的。
var a = 'Global';

function whatsThis(arg) {
  return this.a;  // this的值取决于函数的调用方式
}

whatsThis();          // 'Global'
whatsThis.call(obj);  // 'Custom'
whatsThis.apply(obj); // 'Custom'
```
### [Function.prototype.call(thisArg, arg1, arg2, ...)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
与apply相似，不同之处在于提供参数的方式。call使用一组参数列表而不是参数数组。

### [Function.prototype.bind(thisArg[, arg1[, arg2[, ...]]])](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
创建一个与调用函数具有相同函数体和作用域的函数，但是在这个新函数中，[this](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this)将永久地被绑定到了bind的第一个参数，无论这个函数是如何被调用的。
```javascript
function f(){
  return this.a;
}

var g = f.bind({a:"azerty"});
console.log(g()); // azerty

var h = g.bind({a:'yoo'}); // bind只生效一次！
console.log(h()); // azerty

var o = {a:37, f:f, g:g, h:h};
console.log(o.f(), o.g(), o.h()); // 37, azerty, azerty
```