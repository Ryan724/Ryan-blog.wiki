#dialog 使用规范

## dialog怎么用：
每个要使用文件的js文件的define中引入，添加配置，new实例的时候传入配置参数。
**使用实例代码**：
```javascript烦烦烦
  var btns=[{
             name:"300s",
             type:"text",
             id:"text",
             eventName:"seconds:start"
         },{
             name:"继续工作",
             type:"grey_btn",
             id:"mmmmmm",
             eventName:"click:canc"
        }];
            var dialogArgs={
                "title"      : " ",
                "icon"       : "sigh",//sigh,message,email,video,success,task
                "content"    : "您已经工作1个多小时了，完成两项工作任务，清稍事休息10分钟，劳逸结合，在开始新工作吧！",
                "buttons"    : btns,
                "isDrag"     : true,
                "moveDown"   : true,
                "simpleModal":{"modal":true,"maxWidth":500},
                // "position"   :"right_bottom"
            };
            if(!this.dialogView){
            	this.dialogView=new BSDialogView({config:dialogArgs});
            }
            this.listenTo(this.dialogView,"seconds:start",function(seconds){
				var interval = setInterval(function(){
					seconds--;
					this.dialogView.$(".text_span").text(seconds+"s");
					if(seconds==0) clearInterval(interval)
				}, 1000);  
            });
       		dialogView.trigger("seconds:start",300);
            this.listenTo(this.dialogView,"click:canc",function(e){
                this.dialogView.close();
                this.dialogView=null;
            });
```
最终显示：....

配置参数：

  `icon`:*（string）* dialog类型决定是否有图标，以及图标类型,默认为`common`,`common`普通类型,不带图标
  其他可选项`sigh`,`message`,`email`,`video`,`success`,`task`
  `title`:*(string)* 设置dialog的头，可以使文字，空格

  `content`:*(string/object)* dialog内容，支持字符串和View类型

  `buttons`:*(object:{})* 设置dialog底部按钮组，默认为空。需要传入数组类型参数，每项为一个btn对象，现在支持设定：`name`、`id`、`type`、`eventName`

  `isDrag`:*(Boolean:true)* 是否支持拖拽

  `moveDown`:*(Boolean:false)*向下移动，从目标位置上方100px，渐变移动到目标位置

  `position`:*(string)*dialog出现在界面的位置，现在只支持`right_bottom`,不设置出现在屏幕可视区域中心

   `simpleModal`:*(object)*对蒙版的配置，现在支持配置参数：`modal`,`minWidth`,`maxWidth`,`minHeight`,`maxHeight`
  


##dialog中的事件
####buttons的事件
btn参数eventsName,描述事件名称，我们在检测到某个按钮click事件后，trigger相应事件名称的回调函数。传入事件对象和自身两个参数。
当buttons 的type为text的时候，支持文字，类似demo当中的`300s`
在调用dialog的地方ListenTo这个dialog这个实例对象
####content中的事件
取contentView的对象，在调用的地方ListenTo这个contentView这个实例对象