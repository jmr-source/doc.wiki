# <div align="center">serviceImpl(serviceImpl.java.jet) - service实现</div> #

## 功能描述 ##
生成service的实现。

## 阅读前需要了解的知识： ##

#### 任务 ####
* <a href="task-set.html">配置</a> 

#### 模型 ####
* <a href="head-model-structure.html">结构</a> 

#### 标签 ####

* <a href="head-tag-java.html">java</a> 
 * <a href="tag-java-package.html">java:package</a>
 * <a href="tag-java-class.html">java:class</a>
* <a href="tag-entity.html">entity</a>
* <a href="tag-set.html">set</a>
* <a href="tag-get.html">get</a>

----------

## 任务和模型 ##

![](image/demo-java-serviceImpl-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：serviceImpl.java.jet

* 文件名：${one.Class}ServiceImpl

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。
</pre>
![](image/demo-java-model3.png)

<pre>
生成的文件：${one.Class}ServiceImpl
</pre>

![](image/demo-java-serviceImpl-template1.png)

* 扩展名：我们生成的是java实体类，所以扩展名为java

## 模板详解 ##


为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

## 初始化 ##

![](image/demo-java-serviceImpl-template2.png)

 * 得到entity，它的relation为one，对应的模型为book，新设变量object指向one。
 * 设置变量Class，作为头子母大写部分，通过object.property("Class")得到，值是Book。
 * 设置变量class，作为头子母小写部分，通过object.property("class")得到，值是book。

## package、import和class声明 ##

![](image/demo-java-serviceImpl-template4.png)

* 使用java:package自动得到当前包名。
* 使用java:class得到类名，类名为任务的文件名：${one.Class}ServiceImpl的值，为BookServiceImpl。
* 使用get得到Class，它的值是Book，用来拼接IBookDao、IBookService这2个类。

<pre>
运行结果
</pre>

![](image/demo-java-serviceImpl-template5.png)

## 声明IBookDao对象 ##

![](image/demo-java-serviceImpl-template6.png)

<pre>
运行结果
</pre>

![](image/demo-java-serviceImpl-template8.png)

## 实现方法 ##

然后调用这个IBookDao对象实现方法。采用反射方法封装了业务逻辑。当然，如果不是采用反射方式，
也可以通过for迭代object.fields迭代字段进行业务逻辑的处理。

![](image/demo-java-serviceImpl-template7.png)

<pre>
运行结果
</pre>

![](image/demo-java-serviceImpl-template9.png)