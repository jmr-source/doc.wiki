# <div align="center">service(service.java.jet) - service接口</div> #

## 功能描述 ##
生成service的接口。

## 阅读前需要了解的知识： ##

#### 任务 ####
* <a href="task-set.html">配置</a> 

#### 模型 ####
* <a href="head-model-structure.html">结构</a> 

#### 标签 ####
* <a href="head-tag-java.html">java</a> 
 * <a href="tag-java-package.html">java:package</a>
 * <a href="tag-java-class.html">java:class</a>

----------

## 任务和模型 ##

![](image/demo-java-service-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：service.java.jet

* 文件名：I${one.Class}Service

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。
</pre>

![](image/demo-java-model3.png)

<pre>
生成的文件：I${one.Class}Service
</pre>

![](image/demo-java-service-template1.png)

* 扩展名：我们生成的是java实体类，所以扩展名为java

## 模板详解 ##

为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

![](image/demo-java-service-template2.png)

* 使用java:package自动得到当前包名。
* 使用java:class得到类名，类名为任务的文件名：I${one.Class}Service的值，为IBookService。

<pre>
运行结果
</pre>

![](image/demo-java-service-template3.png)
