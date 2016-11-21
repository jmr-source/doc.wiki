
<a href="tag-xml-if.html">查看文档请点此</a>

# <div align="center">xml:if - xml判断</div> #

&lt;xml:if&gt;
<pre>
判断Xml语句块
</pre>

#### 说明 ####

<pre>
通过Xpath表达式，判断语句快是否执行，可以配合&lt;xml:elseif&gt;和&lt;xml:else&gt;标签使用
</pre>

#### 属性 ####

<pre>
<b>test（必须）</b>
使用Xpath判断条件，结果成立，则运行xml:if块内的代码，否则不运行。

<b>符号</b>
=:等于
!=:不等于
and:与
or:或
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>