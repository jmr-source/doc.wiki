# <div align="center">模型生成 - xml</div> #

----------

###目录:###

* [新建模型组](#1)
* [设置xml文件](#2)


## 阅读前需要了解的知识： ##

#### 模型 ####
* <a href="head-model-structure.html">结构</a> 
 * <a href="model-structure-xml.html">xml</a> 
* <a href="model-init-plan.html">预设</a> 
 * <a href="model-init-mapping.html">映射和转换</a> 
 * <a href="model-init-plan.html">预设方案</a> 
* <a href="head-tag-xml.html">xml标签</a>

----------

##前言##

Jmr可以通过读取xml文件建立对应的模型，xml模型指定了一个xml文件的位置。
使用xml作为模型的好处也是不言而喻：

* XML的内容和结构完全分离。
* 互操作性强，可以作为不同系统或者标准的交换通信媒介。
* 规范统一。
* 支持多种编码。
* 可扩展性。

比如，一个xml模型，只要修改xml内容就可以生成不同的代码或者内容，而不需要专门改模板。再比如，有一个系统的配置写在xml中，随着版本迭代，xml文件内容也一直在改变，如果把这个xml作为模型，就可以随着版本迭代生成不同的代码。

----------

##<span id="1">新建模型组</span>##


首先，打开jmr文件,切换模型页,点击菜单上的新建按钮，或者在模型列表中右键，新建组。

![](image/model_db_new_group1.png)

输入组名，例如：model。

![](image/model_db_new_group2.png)

新建完成后，右边副页出现数据来源配置，目前支持从数据库、java类、xml文件生成模型。

![](image/model_db_new_group3.png)

----------

##<span id="2">设置xml文件</span>##


选中任意的模型组，在从属页面中，选择“Java类”，浏览。

![](image/model_xml_model1.png)

选择books.xml

![](image/model_xml_model2.png)

这是books.xml的内容：

![](image/model_xml_model3.png)

点击模型转换

![](image/model_xml_model4.png)

生成的模型指向xml文件的位置，并没有读取这个文件，
xml文件只有在执行任务的时候才会去读取。

![](image/model_xml_model5.png)

xml模型的使用请阅读：<a href="head-tag-xml.html">xml标签使用</a>。