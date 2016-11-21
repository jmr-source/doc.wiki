
<a href="tag-f.html">查看文档请点此</a>

# <div align="center">f - 格式化</div> #

&lt;f&gt;
<pre>
用于格式化输出
</pre>

#### 说明 ####

<pre>
把标签内的文本按指定格式输出。
</pre>

#### 属性 ####

<pre>
<b>partten（必须）</b>
使用指定的格式字符串和参数来格式化字符串
参考java的方法String.format(String fmt, Object... args)
</pre>

<pre>
<b>values（可选）</b>
指定参数，可填写多个参数，每个参数用","隔开
</pre>

<pre>
<b>valueScope（可选）</b>
变量的作用域

<b>属性</b>
context:从context中得到变量（默认）
session:从session中得到变量
</pre>