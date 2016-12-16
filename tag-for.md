# <div align="center">for - 循环迭代</div> #

&lt;for&gt;
<pre>
循环遍历
</pre>

#### 说明 ####

<pre>
得到集合变量，遍历集合。
从作用域context或者session中得到集合变量，
可使用Ognl表达式得到变量的集合，或者自定义ognl类型集合变量
</pre>

#### 属性 ####

<pre>
<b>value（必须）</b>
得到循环的集合，也可以得到变量相关的Ognl集合
</pre>

<pre>
<b>valueScope（可选）</b>
变量的作用域

<b>属性</b>
context:从context中得到变量（默认）
session:从session中得到变量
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

<pre>
<b>test（可选）</b>
使用Ognl判断条件，判断结果是true，则运行当前循环，false则不运行

<b>符号</b>
==:等于
!=:不等于
&amp;&amp;:与
||:或
</pre>

<pre>
<b>duplicate（可选）</b>
是否输出重复内容

<b>属性</b>
true:已经有的重复内容仍然输出（默认）
false:已经有的重复内容不再输出
</pre>

----------

###例子位置：###

* <a target="_blank" href="http://www.jmr-source.com/jmr_down.htm">demo</a>/tag/tag.jmr.xml 任务中的 common/for/for

## 循环规则 ##

从value中得到集合并设置到var中，&lt;set&gt;的value的用法同&lt;get&gt;的value，  
能够从context，session中取值，var中为每次循环的元素。

<pre>
设置一个list，循环输出它的元素。
</pre>

![](image/tag_for_out1.png)

<pre>
结果
</pre>

![](image/tag_for_out2.png)

<pre>
小贴士：对于循环的元素，把鼠标放在上面，或者选中，可以提示出每个循环的元素和Ognl值。
</pre>

![](image/tag_for_out3.png)

<pre>
设置一个Map，每个元素都会有key和value这2个属性。
</pre>

![](image/tag_for_out4.png)

<pre>
结果
</pre>

![](image/tag_for_out5.png)

## 循环信息status ##

<pre>
符号    描述
<b>count</b>   循环总次数
<b>index</b>   当前循环索引
<b>isFirst</b> 当前循环是否为头索引
<b>isLast</b>  当前循环是否为尾索引
</pre>

<pre>
以下设置status变量s，输出它循环的信息。
</pre>

![](image/tag_for_status1.png)

<pre>
结果
</pre>

![](image/tag_for_status2.png)


## Ognl表达式判断test ##

可以设置test，输入Ognl表达式，表达式返回的是true，则执行当次循环，如果返回的是false，则跳出这次循环进入下次循环。

<pre>
我们初始化一个List，它放进了3个Book对象，
Book对象包含int id, String name, Double price三个属性。
</pre>

![](image/tag_for_ognl1.png)

<pre>
把模板中的action指向ForTagAction
</pre>

![](image/tag_for_ognl2.png)

<pre>
当price大于50时，才输出循环。
</pre>

![](image/tag_for_ognl3.png)

<pre>
结果，只输出price大于50的元素
</pre>

![](image/tag_for_ognl4.png)

<pre>
小贴士：循环的元素，可以查看它的Ognl属性。
</pre>


![](image/tag_for_ognl5.png)

## trim使用方法 ##

trim是判断是否保留输出值的前后空白字符，默认false，也就是说原样输出所有字符。

<pre>
以下2个输出方式，一种默认trim="false",另一种trim="true"。
</pre>

![](image/tag_for_trim1.png)

<pre>
可以看出，第一种方式原样输出，包括前后的空格和换行符，另一种去除了空格和换行符。
</pre>

![](image/tag_for_trim2.png)

## delimiter使用方法 ##

delimiter循环输出之间的分隔符，如果指定了分隔符，则输出元素间只按分隔符分割，而不在按原来的格式。

<pre>
设置方法的参数类型和参数名，参数间用“,”分隔
</pre>

![](image/tag_for_delimiter1.png)

<pre>
结果
</pre>

![](image/tag_for_delimiter2.png)

## duplicate使用方法 ##

有些时候，循环输出的内容可能是一样的，如果不想重复输出相同内容，可以设置duplicate="false"，则不会重复输出相同内容。默认duplicate="true"。

<pre>
对于import的内容，没有必要重复输出。
</pre>

![](image/tag_for_duplicate1.png)


<pre>
duplicate默认为true，设置成false和true的区别。
</pre>

![](image/tag_for_duplicate2.png)
