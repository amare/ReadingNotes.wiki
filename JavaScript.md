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