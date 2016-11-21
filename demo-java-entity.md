# <div align="center">entity(entity.java.jet) - 实体类</div> #

## 功能描述 ##
生成java实体类，可作为各种语言的实体类生成做参考。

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
* <a href="tag-get.html">get</a>
* <a href="tag-for.html">for</a>
  
----------

## 任务和模型 ##

![](image/demo-java-entity-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：entity.java.jet

* 文件名：${one.Class}

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。
</pre>

![](image/demo-java-model3.png)

* 扩展名：我们生成的是java实体类，所以扩展名为java

<pre>
小贴士：可以在此处得到文件名${}的一些选项。
</pre>

![](image/demo-java-entity-getVar1.png)
![](image/demo-java-entity-getVar2.png)

----------

## 模板详解 ##

为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

## 生成包路径、导入类和类名 ##

![](image/demo-java-entity-template1.png)

* 使用java:package自动得到当前包名。
* entity的relation为one，对应的模型为book，新设变量object指向one。
* 使用java:class得到类名，类名为任务的文件名：${one.className}的值，为Book。
* 使用for循环object字段集合fields，得到每个字段field的fullType，其中duplicate属性设置为false，如果循环的内容一样，则不再重复输出。此处java.lang.Integer相同，没必要重复输出。

![](image/demo-java-entity-template2.png)

<pre>
鼠标放到fullType上可以看到具体信息。
</pre>

![](image/demo-java-entity-template3.png)

<pre>
运行结果，可以看到java.lang.Integer没有被重复输出
</pre>

![](image/demo-java-entity-template4.png)

## 生成属性和构造方法 ##

![](image/demo-java-entity-template5.png)

* 使用for循环生成字段，结构是：private 字段类型 字段名。
* 使用java:class生成类名，生成空的构造方法。
* 使用java:class生成类名，for循环生成字段的参数列表，结构是字段类型+字段名，for循环生成字段的赋值，结构是this.字段名 = 字段名。

<pre>
字段名：name和字段类型：type
</pre>

![](image/demo-java-entity-template6.png)

<pre>
运行结果
</pre>

![](image/demo-java-entity-template7.png)

## 生成get/set方法 ##

![](image/demo-java-entity-template8.png)

* 使用for循环字段，输出get和set方法。
* get方法的格式是：
<pre>
  public 字段类型 get字段名(头字母大写){
     return 字段名;
  }
</pre>

* set方法的格式是：
<pre>
  public void set字段名(头字母大写)(字段类型 字段名){
     this.字段名 = 字段名;
  }
</pre>

<pre>
运行结果
</pre>

![](image/demo-java-entity-template9.png)

## 扩展内容 ##

类似的，也可以重写hasCode和equals方法，有兴趣的小伙伴们可以试着自己写。  
其它语言的实体类也无非就是定义属性，构造方法，get/set方法等，写法可以参考上面。
