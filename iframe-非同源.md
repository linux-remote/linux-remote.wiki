子 iframe 仿问 父级：`window.parent` 会仿问到很少属性和方法。其中包括 `location` 可操作。仿问其它属性直接报错。

父级 仿问 子 iframe `iframeDom.contentWindow` 限制跟 子 iframe 仿问 父级 一样。



## MDN
脚本试图访问的框架内容必须遵守同源策略，并且无法访问非同源的window对象的几乎所有属性。同源策略同样适用于子窗体访问父窗体的window对象。跨域通信可以通过window.postMessage来实现。

https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/iframe