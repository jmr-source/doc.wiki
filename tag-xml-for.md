# <div align="center">xml:for - xml循环迭代</div> #

&lt;xml:for&gt;
<pre>
循环遍历Xml节点
</pre>

#### 说明 ####

<pre>
遍历子Xml节点，使用Xpath表达式得到需要遍历的节点。
</pre>

#### 属性 ####

<pre>
<b>select（必须）</b>
使用Xpath表达式得到Xml循环的节点
</pre>

<pre>
<b>var（必须）</b>
存储集合的遍历对象
</pre>

<pre>
<b>status（可选）</b>
设置变量，存储循环信息
符号    描述
<b>count</b>   循环总次数
<b>index</b>   当前循环索引
<b>isFirst</b> 当前循环是否为头索引
<b>isLast</b>  当前循环是否为尾索引
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>

<pre>
<b>delimiter（可选）</b>
循环输出之间的分隔符
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 xml/for/for

## 循环规则 ##
select属性中，使用Xpath表达式得到被遍历的Xml节点，在var属性中，设置遍历的对象。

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

得到需要遍历的父节点bookstore，并设置为新变量。

![](image/tag_xml_for1.png)

$bookstore/book，得到名为book的所有节点集合，并设置遍历对象each，循环输出book的title值。

![](image/tag_xml_for2.png)

<pre>
运行结果
</pre>

![](image/tag_xml_for3.png)

## 循环信息status ##

<pre>
符号    描述
<b>count</b>   循环总次数
<b>index</b>   当前循环索引
<b>isFirst</b> 当前循环是否为头索引
<b>isLast</b>  当前循环是否为尾索引
</pre>

<pre>
以下设置status变量s，输出它循环的信息。
</pre>

![](image/tag_xml_for4.png)

<pre>
结果
</pre>

![](image/tag_xml_for5.png)


## trim使用方法 ##

trim是判断是否保留输出值的前后空白字符，默认false，也就是说原样输出所有字符。

<pre>
以下2个输出方式，一种默认trim="false",另一种trim="true"。
</pre>

![](image/tag_xml_for6.png)

<pre>
可以看出，第一种方式原样输出，包括前后的空格和换行符，另一种去除了空格和换行符。
</pre>

![](image/tag_xml_for7.png)

## delimiter使用方法 ##

delimiter循环输出之间的分隔符，如果指定了分隔符，则输出元素间只按分隔符分割，而不在按原来的格式。

![](image/tag_xml_for8.png)

<pre>
运行结果
</pre>

![](image/tag_xml_for9.png)



