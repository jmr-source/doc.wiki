# <div align="center">xml:elseif - xml判断</div> #

&lt;xml:elseif&gt;
<pre>
判断Xml语句块
</pre>

#### 说明 ####

<pre>
在&lt;xml:if&gt;或者&lt;xml:elseif&gt;后使用，当前面的判断不成立时，进入当前判断。
</pre>

<pre>
<b>test（必须）</b>
前面的xml:if或者xml:elseif判断不成立，则进入判断。
使用Xpath判断条件，判断结果成立，则运行xml:elseif块内的代码，否则不运行。

<b>符号</b>
=:等于
!=:不等于
and:与
or:或
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 xml/elseif/elseif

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

设置变量book1

![](image/tag_xml_elseif1.png)

* 如果book的price小于30，输出：I want to buy Harry Potter.
* 如果book的price小于40，输出：I want to borrow Harry Potter.
* 否则输出：Change book to see.

![](image/tag_xml_elseif2.png)

<pre>
运行结果
</pre>

![](image/tag_xml_elseif3.png)
