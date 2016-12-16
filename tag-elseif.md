# <div align="center">elseif - 判断</div> #

&lt;elseif&gt;
<pre>
判断语句块
</pre>

#### 说明 ####

<pre>
在&lt;if&gt;或者&lt;elseif&gt;后使用，当前面的判断不成立时，进入当前判断。
</pre>

#### 属性 ####

<pre>
<b>test（必须）</b>
前面的if或者elseif判断不成立，则进入判断。
使用Ognl判断条件，判断结果是true，则运行elseif块内的代码，false则不运行

<b>符号</b>
==:等于
!=:不等于
&amp;&amp;:与
||:或
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 common/elseif/elseif

## 判断规则 ##

类似于&lt;if&gt;，&lt;elseif&gt;根据表达式返回的是true，则执行elseif块内的内容，如果返回的是false，则跳过或者进入下个判断语句快（如&lt;elseif&gt;或&lt;else&gt;）。  

不同的是，它不能作为第一个判断语句块，只能用&lt;if&gt;作为首个判断块。

<pre>
关于&lt;elseif&gt;的用法，请参考&lt;if&gt的用法;
</pre>

<pre>
例子
</pre>

![](image/tag_elseif_out1.png)

<pre>
结果
</pre>

![](image/tag_elseif_out2.png)