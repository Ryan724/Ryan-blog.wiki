```javascript
     weixinTitle(title){
       //微信缺少对document.title的监听；当修改后加载iframe;强制iframe重新监听下document.title是否修改
        document.title =title;
        let body = document.getElementsByTagName('body')[0];
        let iframe = document.createElement("iframe");
        iframe.setAttribute("src","./");
        iframe.style.visibility = "hidden";
        iframe.addEventListener('load', function() {
          setTimeout(function() {
             try{
                iframe.removeEventListener('load');
                document.body.removeChild(iframe);
              }catch(e){
                document.body.removeChild(iframe);
              }
            }, 0);
          });
        document.body.appendChild(iframe);
      }
```