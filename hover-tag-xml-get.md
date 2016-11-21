
<a href="tag-xml-get.html">查看文档请点此</a>

# <div align="center">xml:get - 获取xml参数</div> #

&lt;xml:get&gt;
<pre>
得到xml变量值
</pre>

#### 说明 ####

<pre>
使用Xpath表达式得到xml的值
</pre>

#### 属性 ####

<pre>
<b>select（必须）</b>
使用Xpath表达式得到Xml的值
</pre>

<pre>
<b>case（可选）</b>
字符串大小写转换，可以使用“|”包含多个操作，如 lower|plural

<b>属性</b>
lr:字符串转成小写（同lower）
ur:字符串转成大写 （同upper）
hlr:头字母转成小写 （同headLower）
hur:头字母转成大写（同headUpper）
lower:字符串转成小写
upper:字符串转成大写
headLower:头字母转成小写
headUpper:头字母转成大写
plural:复数格式
singular:单数格式
</pre>

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>


