# <div align="center">xml:set - 设置xml变量</div> #

&lt;xml:set&gt;
<pre>
设置新Xml变量
</pre>

#### 说明 ####

<pre>
使用Xpath表达式得到xml的值，然后设置成新变量
</pre>

#### 属性 ####

<pre>
<b>select（必须）</b>
使用Xpath表达式得到Xml的值
</pre>

<pre>
<b>var（必须）</b>
设置新的变量
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 xml/set/set

## 使用方法 ##

在select属性中，使用Xpath表达式得到xml的值，并在var属性中，设置新变量。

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

然后我们使用select属性输出以下几个属性，select属性必须以$开头+Xpath表达式的格式。

![](image/tag_xml_set1.png)

* xml/bookstore/book[1]：第一个book节点设置为新变量book1，并得到它的title和price的值。
* xml/bookstore/book[price>35.00]：price的属性lang='eng'的book节点设置为新变量book2，并得到它的title和price的值。

<pre>
输出结果
</pre>

![](image/tag_xml_set2.png)

<pre>
小贴士：我们在select中输入内容时，可以提到出xml的结构，还可以查看它们的内容。
</pre>

![](image/tag_xml_tip1.png)