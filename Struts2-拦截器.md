拦截器在概念上与servlet过滤器或JDK代理类相同。拦截器允许横切功能，把action以及框架分开实现。你可以使用拦截器实现以下操作：

* 在调用action之前提供预处理逻辑。
* 在调用action后提供后处理逻辑。
* 捕获异常，以便可以执行备用处理。

Struts2框架中提供的许多功能都是使用拦截器实现的，包括异常处理，文件上传，生命周期回调和验证等。事实上，由于Struts2将其大部分功能基于拦截器，因此不太可能为每个action分配7个或8个拦截器。

# Struts2框架拦截器

Struts 2框架提供了一个良好的开箱即用的拦截器列表，这些拦截器预先配置好并可以使用。 下面列出了几个重要的拦截器：

序号	拦截器和说明

1	alias   允许参数在请求之间使用不同的别名。

2	checkbox  添加了checkbox自动处理代码，将没有选中的checkbox的内容设定为false,而html默认情况下不提交没有选中的checkbox。

3	conversionError  将错误从ActionContext中添加到Action的属性字段中。

4	createSession 自动创建HttpSession,用来为需要使用到HttpSession的拦截器服务。

5	debugging 提供不同的调试用的页面来展现内部的数据情况。

6	execAndWait 在后台执行Action,同时将用户带到一个中间的等待页面。

7	exception 映射从action到结果抛出的异常，允许通过重定向自动处理异常。

8	fileUpload 便于文件上传。

9	i18n 记录用户选择的locale。

10	logger 通过输出正在执行的action的名称提供简单的日志记录。

11	params 将请求中的参数设置到Action中去。

12	prepare 如果Action实现了Prepareble,则该拦截器调用Action类的prepare方法。

13	profile 通过参数激活profile。

14	scope 将Action状态存入session和application的简单方法。

15	ServletConfig 提供访问HttpServletRequest和HttpServletResponse的方法,以Map的方式访问。

16	timer 以action执行时间的形式提供简单的分析信息。

17	token 检查action的有效性，以防止重复提交表单，通过Token来避免双击。

18	validation 使用action-validation.xml文件中定义的内容校验提交的数据。

19      Message Store 存储或者访问实现ValidationAware接口的Action类出现的消息、错误、字段错误等。

20      Chaining 让前一个Action的属性可以被后一个Action访问，现在和chain类型的result结合使用。

21      Cookies 使用配置的name、value来指定cookies。

22      Model Driven 如果一个类实现了ModelDriven,将getModel得到的结果放在ValueStack中。

23      Scope Model Driven 如果一个Action实现了ScopedModelDriven,则这个拦截器会从相应的Scope中取出model调用Action的setModel方法,将其放入Action内部。

24      Static Parameters 从struts.xml文件将<action>的<param>中的内容设置到对应的Action中。

25      Timer 输出Action招待的时间。

26      Token Session 和Token Interceptor一样,不过双击的时候把请求的数据存储在Session中。

27      Workflow 调用Action的validate方法,一旦有错误返回,重新定位到INPUT页面。

28      Parameter Filter 从参数列表中删除不必要的参数。