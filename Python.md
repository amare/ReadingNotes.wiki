# Quick Navigation
* [装饰器](#decorator)
* [语法糖](#语法糖)
* [碎片](#碎片)

## [decorator](https://foofish.net/python-decorator.html)
装饰器的作用就是**为已经存在的对象添加额外的功能**。它经常用于有切面需求的场景，比如：插入日志、性能测试、事务处理、缓存、权限校验等场景。有了装饰器，我们可以抽离出大量与函数功能本身无关的雷同代码到装饰器中并继续重用。在下面这个例子中，函数进入和退出时，被称为一个`横切面`，这种编程方式被称为面向切面的编程。
```python
def log(func):
    def wrapper(*args, **kw):
        print('call %s():' % func.__name__)
        return func(*args, **kw)
    return wrapper

def foo():
    print('i am foo')

foo = log(foo)
foo()         
```
### 使用@语法糖
```python
def log(func):
    def wrapper(*args, **kw):
        print('call %s():' % func.__name__)
        return func(*args, **kw)
    return wrapper

@log
def foo():
    print('i am foo')

foo()         
```
### 带参数的装饰器
```python
def use_logging(level):
    def decorator(func):
        def wrapper(*args, **kwargs):
            if level == "warn":
                logging.warn("%s is running" % func.__name__)
            elif level == "info":
                logging.info("%s is running" % func.__name__)
            return func(*args)
        return wrapper

    return decorator

@use_logging(level="warn")
def foo(name='foo'):
    print("i am %s" % name)

foo()
```
### 保留函数的元信息，比如函数的docstring、__name__、参数列表
```python
import functools

def logged(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print func.__name__      # 输出 'foo'
        print func.__doc__       # 输出 'i am docstring of foo'
        return func(*args, **kwargs)
    return wrapper

@logged
def foo(x):
   """i am docstring of foo"""
   return x + x * x
```
### 类装饰器
```python
class Foo(object):
    def __init__(self, func):
        self._func = func

    def __call__(self):
        print ('class decorator runing')
        self._func()
        print ('class decorator ending')

@Foo
def bar():
    print ('bar')

bar()
```
### 多个装饰器
执行顺序是从里到外，最先调用最里层的装饰器，最后调用最外层的装饰器。
```python
@a
@b
@c
def f ():
    pass

# 等效于 f = a(b(c(f)))
```
[装饰器 - 廖雪峰](https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/0014318435599930270c0381a3b44db991cd6d858064ac0000)


## 语法糖
### with...as
```python
with expression as variable:
    with-block
```
等价于
```python
try:
    __enter__()
    with-block
finally:
    __exit__()
```
1. 首先执行expression里面的__enter__函数，它的返回值会赋给as后面的variable，想让它返回什么就返回什么，只要你知道怎么处理就可以了，如果不写as variable，返回值会被忽略。
2. 然后，开始执行with-block中的语句，不论成功失败(比如发生异常、错误，设置sys.exit())，在with-block执行完成后，会执行expression中的__exit__函数。  

[with...as的用法](https://blog.csdn.net/qiqicos/article/details/79200089)


## 碎片
### package和module区别？
- module - 在Python中，一个`.py文件`就称之为一个模块
- package - 为了避免模块冲突，将多个模块组织到目录中，这个目录成为包，且必须包含一个`__init_.py文件`

### 引用传递/值传递？
- 对于可以修改的对象，如列表和字典，函数的参数传递方式是引用传递。
- 对于不能修改的对象，包括字符串、一般变量和元组（元组本来就不能修改），参数传递的方式是值传递。如果确实需要修改该对象的值，可以利用函数的返回值进行修改。