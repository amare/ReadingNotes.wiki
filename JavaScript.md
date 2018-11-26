# Quick Navigation
* [this](#this)
* [async/await](#async-await)

## this
`this`指的是函数运行时所在的环境，引擎会将函数单独保存在内存中。
```javascript
var f = function () {
  console.log(this.x);
}

var x = 1;
var obj = {
  f: f,
  x: 2,
};

// 全局环境执行
f() // 1

// obj环境执行
obj.f() // 2
```
**全局环境**  
![javascript_this_global](https://www.wangbase.com/blogimg/asset/201806/bg2018061804.png)  

**obj环境**    
![javascript_this_obj](https://www.wangbase.com/blogimg/asset/201806/bg2018061805.png)

## [async-await](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/async_function)
async是“异步”，而await可以认为是"异步等待"。故`async`用于申明一个function是异步的，而`await`用于等待一个异步方法执行完成。
### async起什么作用
async函数（包含函数语句、函数表达式、Lambda表达式）会返回一个`Promise对象`，如果在函数中return一个直接量，async会把这个直接量通过 Promise.resolve()封装成Promise对象，如果函数没有返回值，则会返回`Promise.resolve(undefined)`。
### await到底在等啥
await等待的是一个表达式，这个表达式的计算结果是Promise对象或者其它值
### await等到了要等的，然后呢
await是个运算符，用于组成表达式，await表达式的运算结果取决于它等的东西。如果它等到的不是一个Promise对象，那await表达式的运算结果就是它等到的东西，并且**在等待期间不会阻塞后面的代码**；如果它等到的是一个Promise对象，await就忙起来了，它**会阻塞后面的代码**，等着Promise对象resolve，然后得到resolve的值，作为await表达式的运算结果。
#### Example1 - 是否会阻塞后面的代码
```javascript
function takeLongTimeNormal() {
    setTimeout(() => console.log("takeLongTimeNormal"), 1000);
}
async function testNormal() {
    await takeLongTimeNormal();
    console.log("leave testNormal");
}

function takeLongTime() {
    return new Promise(resolve => {
        setTimeout(() => resolve("takeLongTime"), 2000);
    });
}
async function test() {
    const v = await takeLongTime();
    console.log(v);
    console.log("leave test");
}

test();
testNormal();

// output
// > "leave testNormal"
// > "takeLongTimeNormal"
// > "takeLongTime"
// > "leave test"
```
#### Example2 - 用async/await替代原始的Promise
现在举例，用setTimeout模拟耗时的异步操作，先来看看不用async/await会怎么写
```javascript
function takeLongTime() {
    return new Promise(resolve => {
        setTimeout(() => resolve("long_time_value"), 1000);
    });
}

takeLongTime().then(v => {
    console.log("got", v);
});
```
如果改用async/await呢，会是这样
```javascript
function takeLongTime() {
    return new Promise(resolve => {
        setTimeout(() => resolve("long_time_value"), 1000);
    });
}

async function test() {
    const v = await takeLongTime();
    console.log(v);
}

test();
```
#### Example3 - async/await的优势在于处理then链
```javascript
function takeLongTime(n) {
    return new Promise(resolve => {
        setTimeout(() => resolve(n + 200), n);
    });
}

function step1(n) {
    console.log(`step1 with ${n}`);
    return takeLongTime(n);
}

function step2(m, n) {
    console.log(`step2 with ${m} and ${n}`);
    return takeLongTime(m + n);
}

function step3(k, m, n) {
    console.log(`step3 with ${k}, ${m} and ${n}`);
    return takeLongTime(k + m + n);
}

// 用async/await来写
async function doIt() {
    console.time("doIt");
    const time1 = 300;
    const time2 = await step1(time1);
    const time3 = await step2(time1, time2);
    const result = await step3(time1, time2, time3);
    console.log(`result is ${result}`);
    console.timeEnd("doIt");
}

// 原始Promise
function doItOld() {
    console.time("doIt");
    const time1 = 300;
    step1(time1)
        .then(time2 => {
            return step2(time1, time2)
                .then(time3 => [time1, time2, time3]);
        })
        .then(times => {
            const [time1, time2, time3] = times;
            return step3(time1, time2, time3);
        })
        .then(result => {
            console.log(`result is ${result}`);
            console.timeEnd("doIt");
        });
}

doIt();

// output
// > "step1 with 300"
// > "step2 with 300 and 500"
// > "step3 with 300, 500 and 1000"
// > "result is 2000"
```
[理解JavaScript的async/await](https://segmentfault.com/a/1190000007535316)
### Attention
await命令后面的Promise对象，运行结果可能是rejected，所以最好把await命令放在try...catch代码块中。
```javascript
async function myFunction() {
  try {
    await somethingThatReturnsAPromise();
  } catch (err) {
    console.log(err);
  }
}
// 另一种写法
async function myFunction() {
  await somethingThatReturnsAPromise().catch(function (err){
    console.log(err);
  });
}
```
#### Example4 - 多个请求继发执行
```javascript
function docHandle(doc) {
  return new Promise(resolve => {
    setTimeout(() => resolve(doc + '-suffix'), 1000);
  });
}

async function dbFuc() {
  let docs = ['aaa', 'bbb', 'ccc'];

  for (let doc of docs) {
    console.log('enter loop');
    console.log(await docHandle(doc));
  }
}

dbFuc()

// output
// > "enter loop"
// > "aaa-suffix"
// > "enter loop"
// > "bbb-suffix"
// > "enter loop"
// > "ccc-suffix"
```
#### Example5 - 多个请求并发执行，可以使用Promise.all方法
```javascript
function docHandle(doc) {
  return new Promise(resolve => {
    setTimeout(() => resolve(doc + '-suffix'), 1000);
  });
}

async function dbFuc(db) {
  let docs = ['aaa', 'bbb', 'ccc'];
  let promises = docs.map((doc) => docHandle(doc));

  let results = await Promise.all(promises);
  console.log(results);
}

// 或者使用下面的写法
async function dbFuc2() {
  let docs = ['aaa', 'bbb', 'ccc'];
  let promises = docs.map((doc) => docHandle(doc));

  let results = [];
  for (let promise of promises) {
    results.push(await promise);
  }
  console.log(results);
}

dbFuc()

// output
// > Array ["aaa-suffix", "bbb-suffix", "ccc-suffix"]
```
[async函数的含义和用法](http://www.ruanyifeng.com/blog/2015/05/async.html)

// 长时间任务发出终止信号时重启任务（貌似很ugly）
```javascript
'use strict'

var EventEmitter = require('events').EventEmitter;
var myEmitter = new EventEmitter();

async function test() {
  var number = 0;
  while(true) {
    number += 1;
    console.log('enter loop: ' + number);
    await new Promise((resolve, reject) => {
      setTimeout(resolve, 2000, 2);
    })
      .then(async function(res) {
      setTimeout(() => myEmitter.emit('haha', 'haha'), 300);

      await new Promise((resolve) => {
        myEmitter.once('haha', (res) => {
          console.log('haha happen');
          resolve(res);
        })
      });

      console.log(res);
    })
      .catch(err => {
      console.log(err);
    });

    console.log('leave loop: ' + number + '\n');
  }
}

test()

```

#### Example6 - [async/await 执行顺序详解](https://segmentfault.com/a/1190000011296839)
很多人以为await会一直等待之后的表达式执行完之后才会继续执行后面的代码，实际上await是一个让出线程的标志。await后面的函数会先执行一遍，然后就会跳出整个async函数来执行后面js栈的代码。等本轮事件循环执行完了之后又会跳回到async函数中等待await
后面表达式的返回值，如果返回值为非promise则继续执行async函数后面的代码，否则将返回的promise放入`promise队列`
```javascript
function testSometing() {
    console.log("执行testSometing");
    return "testSometing";
}

async function testAsync() {
    console.log("执行testAsync");
    return Promise.resolve("hello async");
}

async function test() {
    console.log("test start...");
    const v1 = await testSometing();//关键点1
    console.log(v1);
    const v2 = await testAsync();
    console.log(v2);
    console.log(v1, v2);
}

setTimeout(() => console.log("Time out"), 0);

test();

var promise = new Promise((resolve)=> { console.log("promise start.."); resolve("promise");});//关键点2
promise.then((val)=> console.log(val));

console.log("test end...")

// output
// > test start...
// > 执行testSometing
// > promise start..
// > test end...
// > testSometing
// > 执行testAsync
// > promise
// > hello async
// > testSometing hello async
```
```javascript
function testAsync0() {
    console.log("执行testAsync0");
    return Promise.resolve("hello async0");
}

async function testAsync1() {
    console.log("执行testAsync1");
    return Promise.resolve("hello async1");
}

async function testAsync2() {
    console.log("执行testAsync2");
    return Promise.resolve("hello async2");
}

async function test() {
  console.log("test begin");
  const v0 = testAsync0();
  v0.then(val => console.log(val));
  const v1 = testAsync1();
  v1.then(val => console.log(val));
  const v2 = await testAsync2();
  console.log(v2);
  console.log("test end");
}

test()
var promise = new Promise((resolve, reject) => {
  console.log("promise start");
  resolve("outside-promise");
});
promise
  .then(val => console.log(val) );
console.log("Final line")

// output
// > "test begin"
// > "执行testAsync0"
// > "执行testAsync1"
// > "执行testAsync2"
// > "promise start"
// > "Final line"
// > "hello async0"
// > "outside-promise"
// > "hello async1"
// > "hello async2"
// > "test end"
```