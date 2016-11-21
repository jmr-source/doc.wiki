# <div align="center">view(view.jsp.jet) - 查询页面</div> #

## 功能描述 ##
生成查询页面。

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

![](image/demo-java-view-task.png)

* 模型：shop
<pre>
当前任务的模型名称是shop，包含一个java实体模型book，book的relation值是one；
我们在模板中会通过&lt;entity&gt;得到它。

关于本demo的模型结构，详细内容请点击：<a href="demo-java-model.html">模型结构</a> 
</pre>

![](image/demo-java-model1.png)

![](image/demo-java-model2.png)

* 模板：view.jsp.jet

<pre>
我们为这个模型新设了以下属性：
Class：头字母大写的名称，可以作为类名或者需要头字母大写的部分，它的值是"Book"。
class：头字母小写的名称，可以作为头字母小写的部分，它的值是"book"。
menu：界面菜单栏的名称，它的值是"book"。
</pre>

* 生成目录：/jmr/WebContent/views/${one.class}，如果目录不存在会自动创建。

![](image/demo-java-view-template1.png)

* 文件名：${one.class}

![](image/demo-java-view-template2.png)

![](image/demo-java-view-template3.png)

* 扩展名：我们生成的是jsp页面，所以扩展名为jsp

## 模板详解 ##

为了得到模型的代码提示，选好jmr文件和对应的模型shop。

![](image/demo-java-template-select-model.png)

## 初始化 ##

![](image/demo-java-view-template4.png)

 * 得到entity，它的relation为one，对应的模型为book，新设变量object指向one。
 * 设置变量menu，作为标题或者菜单，通过object.property("menu")得到，值是Book。
 * 设置变量class，作为头子母小写部分，通过object.property("class")得到，值是book。

## title和form ##

![](image/demo-java-view-template5.png)

<pre>
运行结果
</pre>

![](image/demo-java-view-template6.png)

![](image/demo-java-view-template7.png)

## Query ##

![](image/demo-java-view-template18.png)

<pre>
逻辑：
--遍历字段，字段是查询字段才遍历
for field : object.fields object.isQuery
  --输出字段名                
  field.name
  --如果字段的控件类型是文本类型                                       
  if field.controlType == text
    --输出input控件
    &lt;input ...&gt;
  --如果字段的控件类型是下拉框类型
  elseif field.controlType == select
    --输出select控件
    &lt;select ...&gt;
      --遍历字段的data                   
      for data : field.datas
      --选项的值为data.value，选项名为data.name
      &lt;option value="data.value"/&gt;data.name&lt;/option&gt;
    &lt;/select ...&gt;
  --如果字段的控件类型是日期类型
  elseif field.controlType == date
    --输出开始日期控件
    &lt;input class="Wdate"...&gt;
    to
    --输出结束日期控件
    &lt;input class="Wdate"...&gt;
</pre>

###### 拆解说明: ######

* 遍历字段，字段是查询字段才遍历 
* 输出字段名

![](image/demo-java-view-template8.png)

field.property("isQuery") == true，isQuery是判断字段是否查询的标识符，可以看到，除了id不需要查询外，其它字段都是我们查询的目标。

![](image/demo-java-view-template9.png)

* 如果字段的控件类型是文本类型 
* 输出input控件

![](image/demo-java-view-template10.png)

<pre>
可以看到不同字段的controlType
</pre>

![](image/demo-java-view-template12.png)

* 如果字段的控件类型是下拉框类型
* 输出select控件
* 遍历字段的data
* 选项的值为data.value，选项名为data.name

![](image/demo-java-view-template11.png)

<pre>
符合条件的是type字段，它的data设置如下：
</pre>

![](image/demo-java-view-template13.png)

<pre>
选中data.name，我们可以看到它的值。
</pre>

![](image/demo-java-view-template14.png)

<pre>
最后是查询返回页面后，对select赋值操作
</pre>

![](image/demo-java-view-template15.png)

* 如果字段的控件类型是日期类型
* 输出开始日期控件
* 输出结束日期控件

![](image/demo-java-view-template16.png)

<pre>
查询日期的方式是利用json数组：
&lt;input name="字段名" value="{字段_start: 开始时间, 字段_end: 结束时间}"/&gt;
当时间控件被选后，调用set字段{}的方法，为input设置json数组。
</pre>

<pre>
运行结果，生成了查询字段的部分
</pre>

![](image/demo-java-view-template17.png)


## 数据列表 ##

![](image/demo-java-view-template21.png)

<pre>
逻辑：
--遍历字段，是可编辑字段才遍历
for field : object.fields object.isEdit
  --如果字段的控件类型是文本                                       
  if field.controlType == text
    --输出字段值
    &lt;td&gt;字段值&lt;td/&gt;
  --如果字段的控件类型是下拉框
  elseif field.controlType == select
    --遍历field的data，
    for data : field.datas
      --输出jsp标签&lt;c:if&gt;判断下拉框类型
      --输出data.name
      &lt;td&gt;data.name&lt;td/&gt;
  --如果字段的控件类型是日期
  elseif field.controlType == date
    --输出日期值
    &lt;td&gt;日期值&lt;td/&gt;
</pre>

![](image/demo-java-view-template19.png)

field.property("isEdit") == true判断字段是否可编辑，可编辑的字段才需要显示在列表中，id作为主键，不需要显示在列表中。

![](image/demo-java-view-isEdit.png)


![](image/demo-java-view-template23.png)

<pre>
运行结果
</pre>

![](image/demo-java-view-template20.png)
