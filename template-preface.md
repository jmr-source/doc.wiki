# <div align="center">概览</div> #

----------

###目录:###

* [模板的原理](#1)
* [模板的结构](#2)

----------

##<span id="1">模板的原理</span>##

模板文件的扩展名为jet，它会被编译成java模板类；模板引擎类似于机器臂，  
把建模注入后生成代码或者文档，整个过程类似于3D打印机；

![](image/jmr_flow.png)

----------

##<span id="2">模板的结构</span>##

模板的结构如下(点击链接可进入对应的内容)


* <a href="head-template-standard.html">规范</a>
   * <a href="template-name.html">模板命名</a>
* <a href="head-template-instruction.html">指令</a>
   * <a href="template-compile.html">编译声明</a>
   * <a href="template-import.html">导入声明</a>
   * <a href="template-comment.html">注释</a>
* <a href="head-template-script.html">脚本标签</a>
   * <a href="script-declare.html"><%! %> - 声明</a>
   * <a href="script-declare.html"><% %> - 脚本</a>
   * <a href="script-expression.html"><%= %> - 表达式</a>
* <a href="head-template-object.html">内置对象</a>
   * <a href="out.html">out - 打印</a>
   * <a href="head-template-context.html">context - 参数容器</a>
     * <a href="template-var.html">var - 模板参数</a>
     * <a href="template-session-var.html">sessionVar - 全局参数</a>
* <a href="head-template-tag.html">标签</a>
   * <a href="head-tag-entity.html">模型标签</a>
     * <a href="tag-entity.html">entity - 实体对象</a>
     * <a href="tag-field.html">field - 字段</a>
     * <a href="tag-xml.html xml">xml - xml对象</a>
   * <a href="head-tag-common.html">常规标签</a>
     * <a href="tag-get.html">get - 获取参数</a>
     * <a href="tag-set.html">set - 设置参数</a>
     * <a href="tag-if.html">if - 判断</a>        
     * <a href="tag-elseif.html">elseif - 判断</a>
     * <a href="tag-else.html">else - 判断</a> 
     * <a href="tag-for.html">for - 循环迭代</a>
     * <a href="tag-delimiter.html">delimiter - 是否打印分割符</a>
   * <a href="head-tag-xml.html">xml标签</a>
     * <a href="xml:get - 获取xml参数">tag-xml-get.html</a>
     * <a href="xml:set - 设置xml参数">tag-xml-set.html</a>
     * <a href="xml:if - xml判断">tag-xml-if.html</a>
     * <a href="xml:elseif - xml判断">tag-xml-elseif.html</a>
     * <a href="xml:else - xml判断">tag-xml-else.html</a>
     * <a href="xml:for - xml循环迭代">tag-xml-for.html</a>
   * <a href="head-tag-merge.html">合并标签</a>
     * <a href="tag-insert.html">insert - 插入</a>
     * <a href="tag-update.html">update - 更新</a>
   * <a href="head-tag-include.html">嵌套标签</a>
     * <a href="tag-include.html">include - 嵌套模板</a>
   * <a href="head-tag-format.html">格式化标签</a>
     * <a href="tag-f.html">f - 格式化</a>
     * <a href="tag-getf.html">getf - 格式化获取参数</a>
     * <a href="tag-ws.html">ws - 空格</a>
     * <a href="tag-nl.html">nl - 换行</a>
     * <a href="tag-tab.html">tab - 制表</a>
     * <a href="tag-date.html">date - 格式化时间</a>
     * <a href="tag-number.html">number - 格式化数字</a>
   * <a href="head-tag-java.html">java标签</a>
     * <a href="tag-java-package.html">java:package - 得到包名</a>
     * <a href="tag-java-class.html">java:class - 得到类名</a>       
   * <a href="head-tag-task.html">任务标签</a>
     * <a href="tag-task-group.html">task:group - 模型组</a>
     * <a href="tag-task-action.html">task:action - action类</a>
     * <a href="tag-task-template.html">task:template - 模板路径</a>
     * <a href="tag-task-directory.html">task:directory - 生成文件所在目录</a>
     * <a href="tag-task-name.html">task:name - 生成文件名</a>
     * <a href="tag-task-ext.html">task:ext - 生成文件扩展名</a>
     * <a href="tag-task-encoding.html">task:encoding - 生成文件编码</a>
     * <a href="tag-task-mode.html">task:mode - 生成文件模式</a>

![](image/jmr_editor_intro.png)

----------