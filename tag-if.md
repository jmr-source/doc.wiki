# <div align="center">if - 判断</div> #

&lt;if&gt;
<pre>
判断语句块
</pre>

#### 说明 ####

<pre>
通过Ognl表达式，判断语句快是否执行，可以配合&lt;elseif&gt;和&lt;else&gt;标签使用。
</pre>

#### 属性 ####

<pre>
<b>test（必须）</b>
使用Ognl判断条件，判断结果是true，则运行if块内的代码，false则不运行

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

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 common/if/if

## 判断规则 ##

在test中，输入Ognl表达式，表达式返回的是true，则执行if块内的内容，如果返回的是false，则跳过或者进入下个判断语句快（如&lt;elseif&gt;或&lt;else&gt;）。

常用判断符号
<pre>
==:等于
!=:不等于
&amp;&amp;:与
||:或
&gt;:大于
&gt;=:大于等于
&lt;:小于
&lt;=:小于等于
</pre>

<pre>
例子：判断成绩，如果大于等于60分并且小于等于100分，则输出恭喜,通过！
</pre>

![](image/tag_if_out1.png)

<pre>
结果
</pre>

![](image/tag_if_out2.png)

<pre>
小贴士：在&lt;if&gt;的test中，鼠标选中表达式的部分或全部，可以提示出选中表达式的值。
</pre>

![](image/tag_if_out3.png)

![](image/tag_if_out4.png)

## Ognl表达式判断 ##

在&lt;if&gt;的test中，不仅可以判断变量，还可以判断变量的Ognl属性或者方法。

<pre>
我们初始化一个List，它放进了3个Book对象，
Book对象包含int id, String name, Double price三个属性。
</pre>

![](image/tag_if_ognl1.png)

<pre>
把模板中的Action设置成IfTagAction以便得到变量的提示。
</pre>

![](image/tag_if_ognl2.png)

<pre>
遍历所有book，输出价格，当它的price大于等于50时，打9折，否则不打折。
</pre>

![](image/tag_if_ognl3.png)

<pre>
结果
</pre>

![](image/tag_if_ognl4.png)

<pre>
有句名言叫“知识让人谦逊（Knowledge makes humble）”，
然而下面的一句话则写成了“知识让人骄傲（Knowledge makes proud）”，我们有必要改过来。
此判断String中是否存在prond，如果存在，则把prond换成humble。
在test中，可以调用变量的Ognl方法返回值做判断。
</pre>

![](image/tag_if_ognl5.png)

<pre>
结果
</pre>

![](image/tag_if_ognl6.png)


## “==”和“equals(...)”？ ##

在java中，我们知道，String比较是否相等时，需要用equals(...)，而不是==。
但在Ognl表达式的判断中，我们也可以用==比较String是否相等。

<pre>
设置一个字符串str，分别用==和equals(...)比较它们是否相当
</pre>

![](image/tag_if_ognl7.png)

<pre>
我们可以看到，==和equals(...)一样可以作为比较String相等
</pre>

![](image/tag_if_ognl8.png)

## trim使用方法 ##

trim是判断是否保留输出值的前后空白字符，默认false，也就是说原样输出所有字符。

<pre>
以下2个输出方式，一种默认trim="false",另一种trim="true"。
</pre>

![](image/tag_if_ognl9.png)

<pre>
可以看出，第一种方式原样输出，包括前后的空格和换行符，另一种去除了空格和换行符。
</pre>

![](image/tag_if_ognl10.png)