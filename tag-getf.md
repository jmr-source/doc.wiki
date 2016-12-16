# <div align="center">getf - 格式化获取变量</div> #

&lt;getf&gt;
<pre>
得到变量值格式化字符串。
底层是调用java的方法MessageFormat.format(String pattern, Object... arguments)
</pre>

#### 说明 ####

<pre>
得到变量来替换掉字符串中占位符。占位符为{0}、{1}、...、{n}
</pre>

#### 属性 ####

<pre>
<b>values（必须）</b>
指定变量，可填写多个变量，每个变量用","隔开
</pre>

<pre>
<b>valueScope（可选）</b>
变量的作用域

<b>属性</b>
context:从context中得到变量（默认）
session:从session中得到变量
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 format/getf/getf

#### 实例 ####

getf的用法和get类似，可以参考get的使用方法：<a href="tag-get.html">get标签</a>。不同于get，getf不仅可以同时使用一到多个变量，而且可以使用站位符拼接内容，用法上更加灵活。

![](image/tag_getf1.png)

<pre>
运行结果：
</pre>

![](image/tag_getf2.png)
