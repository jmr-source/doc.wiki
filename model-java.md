# <div align="center">模型转换 - Java类</div> #

----------

###目录:###

* [新建模型组](#1)
* [转换类](#2)
* [使用预设方案转换模型](#3)


## 阅读前需要了解的知识： ##

#### 模型 ####
* <a href="head-model-structure.html">结构</a> 
 * <a href="model-structure-java.html">java类</a> 
* <a href="model-init-plan.html">预设</a> 
 * <a href="model-init-mapping.html">映射和转换</a> 
 * <a href="model-init-plan.html">预设方案</a> 

----------

##前言##

Jmr可以通过读取java类建立对应的模型，在开发中，有人喜欢先设计数据库，有人喜欢先设计类。

喜欢先设计数据库的人说：先设计数据库，关系设计是和实际开发语言脱离的。
 
喜欢先设计类的人说：应当先设计类，没有大概的类设计，谈不上表设计。粒度根本无法掌握。没有类，哪来的ER关系？

总之，公说公有理，婆说婆有理，Jmr同时满足2种需求。至于要选用哪种模式，小伙伴们要根据自己的项目，是以数据库为驱动的开发还是以面向对象为驱动的开发。

PS：暂时只支持java类，后面会推出其它语言的类。

----------

##<span id="1">新建模型组</span>##


首先，打开jmr文件,切换模型页,点击菜单上的新建按钮，或者在模型列表中右键，新建组。

![](image/model_db_new_group1.png)

输入组名，例如：model。

![](image/model_db_new_group2.png)

新建完成后，右边副页出现数据来源配置，目前支持从数据库、java类、xml文件生成模型。

![](image/model_db_new_group3.png)

----------

##<span id="2">转换模型</span>##

选中任意的模型组，在从属页面中，选择“Java类”，浏览。

![](image/model_java_model1.png)

我们选择一个java类Book.java

![](image/model_java_model2.png)

这个类有4个属性:id，name，type，registTime和它们的get/set方法。

![](image/model_java_model3.png)

最后点击模型转换。

![](image/model_java_model4.png)

生成的模型。

![](image/model_java_model5.png)


##<span id="3">使用预设方案转换模型</span>##

小伙伴们在转换模型后，还会手动修改自己的模型内容，以符合自己的业务需求。
预设可以帮大家预先设置好属性、列和字段，省去了大量手动修改模型的时间。

关于预设方案的使用，详细请参考下面内容

* <a href="model-init-plan.html">预设</a> 
 * <a href="model-init-mapping.html">映射和转换</a> 
 * <a href="model-init-plan.html">预设方案</a>

在实际项目开发中，根据业务需求，我们需要修改和新增模型的内容
和数据库的转换有些区别，java类的转换不需要在设置name、type、fullType了。

* 新增
 * title属性：标题
 * fieldName列：页面字段的名称
 * controlType列：控件的类型，有text、select和date
 * isQuery列：字段是否查询

我们就可以设置预设

![](image/model_java_model6.png)

只要在转换中，选择预设方案，init模型转换。

![](image/model_java_model7.png)