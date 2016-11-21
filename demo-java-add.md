# <div align="center">add(add.jsp.jet) - 新增页面</div> #

## 功能描述 ##
生成新增页面。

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
* <a href="tag-elseif.html">elseif</a>
* <a href="tag-else.html">else</a>

----------

## 任务和模型 ##

![](image/demo-java-add-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：add.jsp.jet

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。
</pre>

* 生成目录：/jmr/WebContent/views/${one.class}Add，如果目录不存在会自动创建。

![](image/demo-java-add-template1.png)

* 文件名：${one.class}Add

![](image/demo-java-add-template2.png)

![](image/demo-java-add-template3.png)

* 扩展名：我们生成的是jsp页面，所以扩展名为jsp

## 模板详解 ##

为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

## 初始化 ##

![](image/demo-java-add-template4.png)

 * 得到entity，它的relation为one，对应的模型为book，新设变量object指向one。
 * 设置变量menu，作为标题或者菜单，通过object.property("menu")得到，值是Book。
 * 设置变量Class，作为头子母大写部分，通过object.property("Class")得到，值是Book。
 * 设置变量class，作为头子母小写部分，通过object.property("class")得到，值是book。

## 新增字段 ##

![](image/demo-java-add-template5.png)

<pre>
逻辑：
--遍历字段，是可编辑字段才遍历
&lt;table&gt;
for field : object.fields object.isEdit
  &lt;tr&gt;
    --输出字段名
    &lt;th&gt;field.name&lt;/th&gt;
    &lt;td&gt;
    --如果字段的控件类型是文本                                    
    if field.controlType == text
    --输出input控件
    &lt;input ...&gt;
    --如果字段的控件类型是下拉框
    elseif field.controlType == select
    --输出select控件
    &lt;select ...&gt;
      --遍历字段的data                   
      for data : field.datas
      --选项的值为data.value，选项名为data.name
      &lt;option value="data.value"/&gt;data.name&lt;/option&gt;
    &lt;/select ...&gt;
    --如果字段的控件类型是日期
    elseif field.controlType == date
    --输出日期控件
    &lt;input class="Wdate"...&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;
</pre>

![](image/demo-java-add-template6.png)

field.property("isEdit") == true判断字段是否可编辑，可编辑的字段才需要填写内容，id作为主键，不需要显示在列表中。

![](image/demo-java-view-isEdit.png)

<pre>
运行结果
</pre>

![](image/demo-java-add-template7.png)

## 验证、清除和返回 ##

类似地，可以生成验证清楚和返回的javascript。

![](image/demo-java-add-template8.png)

<pre>
运行结果
</pre>

![](image/demo-java-add-template9.png)

![](image/demo-java-add-template10.png)