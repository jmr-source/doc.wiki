# <div align="center">entity - 实体对象</div> #

&lt;entity&gt;
<pre>
设置新的变量指向一个entity模型。
</pre>

#### 说明 ####

<pre>
可以通过name和relation得到对应的entity模型。
建议为entity设置relation，通过relation得到模型。
</pre>

#### 属性 ####

<pre>
<b>var（必须）</b>
设置新的变量指向一个entity模型
</pre>

<pre>
<b>name（可选、过时）</b>
entity模型的名称（通过name指定）
过时！建议通过relation指定
</pre>

<pre>
<b>relation（可选）</b>
entity模型的关系（通过relation指定）
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 model/entity/entity

#### 实例 ####

在模型中，有3个模型对象，分别来源于数据库、Java类和Xml文件。  
&lt;entity&gt;标签可以读取来自数据库和Java类的模型。而Xml对象则可通过&lt;xml&gt;标签。  

关于Xml对象的读取，请阅读：<a href="tag-xml.html">Xml标签</a>。

![](image/tag-entity1.png)

关于如何得到这些模型，请阅读：

* <a href="head-model-transform.html">模型转换</a>
 * <a href="model-db.html">数据库</a>
 * <a href="model-java.html">Java类</a>
 * <a href="model-xml.html">Xml文件</a>

在模板中，可以选择对应的Jmr文件和模型组的方式，得到对应模型的提示。

![](image/tag-entity2.png)

输入标签的部分名称，可以得到标签的提示。

![](image/tag-entity4.png)

我们通过relation指定模型，我们选择“db”。

![](image/tag-entity3.png)

通过relation指定模型比通过name指定模型的优势：

* name：每个模型的name可能都不一样，每次更换模型后都得改一次模板中name的值。
* relation：每个模型的relation的关系可以通过用户自己的业务需求，制定自己的规则。比如在主从表中，可以设置many和one这样的关系。这样更换模型重新生成代码，不必在更改模型中的relation值。

我们读取关系是db和java的模型，分别得到它们的属性和字段名。

![](image/tag-entity5.png)

<pre>
运行结果：
</pre>

![](image/tag-entity6.png)

<pre>
小贴士，只要设置了对应的模型，就可以得到提示
</pre>

![](image/tag-entity2.png)

<pre>
结构提示
</pre>

![](image/tag-entity7.png)

<pre>
鼠标移动到对应属性上的浮动提示
</pre>

![](image/tag-entity8.png)

![](image/tag-entity9.png)

更多使用entity标签的地方，请阅读

* <a href="tag-get.html">get - 获取参数</a>
* <a href="tag-set.html">set - 设置参数</a>
* <a href="tag-if.html">if - 判断</a>
* <a href="tag-elseif.html">elseif - 判断</a>
* <a href="tag-else.html">else - 判断</a>
* <a href="tag-for.html">for - 循环迭代</a>
