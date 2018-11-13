
## npm
### npm init
在本地目录下初始化一个[`package.json`](http://javascript.ruanyifeng.com/nodejs/packagejson.html)文件
### npm install
#### npm install(in package directory, no arguments)
安装`package.json`文件内所有的依赖库，指定`--production`选项时不会安装`devDependencies`开发依赖库。
#### npm (un)install nyc --save-dev
本地安装nyc，并把包的信息(移除)添加`package.json`的`devDependencies`字段的内容。  
本地安装意味着包将被安装在当前目录的`./node_modules`文件夹下，通过require()的方式引入项目中node_modules目录下的模块。
#### npm (un)install nyc --save
本地安装nyc，并把包的信息(移除)添加`package.json`的`dependencies`字段的内容。
#### npm install -g nyc
全局安装nyc，全局安装意味着包安装在`/usr/local/lib/node_modules/`下，且在`/usr/local/bin/`下建立可执行文件的软链，用户可直接该组件支持的命令。

## jasmin
### [configuration](https://jasmine.github.io/setup/nodejs.html)
```json
"random": false      // 禁止按照随机的方式执行specs
```