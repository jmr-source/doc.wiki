# <div align="center">var - 模板变量</div> #

----------

###目录:###

* [前言](#1)
* [用法详解](#2)

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/template/template.jmr.xml 任务中的 object/context/var

----------

##<span id="1">前言</span>##

context是内置的上下文对象，用来存放上下文的变量。

var是context中设置的变量，如果一个任务有设置action，那它的生命周期只在当前任务的action和模板中传递，否则只存在于当前任务的模板中。

<pre>
   任务：Action
       ↓
   任务：模板
</pre>

##<span id="2">用法详解</span>##

设置var变量的2个作用：

* 在&lt;%%&gt;中设置的变量，只能在&lt;%=%&gt;中调用，但通过设置var变量，可以被标签得到。
* Action中，可以设置var变量，在模板中获取，或者直接被标签得到。

在&lt;%%&gt;中设置的变量，在&lt;%=%&gt;可以被识别输出，但在标签&lt;get&gt;中无法被识别输出。

![](image/template-var1.png)

把&lt;%%&gt;中的变量通过context.setVariable(String var, Object object)设置到var变量中，就可以被标签识别使用了。

![](image/template-var2.png)

在Action中通过context.setVariable(String var, Object object)设置var变量。
关于Action更多的内容，请阅读<a href="action.html">action</a>。

![](image/template-var3.png)

提示选择MyAction。

![](image/template-var5.png)

可以通过context.getVariable(String var)得到，也可以通过标签得到。

![](image/template-var6.png)

----------