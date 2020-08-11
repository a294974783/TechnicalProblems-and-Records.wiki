Welcome to the record-duoduo wiki!
测试

- **前端基本**
    - **[addEventListener](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener)监听器的所有[触发事件](https://developer.mozilla.org/zh-CN/docs/Web/Events)、 [querySelector](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/querySelector)**
    - [**hasOwnProperty**](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty)只拿自己定义的属性，忽略掉那些从原型链上继承到的属性
    - [**for in 拿下标， for of 拿值**](https://www.jianshu.com/p/ee21c4c86d5d)
        - for in得到对对象的key或数组,字符串的下标
    - **link与@import区别**
        - import可以用在css，而link不能 [http://www.divcss5.com/rumen/r431.shtml](http://www.divcss5.com/rumen/r431.shtml)
        - import会增加HTTP请求 [https://www.cnblogs.com/xuqw/p/11794612.html](https://www.cnblogs.com/xuqw/p/11794612.html)（此链接包括媒体查询的属性）

- **文档对象模型 (DOM)**
    - Element元素宽度
        - `[Element.clientWidth](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/clientWidth)` 包括内边距(padding)、但不包括边框(border)、外边距 margin 和竖直方向滚动条(scrollbar)（如果存在的话）
        - `[Element.scrollWidth](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/scrollWidth)` 同上之外，它还可以包括伪元素的宽度，例如::before或::after。 如果元素的内容可以适合而不需要水平滚动条，则其scrollWidth等于clientWidth

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2670357-e498-4d9d-aa8c-24938d3d023f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2670357-e498-4d9d-aa8c-24938d3d023f/Untitled.png)

            clientWidth和scrollWidth共用此图

        - `[Element.offsetWidth](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLElement/offsetWidth)`包含内边距(padding)、边框(border)、竖直方向滚动条(scrollbar)（如果存在的话）

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e95c79b9-28e1-4822-9011-7dfb69d2685e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e95c79b9-28e1-4822-9011-7dfb69d2685e/Untitled.png)

        - `[Window.innerWidth](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/innerWidth)` 窗口的内部宽度，包含垂直滚动条

            ```jsx
            // 返回视口的宽度
            var intFrameWidth = window.innerWidth;

            // 返回一个框架集内的框架的视口宽度
            var intFrameWidth = self.innerWidth;

            // 返回最近的父级框架集的视口宽度
            var intFramesetWidth = parent.innerWidth;

            // 返回最外层框架集的视口宽度
            var intOuterFramesetWidth = top.innerWidth;
            ```

        - `[Window.outerWidth](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/outerWidth)` 整个浏览器窗口的宽度，包括侧边栏（如果存在）、窗口镶边（window chrome）和调正窗口大小的边框（window resizing borders/handles）
        - 如果需要获取除去滚动条和边框的窗口宽度，请使用根元素 <html> 的clientWidth 属性。`document.querySelector('html').clientWidth`
        - [JS,Jquery获取各种屏幕的宽度和高度](https://www.cnblogs.com/fuyuanming/articles/5453756.html)
- **VS Code记录（含快捷键）**
    - 触发建议 默认快捷键是“ctrl+space”，window系统会快捷键冲突，因为可以自定义修改，我现在改为“alt+/”
    - 删除行 "ctrl+shift+k"

        [data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmsAAAAcCAIAAACxlm/jAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAATiSURBVHhe7d0xaxxHGMZxfYh8B/sz5COkT5FSTXAjFSmMVDjF4SaoSkBSEVBUBKmxBSos0oQ0sYJADiZERYhOBO5AiY9IuiSIWBicf+6dG9YzK25nd1aW2efHcMzO7r4zUvN49hZr7kpERETSzb0WERGRdEpQERGROpSgIiIidShBRUTeAefn58PhcJADdajm6laTcfZAq4upUTyJElRE5LYjBk5PT8fj8V85UIdq1aMl7+yBVheTWjyVElRE5LZjL5U3wKhGTVd9luyzB1pdTFLxVBkS9N7Xv8x9/B3tgy9+evjkN9//599Xdpb+H+OXfNop2jc//8mp38cv73564K8s4i4a48W7rDHiLhIR6YbBYOACIR9quuqztDF7oNXFVC+eKk+Ckmpkp31y+Pm3A/offXlkQUjfEtROvffJ988Hf3MjfQtFOlYKFqsM+stERDqujQxrNbRStbqY6sVT3XSC0ghIYpJtqGWn5ajtSolMgpMr412piEhnXRcbOzs7H07t7+8Ph8PV1dXRaOROT+3t7R0dHbmDqYah5adeXFxkXmZnxJ2bYMbl5WVO0beL+QRX2gVFTRbDRBsbG9bnx+/1esFvoHrxVDeaoIzwSXv07AWpScc/6Q12ogSqPysi0nGlGUZawB1MNEzQs7Oz9fX1y8tLdzxVGlorKyvFieIE9Yqrqp6g/X5/c3PTHRSULsYSlOLBL8TExXO50QS98+CALSZhWdr8Y1v/INeSNW42r4hIR1TJMIKK7SBbvfn5eQuVra0tDkms7AlKzWCrxwgz2gIsxljP9vY213Alg1hbW7NOnHPxYlITlAWUxifi4rk0TVB77hokHI1B8rI0QRmxe+1FIVpxr2mDVLDnul7xYa+ISKfEsfH/89Boz1fc7dHxiZI9QUFxi2o7JMDscS6zE+2MW4Jyqrgq1syVkzveEC8mKUGXlpaCf08UxcVzeQtvEtn3oNwYJ6iPTyWoiIgXx8bMBGVb5uNtZoLu7u4Sh0WMuHPXJCiYjtS0nCYX/XpsutoJSoq7RUwdHh66c9cn6MLCQvwzmmLxvPIkqE/NmQlKBLIN5ZTFZLFxwQ/98fuf/Xj/cZ9DJaiIiIljo/ShZe0ENUl7UI8ZWQxyJahJfYrLp39xKRAXzyVzglpqzkxQ+74z3oOa0rBUgopIZ8WxQSD1ej0fWpZhXU5QOlSOX8RFXDyXpglqKUi80dg+0qzPYJygRCCNERL0zoODp8cXDNIePXvhH+2iNCxLB0VEuqA0wyxEg3dz6MxP3yRqL0HJKpsXNnXFBGWc5fnVevFiaiQoWIN9HWuHJi6eS9MEtfdmCTYSzl4Usj65aDvLYA/qb+FKn6D3H/c59LeUhiX3+s2riEinxLHRXPVcaWP2QKuLqV48VdMEJecItoeT/8yPBPXfYhJ4FoQ0OrZVtQTlkFu+enrKp531gxaQdqMlKJ9WhGa3i4h0DRlwcXHhAiEHqiWFVt7ZA60uJql4qgzfg4qISKuGE7lijDpW0FWfxS7ONXug1cWkFk+lBBURue3OJ38R8/j4+NccqEO1pD8olnH2QKuLSS2eSgkqIvIOGI1GJycnREJz1KGaq1tNxtkDrS6mRvEkSlAREZE6lKAiIiJ1KEFFRETqmLsSERGRdEpQERGROpSgIiIi6a6u/gObbzJy1Mm5PwAAAABJRU5ErkJggg==](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmsAAAAcCAIAAACxlm/jAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAATiSURBVHhe7d0xaxxHGMZxfYh8B/sz5COkT5FSTXAjFSmMVDjF4SaoSkBSEVBUBKmxBSos0oQ0sYJADiZERYhOBO5AiY9IuiSIWBicf+6dG9YzK25nd1aW2efHcMzO7r4zUvN49hZr7kpERETSzb0WERGRdEpQERGROpSgIiIidShBRUTeAefn58PhcJADdajm6laTcfZAq4upUTyJElRE5LYjBk5PT8fj8V85UIdq1aMl7+yBVheTWjyVElRE5LZjL5U3wKhGTVd9luyzB1pdTFLxVBkS9N7Xv8x9/B3tgy9+evjkN9//599Xdpb+H+OXfNop2jc//8mp38cv73564K8s4i4a48W7rDHiLhIR6YbBYOACIR9quuqztDF7oNXFVC+eKk+Ckmpkp31y+Pm3A/offXlkQUjfEtROvffJ988Hf3MjfQtFOlYKFqsM+stERDqujQxrNbRStbqY6sVT3XSC0ghIYpJtqGWn5ajtSolMgpMr412piEhnXRcbOzs7H07t7+8Ph8PV1dXRaOROT+3t7R0dHbmDqYah5adeXFxkXmZnxJ2bYMbl5WVO0beL+QRX2gVFTRbDRBsbG9bnx+/1esFvoHrxVDeaoIzwSXv07AWpScc/6Q12ogSqPysi0nGlGUZawB1MNEzQs7Oz9fX1y8tLdzxVGlorKyvFieIE9Yqrqp6g/X5/c3PTHRSULsYSlOLBL8TExXO50QS98+CALSZhWdr8Y1v/INeSNW42r4hIR1TJMIKK7SBbvfn5eQuVra0tDkms7AlKzWCrxwgz2gIsxljP9vY213Alg1hbW7NOnHPxYlITlAWUxifi4rk0TVB77hokHI1B8rI0QRmxe+1FIVpxr2mDVLDnul7xYa+ISKfEsfH/89Boz1fc7dHxiZI9QUFxi2o7JMDscS6zE+2MW4Jyqrgq1syVkzveEC8mKUGXlpaCf08UxcVzeQtvEtn3oNwYJ6iPTyWoiIgXx8bMBGVb5uNtZoLu7u4Sh0WMuHPXJCiYjtS0nCYX/XpsutoJSoq7RUwdHh66c9cn6MLCQvwzmmLxvPIkqE/NmQlKBLIN5ZTFZLFxwQ/98fuf/Xj/cZ9DJaiIiIljo/ShZe0ENUl7UI8ZWQxyJahJfYrLp39xKRAXzyVzglpqzkxQ+74z3oOa0rBUgopIZ8WxQSD1ej0fWpZhXU5QOlSOX8RFXDyXpglqKUi80dg+0qzPYJygRCCNERL0zoODp8cXDNIePXvhH+2iNCxLB0VEuqA0wyxEg3dz6MxP3yRqL0HJKpsXNnXFBGWc5fnVevFiaiQoWIN9HWuHJi6eS9MEtfdmCTYSzl4Usj65aDvLYA/qb+FKn6D3H/c59LeUhiX3+s2riEinxLHRXPVcaWP2QKuLqV48VdMEJecItoeT/8yPBPXfYhJ4FoQ0OrZVtQTlkFu+enrKp531gxaQdqMlKJ9WhGa3i4h0DRlwcXHhAiEHqiWFVt7ZA60uJql4qgzfg4qISKuGE7lijDpW0FWfxS7ONXug1cWkFk+lBBURue3OJ38R8/j4+NccqEO1pD8olnH2QKuLSS2eSgkqIvIOGI1GJycnREJz1KGaq1tNxtkDrS6mRvEkSlAREZE6lKAiIiJ1KEFFRETqmLsSERGRdEpQERGROpSgIiIi6a6u/gObbzJy1Mm5PwAAAABJRU5ErkJggg==)

- **[Emmet语法](https://www.cnblogs.com/Arunoido/p/10753873.html)**
- [**Flex布局**](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)