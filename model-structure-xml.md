# <div align="center">模型结构 - xml（xml文件）</div> #

----------

### 目录 ###

* [xml的结构](#1)
* [xml的应用](#2)

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/model/model.jmr.xml 任务中的 model/xml/xml

## 阅读前需要了解的知识 ##

#### 模型 ####

* <a href="head-model-structure.html">转换</a>
 * <a href="model-xml.html">Xml文件</a>
* 标签
 * <a href="tag-xml.html">xml</a>

----------

##<span id="1">xml的结构</span>##

xml模型的结构简单

* name：从表xml文件转换而来，和文件名一致，可修改。 
* relation：模型在组中的关系，由用户自己填写，用来在模板中获取，可修改。
* Xml路径：Xml文件的路径，项目路径，可在浏览中选择。

xml模型和entity模型不一样的是，entity模型是把数据库或者Java类转换成独立独立的数据，可以增删改。而xml模型只是记录Xml文件的路径，并不会保存xml内容作为独立的数据。当Xml文件内容发生变化后，获取的数据也会随之变化。

![](image/model_structure_xml1.png)

##<span id="2">xml的应用</span>##

在模板中，使用&lt;xml&gt;标签调用模型

&lt;xml&gt;有2个属性 
 
 * var：设置新变量名，在模板中指向这个xml模型。
 * relation：模型的关系，用户自定义，此处我们定义为xml。

![](image/model_structure_xml2.png)

在模板中，选择对应的模型，就可以得到xml的提示。

![](image/model_structure_xml3.png)

![](image/model_structure_xml4.png)

模板中，relation指定xml，ar新设变量名也叫xml，这个xml变量指向这个xml模型。

![](image/model_structure_xml5.png)

&lt;xml&gt;标签需要和其他标签配合使用：

* <a href="tag-xml.html">xml - xml对象</a>
* <a href="tag-xml-get.html">xml:get - 获取xml参数</a>
* <a href="tag-xml-set.html">xml:set - 设置xml参数</a>
* <a href="tag-xml-if.html">xml:if - xml判断</a>
* <a href="tag-xml-elseif.html">xml:elseif - xml判断</a>
* <a href="tag-xml-else.html">xml:else - xml判断</a>
* <a href="tag-xml-for.html">xml:for - xml循环迭代</a>

