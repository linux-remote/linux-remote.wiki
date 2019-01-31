## 同源
iframe 同源， 跟直接引用一样，非常危险。
## 非同源
子 iframe 仿问 父级：`window.parent` 会仿问到很少属性和方法。其中包括 `location` 可操作。仿问其它属性直接报错。

父级 仿问 子 iframe `iframeDom.contentWindow` 限制跟 子 iframe 仿问 父级 一样。

两个相同域名的 iframe 互相仿问限制也一样。

不安全之处: iframe 可以改变 当前路由。
`window.parent.location.href = '/abd';`

_注：非同源包括只端口不同的域。_
## 沙箱
使用 sandbox 有 iframe 有 JS 会报错。
使用 sandbox = "allow-scripts" 允许执行脚本。
使用 sandbox = "allow-scripts"  `window.parent.location` 会报错。
两个相同域名的 iframe 互相操作， 只要一个设置了 sandbox = "allow-scripts" `window.parent.location` 会报错。
## 最终策略
使用非同源 URL + sandbox = "allow-scripts"

## MDN

https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/iframe

