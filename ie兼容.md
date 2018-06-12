#### 基本语法

- 将所有的 style=“{{someCss}}” 替换成为 ng-style  style=“” 在IE9-11均不兼容
- 将所有的 type =“{{}}” 替换成为 ng-attr-type   type=“” 会被IE提前处理，angular解析器拿不到正确的代码
- 将所有的 value=“{{}}” 替换成 ng-attr-value
- 将所有的 placeholder 替换成为 ng-attr-placeholder 
- 需要在html标签上添加id=”ng-app”和class=”ng-app:APPNAME”, 一个标准的ng-app的标签应该是：(app名为myapp为例)

~~~~
##注意下面的“HTMLTAG”必须是合法的html标签，永远不要使用自定义标签(ng-view改成<div ng-view>)，否则依然不兼容IE
<html xmlns:ng="http://angularjs.org">
......
<HTMLTAG ng-app="myapp" class="ng-app:myapp" id="ng-app">
   ....
</HTMLTAG>
.....
</html>
~~~~

#### polyfill 
为了让IE兼容标准的json和html5的标签，需要加两个polyfill, json2(json3也可以)和html5shiv

~~~~
<script src="http://cdnjs.cloudflare.com/ajax/libs/html5shiv/3.6.2pre/html5shiv.js"></script>
<script src="http://cdnjs.cloudflare.com/ajax/libs/json2/20121008/json2.js"></script>
~~~~

以上是网上随便找的cdn的地址，建议将两个js打包到自己的cdn或者服务器上


### 其他


- IE8想兼容的话必须将angular版本降级到1.2.x 从1.3开始angular官方放弃了对Ie8的兼容的兼容
- 如果想要兼容低版本的IE还想要有angular这种框架特性的话可以了解一下[avalong](http://avalonjs.coding.me/)这个框架可以兼容到IE6而且更加轻量级，作者是个中国人——去哪儿的前端架构师司徒正美。





