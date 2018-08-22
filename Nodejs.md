

### Module
在 node 的 js 模块里可以直接调用 `exports` 和 `module` 两个“全局”变量，其中 `exports` 是 `module.exports` 的一个引用。它们可以向外界暴露自己的模块内容。[reference](https://www.jianshu.com/p/e452203d56c4)
```nodejs

// People.js
function plus(a, b){
    return a + b;
}
var People = module.exports;                  // module.exports 的初始值是一个空对象{}，而 People 成为了 module.exports 的引用,故对 People 属性的更改即是对module.exports 的更改。                  
People.name = {"lucy", 23}
People.plus = plus;

// index.js
var People = require("./People.js");
console.log(People.name);                     // {"lucy", 23}
console.log(People.plus(1, 2));               // 3
```

### 继承
[Reference1](http://www.runoob.com/nodejs/nodejs-util.html) 
[Reference2](https://www.jianshu.com/p/874590cb6c3e)
```
const util = require("util");

function Base(){
  this.name = 'base';
  this.base = 1991;
  this.sayHello = function(){
    console.log('Hello ' + this.name);
  }
}
Base.prototype.showName = function(){
  console.log(this.name);
}

function Sub(){
  Sub.super_.call(this);                    // 继承基类中的属性
  this.name = 'sub';
}

util.inherits(Sub, Base);                   // 继承基类原型链中的方法

var ObjBase = new Base();
ObjBase.showName();                         // base
ObjBase.sayHello();                         // Hello base
console.log(ObjBase);                       // Base { name: 'base', base: 1991, sayHello: [Function] }

var ObjSub = new Sub();
ObjSub.showName();                          // sub
ObjSub.sayHello();                          // Hello sub
console.log(ObjSub);                        // Sub { name: 'sub', base: 1991, sayHello: [Function] }
```