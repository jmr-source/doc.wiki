# <div align="center">else - 判断</div> #

&lt;else&gt;
<pre>
判断语句块
</pre>

#### 说明 ####

<pre>
在&lt;if&gt;或者&lt;elseif&gt;后使用，当前面的判断不成立时，运行此语句块。
</pre>

#### 属性 ####

<pre>
<b>trim（可选）</b>
是否保留输出值的前后空白字符

<b>属性</b>
false:保留输出值的前后空白字符（默认）
true:删除输出值的前后空格（包括换行符）
</pre>

----------

#### 其它 ####

<pre>
&lt;else&gt;只能在&lt;if&gt;或&lt;elseif&gt;后使用；
当前面判断都不成立时，默认进入的语句块。它的trim属性请参考&lt;if&gt;的trim属性。
</pre>