# <div align="center">delimiter - 是否打印分割符</div> #

&lt;delimiter&gt;
<pre>
是否打印分割符
</pre>

#### 说明 ####

<pre>
在&lt;for&gt;中，设置是否打印当前循环的分隔符，
必须在&lt;for&gt;语句块中，并且for中有指定分隔符delimiter的值。
</pre>

#### 属性 ####

<pre>
<b>run（必须）</b>
for代码块内，本次循环是否输出分隔符

<b>属性</b>
true:当前这次循环运行分隔符（默认）
false:当前这次循环不运行分隔符
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 common/delimiter/delimiter

## 用法 ##

有没有使用delimiter标签的区别。以下是遍历数组1, 2, 3。

* 正常遍历数组，指定分割符是“, "。
* 当值为1时，不输出分割符，或者输出分隔符。

![](image/tag_delimiter1.png)

可以看到，1后面没有输出“, "。

![](image/tag_delimiter2.png)




