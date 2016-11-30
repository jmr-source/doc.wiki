# <div align="center">hibernate(hbm.xml.jet) - 生成hibernate文件</div> #

## 功能描述 ##
生成实体类对应的hibernate配置文件。

## 阅读前需要了解的知识： ##

#### 任务 ####
* <a href="task-set.html">配置</a> 

#### 模型 ####
* <a href="head-model-structure.html">结构</a> 

#### 标签 ####
* <a href="tag-entity.html">entity</a>
* <a href="tag-set.html">set</a>
* <a href="tag-get.html">get</a>
* <a href="tag-for.html">for</a>
* <a href="tag-if.html">if</a>
* <a href="tag-else.html">else</a>

----------

## 任务和模型 ##

![](image/demo-java-hibernate-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：hbm.xml.jet

* 文件名：${one.Class}

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-head-model-structure.html">模型结构</a>
</pre>
![](image/demo-java-model3.png)

* 扩展名：我们生成的是hibernate配置文件，所以扩展名为hbm.xml

## 模板详解 ##

为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

## 初始化 ##

![](image/demo-java-hibernate-template1.png)

* 得到entity，它的relation为one，对应的模型为book，新设变量object指向one。
* 设置变量table，作为表名，表名即使模型名，模型名是从数据库表名转换而来的。
* 设置变量Class，作为类名，通过object.property("Class")得到。

![](image/demo-java-model-name.png)

![](image/demo-java-model3.png)

![](image/demo-java-hibernate-template2.png)


## 生成映射 ##

<pre>
格式：
&lt;class name="类名" table="表名"&gt;
主键的映射格式是：
 &lt;id name="字段name" type="字段fullType"&gt;
   &lt;column name="字段name" /&gt;
   &lt;generator class="identity" /&gt; 
 &lt;/id&gt;
非主键的映射格式是：
 &lt;property name="字段name" type="字段fullType"&gt;
   &lt;column name="字段id" /&gt; 
 &lt;/property>
</pre>

![](image/demo-java-hibernate-template4.png)

* 使用for遍历字段。
* 使用if和else判断。如果字段是主键，则使用主键的格式；否则使用非主键格式。



字段name和字段id有什么区别呢？

<pre>
字段id和数据库表的字段名一致，字段name则是映射后的字段名。
比如，按数据库的命名规范，有字段regist_time，它映射成jmr模型后，转为registTime。
registTime则是我们对应的java字段的名称。
</pre>

![](image/demo-java-hibernate-template5.png)

<pre>
运行结果
</pre>

![](image/demo-java-hibernate-template6.png)

<pre>
小贴士：isPk用来判断字段是否为主键，如果为true，则字段为主键；false，则为非主键。
此处将鼠标选中if中的test，可以查看判断的结果。
</pre>

![](image/demo-java-hibernate-template7.png)