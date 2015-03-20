
@(JS)[笔记]

##npm是什么？
  > npm有两层含义。一层含义是Node.js的开放式模块登记和管理系统，[网址](http://npmjs.org)。另一层含义是Node.js默认的模块管理器，是一个命令行下的软件，用来安装和管理node模块。 [来自阮一峰](http://javascript.ruanyifeng.com/nodejs/npm.html#toc1)
 
 npm的背后，是基于couchdb一个数据库，详细记录了每个包的信息，包括作者、版本、依赖、授权信息等。它的一个很重要的作用就是：将开发者从繁琐的包管理工作（版本、依赖等）中解放出来，更加专注于功能的开发。[chyingp ](http://www.cnblogs.com/chyingp/p/npm.html)
我的理解就是，npm就是资源池的管理器，你可以给这个池子里面通过npm添加资源，也可以通过npm来获取池子里面的资源

##npm的安装、卸载、升级、配置

##npm的使用：package的安装、卸载、升级、查看、搜索、发布

**npm install -gd [package name]**

**npm update  [package name]，npm uninstall  [package name]**

**npm list, npm -g list**

**npm search**

**npm run** 
 
>- 用来前端文件，压缩，合并等

**npm link**

>- 为了理解npm link，请设想这样一个场景。你开发了一个模块myModule，目录为src/myModule，你自己的项目myProject要用到这个模块，项目目录为src/myProject。每一次，你更新myModule，就要用npm publish命令发布，然后切换到项目目录，使用npm update更新模块。这样显然很不方便，如果我们可以从项目目录建立一个符号链接，直接连到模块目录，就省去了中间步骤，项目可以直接使用最新版的模块
>- 避免依赖文件修改，重复publish 和 update

**npm publish**

> 设定个人信息， 申请用户名  （这些存在~/.npmrc文件之中）
> npm模块遵循CommonJS规范，
> 须有package.json，最好再来一个README。md说明文本
> 在文件夹中 npm publish

##package.json：包描述信息

描述name,version， dependencies, devDependcies等等

```javascript
{
  "name": "keyutils",
  "files": ["keyutils.js","keyutils.min.js"],
  "author":{
			"name":"Ryan724",
			"email":"zhengpj3@gamil.com"
			},
  "version": "0.1.0",
  "description": "JavaScript针对键盘事件监听处理的工具库",
  "license": "MIT",
  "devDependencies": {
    "grunt": "~0.4.1",
    "grunt-contrib-jshint": "~0.6.3",
    "grunt-contrib-uglify": "~0.2.1",
    "grunt-contrib-requirejs": "~0.4.1",
    "grunt-contrib-copy": "~0.4.1",
    "grunt-contrib-clean": "~0.5.0",
    "grunt-strip": "~0.2.1"
  },
  "dependencies": {
    "express": "3.x"
  }
}
```


[^CouchDB]:它是一个使用JSON作为存储格式，JavaScript作为查询语言，MapReduce和HTTP作为API的NoSQL数据库。