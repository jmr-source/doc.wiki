# <div align="center">insert - 插入</div> #

&lt;insert&gt;
<pre>
合并使用的插入标签
</pre>

#### 说明 ####

<pre>
和以下标识作用一样：
insert_start id="..."
insert_end

在模板中，用于插入合并，被合并文件如果有同样id的标识，会在其后插入新内容。

模版中：
&lt;insert id="..."&gt;
 ..(2)..
&lt;/insert&gt;

文件合并位置同样id的部分：
insert_start id="..."
  ..(1)..
insert_end

合并后：
insert_start id="..."
  ..(1)..
  ..(2)..
insert_end
</pre>

#### 属性 ####

<pre>
<b>var（必须）</b>
合并插入的id
</pre>

----------

#### 实例 ####

详细实例请阅读：

* <a href="task-merge.html#3">文件的通用合并：insert的使用</a>
* <a href="task-merge.html#8">Java的合并：方法体中insert的使用</a>