
<a href="tag-xml-for.html">查看文档请点此</a>

# <div align="center">xml:for - xml循环迭代</div> #

&lt;xml:for&gt;
<pre>
循环遍历Xml节点
</pre>

#### 说明 ####

<pre>
遍历子Xml节点，使用Xpath表达式得到需要遍历的节点。
</pre>

#### 属性 ####

<pre>
<b>select（必须）</b>
使用Xpath表达式得到Xml循环的节点
</pre>

<pre>
<b>var（必须）</b>
存储集合的遍历对象
</pre>

<pre>
<b>status（可选）</b>
设置变量，存储循环信息
符号    描述
<b>count</b>   循环总次数
<b>index</b>   当前循环索引
<b>isFirst</b> 当前循环是否为头索引
<b>isLast</b>  当前循环是否为尾索引
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>

<pre>
<b>delimiter（可选）</b>
循环输出之间的分隔符
</pre>
