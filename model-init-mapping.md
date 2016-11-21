# <div align="center">模型预设 - 映射和转换</div> #

----------

###目录:###

* [映射](#1)
* [映射配置](#2)
* [在模型中使用映射](#3)
* [在预设方案中使用映射](#4)
* [转换](#5)
* [转换配置](#6)
* [在模型中使用转换](#7)
 * [属性转换](#8)
 * [字段转换](#9)
* [在预设方案中使用转换](#10)

## 阅读前需要了解的知识： ##

#### 模型 ####

* <a href="head-model-transform.html">转换</a> 
 * <a href="model-db.html">数据库</a> 
 * <a href="model-java.html">java类</a> 
* <a href="head-model-structure.html">结构</a> 
 * <a href="model-structure-db.html">数据库</a> 
 * <a href="model-structure-java.html">java类</a>
* <a href="head-model-init.html">预设</a>
 * <a href="model-init-plan.html">预设方案</a>

----------

##<span id="1">映射</span>##

我们知道，数据库的类型和实际开发语言的类型是不一致的，所以需要一座桥梁，桥的一端指定数据库的类型，另一端指定语言的类型。

不幸的是，不同数据库所支持的SQL类型之间有很大的不同，比如Oracle中有DECIMAL类型，Mysql中则没有，Mysql的varchar类型对应到Oracle却是varchar2。类似的，大部分数据库都有自己的类型规则。

幸运的是，各大数据库厂商都为自家的数据库提供了jdbc驱动包，它会按照jdbc标准，把自己的SQL类型转换成对应的jdbc类型，而这些jdbc类型都来自java.sql.Types中。

<pre>
以下是所有的类型：

ARRAY, BIGINT, BINARY, BIT, BLOB, BOOLEAN, CHAR, CLOB,
DATALINK, DATE, DECIMAL, DISTINCT, DOUBLE, FLOAT,
INTEGER, JAVA_OBJECT, LONGNVARCHAR, LONGVARBINARY, LONGVARCHAR,
NCHAR, NCLOB, NULL, NUMERIC, NVARCHAR,
OTHER, REAL, REF, ROWID, SMALLINT, SQLXML, STRUCT,
TIME, TIMESTAMP, TINYINT, VARBINARY, VARCHAR
</pre>

数据库中字段的类型最后都会转换成jdbc中的某一个值

<pre>
Jmr采用jdbc类型作为映射的标准的原因:

1.统一标准，小伙伴们不需要关心不同数据库类型的区别，所有类型都在jdbc类型中有对应。
2.方便设置映射，只需要为jdbc类型设置对应开发语言的映射类型。
</pre>

以下是Mysql数据库中的一张表，我们可以看到它不同字段对应的类型。

![](image/model_init_mapping_mapping1.png)

jdbcType即为jdbc类型，Jmr会转换成如下：

* jdbcType是按jdbc标准得到的类型，统一的标准，是我们需要的映射类型。
* dbType是数据库实际类型，它也是按jdbc标准得到的，但是每个数据库都有自己的类型规则。
* type和fullType是我们需要映射到实际语言的类型。其中，type是类型名，如String，Date；fullType是完整的类型名，如java.lang.String, java.util.Date。

![](image/model_init_mapping_mapping2.png)

----------

##<span id="2">映射配置</span>##

点击模型页-->选择映射和转换-->新映射

![](image/model_init_mapping_mapping3.png)

我们取名type，用来做为类型名的映射；右侧双击表格可以填写映射对应的类名。

![](image/model_init_mapping_mapping4.png)

根据自己的需求填写jdbcType对应的类型（此处用java语言为例，也可以使用其它语言）

![](image/model_init_mapping_mapping5.png)

我们再新建一个映射，名为fullType，用来做为完整的类型名的映射。

![](image/model_init_mapping_mapping6.png)

<pre>
小贴士：在编辑类型时，可以使用右侧按钮，从左到右分别为：
* 搜索类型按钮：可以搜索出项目中包含的类型，暂时只支持搜索java类型。
* 打开类型按钮：可以打开类型对应的源码，暂时只支持打开java源码。
* 删除按钮：删除已经输入的类型。
* 
</pre>

![](image/model_init_mapping_mapping7.png)

##<span id="3">在模型中使用映射</span>##

我们配置好映射后，可以在模型中使用配置好的映射。点击模型type和fullType上的图标。

![](image/model_init_mapping_mapping8.png)

以fullType为例，我们选择的映射为fullType；点击转换，它会根据jdbcType的值，生成对应的类型。

![](image/model_init_mapping_mapping9.png)

转换后的结果，可以看到type和fullType已经映射完成。

![](image/model_init_mapping_mapping10.png)


##<span id="4">在预设方案中使用映射</span>##

除了在模型中手动映射，还有更方便的方法，在模型转换的过程中就可以完成映射。

我们在预设方案中设置映射：点击模型页-->选择预设方案-->新预设

![](image/model_init_mapping_mapping11.png)

命名为init，预设方案会自带name，type，jdbcType三个字段。

![](image/model_init_mapping_mapping12.png)

选中type和fullType-->预设转换-->来自列jdbcType，映射分别选type和fullType。

![](image/model_init_mapping_mapping13.png)

在模型转换时，选择init

![](image/model_init_mapping_mapping14.png)

转换后的结果：

![](image/model_init_mapping_mapping10.png)

##<span id="5">转换</span>##

转换使用Action类自定义逻辑得到模型的属性和字段的值。比如很多数据库命名规则是小写加下划线(分割)，比如有表名叫book\_order，转成类名为BookOrder；
有表字段regist\_time，转成类的属性名为registTime，这时候就可以设置转换调用action执行。

##<span id="6">转换配置</span>##

点击模型页-->选择映射和转换-->新转换

![](image/model_init_mapping_convert1.png)

我们取名headLowerCamel

![](image/model_init_mapping_convert2.png)

新建Jmr Convert，在菜单File或者右键菜单->New->Jmr Convert

![](image/model_init_mapping_convert3.png)

如果没有找打，在菜单File或者右键菜单->New->Other->Jmr下也有

![](image/model_init_mapping_convert4.png)

新建一个名为HeadLowerCamelConvert的转换

![](image/model_init_mapping_convert5.png)

Action继承自JmrConvert，它有一个convert实现方法，参数value是传入的值，我们根据传入的值自定义处理逻辑后返回值

<pre>
HeadLowerCamel会根据下化线分割字母大小写
比如数据库中有表里有字段名为regist_time，通过处理后作为java的属性为registTime。
</pre>

![](image/model_init_mapping_convert6.png)

点击右侧按钮搜索Jmr Convert。

![](image/model_init_mapping_convert7.png)

选择HeadLowerCamelConvert。

![](image/model_init_mapping_convert8.png)

我们在配置另外一个转换器HeadUpperCamelConvert，配置过程一样，不再描述。

<pre>
HeadUpperCamelConvert会根据下化线分割字母大小写，并且首字母大写。
比如数据库中有表里有表名为book_order，通过处理后作为java的类名为BookOrder。
</pre>

![](image/model_init_mapping_convert9.png)

##<span id="7">在模型中使用转换</span>##

转换可以用在属性或者字段的属性上。

####<span id="8">属性转换</span>####

我们新建了一个属性名为ClassName，用来作为java的类名。

![](image/model_init_mapping_convert10.png)

java类名头字母是驼峰式大写，我们想从模型的name值去转换，因为name和对应数据库表名一致。

![](image/model_init_mapping_convert11.png)

点击转换图标![](image/model_init_mapping_convert12.png)，只要有这个图标的属性都可以使用转换。

![](image/model_init_mapping_convert13.png)

选择headUpperCanelConvert，对于类名的转换，我们需要头字母大写的驼峰式转换，取值源选择name
，在预览中我们可以看到转换的结果，由book转换成了Book。最后点击转换。

![](image/model_init_mapping_convert14.png)

运行结果，得到的值Book赋给了ClassName。

![](image/model_init_mapping_convert15.png)

####<span id="9">字段转换</span>####

我们选择name，name默认情况下和id的值是一样的，但也可以通过转换得到。

![](image/model_init_mapping_convert16.png)

选择headLowerCanelConvert，对于字段名的转换，我们需要头字母小写的驼峰式转换，取值源字段id
，在预览中我们可以看到转换的结果，字段都转换成驼峰式格式。最后点击转换。、

![](image/model_init_mapping_convert17.png)

运行结果

![](image/model_init_mapping_convert18.png)

当然，也可以给新设的字段设置转换，只要有![](image/model_init_mapping_convert12.png)都可以进行转换。

![](image/model_init_mapping_convert19.png)

##<span id="10">在预设方案中使用转换</span>##

除了在模型中手动转换，还有更方便的方法，在生成模型的过程中就可以完成转换。

点击模型页-->选择预设方案，在之前建立好的预设方案init中，其中type和fullType我们是使用映射，这次选择name-->预设转换，来自列选id，转换器选headLowerCamel。

![](image/model_init_mapping_convert20.png)

同时，我们还可以新设列中预设转换器，我们新建列fieldName，预设转换，来自列选id，转换器选headLowerCamel。

![](image/model_init_mapping_convert21.png)

转换模型时，选择init。

![](image/model_init_mapping_convert22.png)

生成的模型，name和fieldName的字段都已经转换成首字母为小写的驼峰式格式。

![](image/model_init_mapping_convert23.png)








