## 同源
iframe 同源， 跟直接引用一样，非常危险。
## 非同源
子 iframe 仿问 父级：`window.parent` 会仿问到很少属性和方法。其中包括 `location` 可操作。仿问其它属性直接报错。

父级 仿问 子 iframe `iframeDom.contentWindow` 限制跟 子 iframe 仿问 父级 一样。<br>
两个相同域名的 iframe 互相仿问限制也一样。

不安全之处: iframe 可以改变 当前路由:<br>
`window.parent.location.href = '/abd';`

### 非同源方式
- 不同端口: 需要后端开新端口，不好
- blob URL: 生成的URL 为 `blob:` + 当前域名，怕有兼容性问题。还会生成缓存，需要手动清除。还得加载 URL。
- data URL: 快，不用加载。没啥毛病。

## 沙箱
使用 sandbox 有 iframe 有 JS 会报错。

使用 sandbox = "allow-scripts" 允许执行脚本。

使用 sandbox = "allow-scripts"  `window.parent.location` 会报错。

两个相同域名的 iframe 互相操作， 只要一个设置了 sandbox = "allow-scripts" `window.parent.location` 会报错。

## 最终策略
使用: **非同源 data URL** + **sandbox = "allow-scripts"**

## MDN

https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/iframe

