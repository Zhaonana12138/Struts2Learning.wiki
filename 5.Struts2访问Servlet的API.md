在Struts2中，Action并没有直接和Servlet API进行耦合，也就是说在Struts2的Action中不能直接访问Servlet API。

## 通过ActionContext类访问

(一般推荐使用，IOC方式，只能获得request，而response则得不到)

         1、public Object get(Object key)：取得HttpServletRequest中key的值;

         2、void put(String key,Object value)：设置HttpServletRequest中key的值为value;

         3、public Map getApplication()：获取封装了ServletContext的Map对象;

         4、void setApplication(Map application)：设置ServletContext实例;

         5、static ActionContext getContext()：静态方法，获取系统的ActionContext实例;

         6、Map getParameters()：类似于HttpServletRequest中的getParametersMap方法;

         7、public Map getSession()：获取封装了HttpSession的Map对象;

         8、void setSession(Map session)：直接传入一个Map实例，将该Map实例里的key-value对转换为session的属性名和属性值;


## 通过特定接口访问

(不推荐，麻烦，非IOC方式，与Servlet API耦合大)

         1、ServletContextAware：实现该接口的Action可以直接访问Web应用的ServletContext实例;

         2、ServletRequestAware：实现该接口的Action可以直接访问用户请求对象的HttpServletRequest的实例;

         3、ServletResponseAware：实现该接口的Action可以直接访问服务器响应的HttpServletResponse的实例;

         4.SessionAware：实现该接口的Action可以直接访问web应用的HttpSession实例；

## 通过ServletActionContext访问

(非IOC方式，强烈推荐使用)

         1.static HttpServletRequest getRequest()：获取web应用的HttpServletRequest对象

         2.static HttpServletResponse getResponse()：获取web应用的HttpServletResponse 对象

         3.static ServletContext getServletContext()：获取web应用的ServletContext对象
          
         4.static PageContext getPageContext()：获取web应用的PageContext对象

       