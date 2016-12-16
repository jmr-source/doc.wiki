# <div align="center">update - 更新</div> #

&lt;update&gt;
<pre>
合并使用的更新标签
</pre>

#### 说明 ####

<pre>
和以下标识作用一样：
update_start id="..."
update_end

在模板中，用于更新合并，被合并文件如果有同样id的标识，会替换更新。

模版中：
&lt;update id="..."&gt;
 ..(2)..
&lt;/update&gt;

文件合并位置同样id的部分：
update_start id="..."
  ..(1)..
update_end

合并后：
update_start id="..."
  ..(2)..
update_end
</pre>

#### 属性 ####

<pre>
<b>var（必须）</b>
合并更新的id
</pre>

----------

#### 实例 ####

请阅读：

* <a href="task-merge.html#4">文件的通用合并：update的使用</a>
* <a href="task-merge.html#8">Java的合并：方法体中update的使用</a>