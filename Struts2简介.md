Struts2是最早的基于MVC设计模式的轻量级Web框架，它能够合理的划分代码结构，并包含验证框架、国际化框架等多种实用工具框架。 它不只是Struts1下一个版本，它是一个完全重写的Struts架构。

Struts2以WebWork为和核心，采用拦截器的机制来处理用户的请求。

# Struts2特点

## POJO表单和POJO动作 
 - Struts2的Struts框架已经摆脱了动作表单组成部分， Struts2可以使用任何POJO接收的形式输入。同样现在可以看到任何POJO作为一个Action类。

## 标签支持
 - Struts2中，提高了表单标签和新标签允许开发人员编写更少的代码。

## AJAX 支持
 - Struts2中已确认由Web2.0技术接管，并整合到产品中，通过创建AJAX标签，功能非常相似的标准Struts2 标签AJAX支持。

## 易于整合
 - Struts2 集成各种整合与其他框架如Spring，Tiles 和SiteMesh是现在更容易。

## 模板支持
 - 支持生成使用模板。

## 插件支持
 - 可以提高核心Struts2的特性，并增强使用插件。大量的插件可供Struts2。

## 性能分析
 - Struts2的分析，调试和分析应用程序提供了集成。除此之外，Struts还提供了集成的内置调试工具调试。

## 易于修改标签
 - Struts2的标签标注，可以调整使用Freemarker的模板。这并不需要JSP或Java知识。基本HTML，XML和CSS知识是足够修改标签。

## 提倡少配置
 - Struts2 促进较少的配置的帮助下，使用默认的各种设置值。不必配置的东西，除非它不符Struts2的默认设置。

## 视图技术
 - Struts2中有一个很大的支持多个视图选项 (JSP, Freemarker, Velocity 和 XSLT)

# Struts2的缺点

 ## 更大的学习曲线
 - 要使用MVC与Struts，你必须是习惯使用标准的JSP，Servlet API和大量精心设计的框架。

 ## 欠佳的文档
 - Struts有标准的servlet和JSP API的相比，更少的在线资源，许多用户第一时间发现网上Apache文档混乱和管理不善的组织。

 ## 较少透明度
 - Struts应用程序中，有很多幕后比正常的基于Java的Web应用程序，这使得它很难理解的框架。

# Struts2的目录结构

 apps：存放官方提供的实例程序
 docs：存放官方提供的文档
 lib：存放核心类库及第三方插件类库
 src：存放该版本对应的源代码