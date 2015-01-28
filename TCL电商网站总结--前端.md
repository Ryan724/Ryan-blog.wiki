-----

##前端都做什么
1.  处理业务数据(JS)
2.  画界面（HTML,CSS,JS）
##我们怎么去做的这两件事情的
> - 提取可以复用的界面成为组件-----组件
> - 业务上的处理逻辑
> - 借用大量的第三方框架（`jquery`,`handlerbars`,`uri`,`Math.uuid`....）

_这些代码都是通过**[seaJs](http://seajs.org/docs/)**来组织_
###UIFrame框架
它是Alare的衍生品，这是一个写界面组件的框架，界面组件的目的就是为了将一个网站公共的界面部分提取出成一个个可以复用的界面组件。使用组件以提高开发效率(避免重复造轮子)。
         基础设施都是借(chao)鉴(xi)Alare框架基础实现[戳>进>来](https://github.com/aralejs/widget/wiki/Base-&-Widget-%E5%85%A5%E9%97%A8%E6%95%99%E7%A8%8B)，目的是为了制造Widget，
 >   Widget 是 UI 组件的基础类, 约定了组件的基本生命周期. 继承自 Base, 拥有 Base 的一切功能外, 还提供了其他一些通用功能. Widget 组件具有四个要素: 描述状态的 attribute 和 property, 描述行为的 event 和 method.
 
 有一套完整的生命周期, 控制着组件从创建, 到正式渲染, 再到销毁的整个过程.
UIFrame和Alare不同的是，它有自己的一套UI组件,工具组件！
###seaJs帮助我们做了什么
_**帮助我们处理组件加载和管理**_
首先看下传统情况下我们用script标签怎么加载一个js文件的
![Alt text](https://raw.githubusercontent.com/Ryan724/Ryan-blog/master/image/%E4%BC%A0%E7%BB%9F%E5%8A%A0%E8%BD%BD.png)
**所带来的问题**：
1. 很长的script列表
2.  复杂的依赖关系
java用import解决，js怎么解决
####Seajs基本用法
- 通过define定义模块
一个js文件就是一个模块。
`a.js`
```javascript	
	define(function(){
			console.log("Hello Seajs");
	});
```
- 通过use使用模块
```html
	<script>
			seajs.use("../a.js")
	</script>
```
[API 快速参考](https://github.com/seajs/seajs/issues/266)
#####依赖管理
传统的js
```javascript
//a.js
function f1(){
	console.log("hi seajs");
}
//b.js
function f2(){
	f1();
}
//c.js
function f3(){
	f2();
}
```
依赖无法得知。
看c.js 的代码也看不明白f2到底是那个js中的。
使用seaJs后
```javascript
//a.js
define(function(require,exports,module){
	export.test=function(){
			console.log("hi seajs");
	}
});
//b.js
define(function(require,exports,module){
var a= require("a.js");
	export.test=function(){
		a.test();
	}
});
//c.js
define(function(require,exports,module){
	var b= require("b.js");
	b.test();
});
```
依赖一目了然。
通过require可以清楚看出依赖关系

###组件
####什么是组件
> - 从面向对象角度可以将组件理解成为一个类，是对有共同特征的事物的抽象，实现一定的功能。可以在组件中可以定义变量，定义方法，定义提供外界访问的接口。
> - 这里的组件UIFrame基础上出来的组件，也有自己编写的工具组件等...

####组件的分类
> - 		工具组件：数据校验，唯一码生成组件，上传组件等
> -		功能组件：表格组件，按钮组件，菜单组件，弹出框组件等等
> -		业务组件：页面头，尾组件，物流查询组件等等
####组件架构图
![Alt text](https://raw.githubusercontent.com/Ryan724/Ryan-blog/master/image/%E7%BB%84%E4%BB%B6%E6%9E%B6%E6%9E%84.png)

组件特点：
1. 通过seajs语法来定义组件，组件中定义提供给外界的访问接口
2. 业务组件在基础组件上开发
3. 组件之间可以相互依赖。
####组件的开发
#####组件目录结构（标准的UIFrame组件）
一个业务组件基本上包括:js,tpl，css，img四部分。组织结构如下图所示：
![Alt text](https://raw.githubusercontent.com/Ryan724/Ryan-blog/master/image/%E7%BB%84%E4%BB%B6%E7%9B%AE%E5%BD%95.png)
example.html用来**测试组件**的
example.jpg是组件的**实现效果**
gridpage.js是构建**组件的核**心，从基础组件扩展而来，通过加载数据，渲染页面实现组件。
gridpage.tpl  组件的**模板**
gridpage.css 组件**样式**
bg_cart_table_header.gif 组件样式**所需图片**
#####开发组件的js模块
**加载依赖**
```javascript
define(function(require, exports, module) {
			require('../theme/default/css/gridpage.css');
			var Grid = require("grid");
			var RmGridFormat=require("./RmGridFormat");
			var gridpage_tpl = require("./gridpage.tpl");
			var $ = require("$");
			var RmPub = require("rmpub");
			$ = require("jquery.pagination")($);
			var Math = require("math.uuid");
			.........
		}
```
   上述代码引入了一个基本的表格组件需要依赖基础组件，模板和css样式。
**扩展widget组件**
下图是widget的生命周期
![Alt text](https://raw.githubusercontent.com/Ryan724/Ryan-blog/master/image/widget.png)
>   widget.js是组件开发的核心组件任何组件都直接或者间接的调用此组件进行绘制页面，该组件引用了handlebars组件实现对组件模板的加载数据的装配，该组件主要包括初始化公共参数，初始化特有参数，加载数据，把组装好的元素渲染到页面中，绑定事件监听。

 **加载数据，渲染界面**	
1.  template使用组件的tpl文件
2. 前台数据： 调用页面使用attrs定义json格式的前台数据.
    后台数据：由于gridpage的重写了widget的loadData方法，使用ajax异步请求到后台请求数数据。
3. 前后台的数据组装到widget对象的prop属性当中
4. 编译模板，将数据插入模板当中
```javascript
	var template = this.compile(this.template);
	this.element = $(template(this.prop));
```
5. 将组装好的模板挂载到相应节点
```javascript
 parentNode.html(this.element);
```
		
####给界面怎么添加组件
两种方式：
1.使用`data-widget`属性 
	 >  每个页面会引进`<script src="sea.js" data-config="global.js" data-main="main.js"></script>` main.js当中会加`seajs.use(['api','layout','autoRender','const'])`自动引用几个模块 ，其中autoRender组件负责解析data-widget属性，寻找组件库中相应的组件进行加载

2.js代码里指定添加位置
			例如，form组件中给renderTo设值
##Q&A




------
**问：TCL电商网站是做什么的？**

答：综合各个渠道销售（线上京东，淘宝等，线下直营店，加盟店），统一审批，发货！

**问：我做了哪些部分？**

答：  主要从两方面说：
1. UIFrame框架的维护
> - 框架优化
> - 组件开发

2. 零售业务销售模块
> - 包括前台界面实现
> - 前端数据控制【组织，校验，精度】
> - 订单的增删改查