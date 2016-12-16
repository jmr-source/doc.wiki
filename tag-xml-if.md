# <div align="center">xml:if - xml判断</div> #

&lt;xml:if&gt;
<pre>
判断Xml语句块
</pre>

#### 说明 ####

<pre>
通过Xpath表达式，判断语句快是否执行，可以配合&lt;xml:elseif&gt;和&lt;xml:else&gt;标签使用
</pre>

#### 属性 ####

<pre>
<b>test（必须）</b>
使用Xpath判断条件，结果成立，则运行xml:if块内的代码，否则不运行。

<b>符号</b>
=:等于
!=:不等于
and:与
or:或
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 xml/if/if

## 判断规则 ##

使用Xpath表达式判断Xml。在test中，输入Xpath表达式，表达式成立，则执行xml:if块内的内容，不成立，则跳过或者进入下个判断语句快（如&lt;xml:elseif&gt;或&lt;xml:else&gt;）。

常用判断符号
<pre>
=:等于
!=:不等于
and:与
or:或
&gt;:大于
&gt;=:大于等于
&lt;:小于
&lt;=:小于等于
</pre>

XPath 是一门在 XML 文档中查找信息的语言。XPath 可用来在 XML 文档中对元素和属性进行遍历。

关于Xpath表达式，请点击参考：<a href="http://www.w3school.com.cn/xpath/">Xpath教程</a>。

<pre>这是一个xml文件</pre>

![](image/tag_xml_add1.png)

我们将它添加到我们的模型后。

![](image/tag_xml_add2.png) 

(添加Xml模型的方法请参考：<a href="model-xml.html">转换xml模型</a>)

在模板中，我们选择这个模型，以便我们能提示出对应的内容。
![](image/tag_xml_add3.png)

我们先使用xml标签得到这个Xml对象

![](image/tag_xml_add4.png)

关于Xml标签的使用方法请参考：<a href="tag-xml.html">xml标签</a>

我们分别设置变量book1和book2，并使用2个if判断

* 如果book1的title值等于Harry Potter，则输出This book is Harry Potter。
* 如果book1的title值等于Harry Potter并且price小于30，则输出I want to buy Harry Potter。

![](image/tag_xml_if1.png)

<pre>
运行结果
</pre>

![](image/tag_xml_if2.png)

## trim的用法 ##

判断是否保留输出值的前后空白字符，默认false，也就是说原样输出所有字符。

此例中，我们得到book2的title值，它的值是" Learning XML "，前后都有空格。我们做以下操作：

![](image/tag_xml_if3.png)

<pre>
运行结果
</pre>

![](image/tag_xml_if4.png)