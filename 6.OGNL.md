表达式通常用来访问页面中的各种变量,进行结果输出.

struts2中共支持以下几种表达式语言(默认的是OGNL)：

* OGNL：可以方便地操作对象属性的开源表达式语言；

* JSTL：(JSP Standard Tag Library)：JSP2.0集成的标准表达式语言；

* Groovy：基于Java平台的动态语言，它具有时下比较流行的动态语言的一些特性；

* Velocity：一种基于Java的模板匹配引擎。


**OGNL**（Object-Graph Navigation Language）的全称是对象图导航语言，它是一种功能强大的开源表达式语言，使用这种表达式语言，可以通过某种表达式语法，存取Java对象的任意属性，调用Java对象的方法，同时能够自动实现必要的类型转换，如果把表达式看作是一个带有语义的字符串，那么OGNL无疑成为了这个语义字符串与Java对象之间沟通的桥梁。


## OGNL的作用
Struts2默认的表达式语言就是OGNL，它具有以下特点：

              支持对象方法调用，如：objName.methodName();

              支持类静态的方法调用和值访问，表达式的格式：@[类全名（包括包路径）]@[方法名 |  值名]；
                  例如： @java.lang.String@format('foo %s', 'bar')或
                        @tutorial.MyConstant@APP_NAME；

              支持赋值操作和表达式串联；
                  如price=100, discount=0.8,calculatePrice()，这个表达式会返回80；

              访问OGNL上下文（OGNL context）和ActionContext；

              操作（创建）集合对象。

## OGNL的三要素

   ### 表达式
    
       表达式是OGNL的核心，OGNL会根据表达式去对象中取值。所有OGNL操作都是针对表达式解析后进行的。它表明了此次OGNL操作要“做什么”。
   
   ### 根对象

       Root对象可以理解为OGNL的操作对象，表达式规定了“做什么”，而root对象规定了“对谁操作”。     

   ### Context对象
 
       Root对象所在的环境就是OGNL的上下文环境（Context），上下文环境规定了GONL的操作“在哪里进行”。

## OGNL引用方式 
      
* 属性名称：如对象user的属性username,可以使用user.username来获取.

* 方法调用：可以使用user.hashCode()返回当前对象的哈希码.

* 数组元素：对于userlist数组对象,可以使用userlist[0]来引用其中的某一个元素. 

# 使用OGNL表达式

1)要使用OGNL表达式，首先需要在web.xml中添加ActionContextCleanUp过滤器

         <filter>

             <filter-name>struts-cleanup</filter-name>

             <filter-class>org.apache.struts2.dispatcher.ActionContextCleanUp</filter-class>

         </filter>

         <filter-mapping>

             <filter-name>struts-cleanup</filter-name>

             <url-pattern>/*</url-pattern>

         </filter-mapping>

# '#'运算符

用途一般有三种：

1）访问非根对象属性，由于Struts 2中值栈被视为根对象，所以访问其他非根对象时，需要加#前缀。实际上，#相当于ActionContext. getContext()。

parameters：包含当前HTTP请求参数的Map,#parameters.id[0],等价于request.getParameter("id");

request：包含当前HttpServletRequest的属性的Map,#request.userName,等价于request.getAttribute("username");

session：包含当前HttpSession的属性的Map,#session.userName,等价于session.getAttribute("username");

application：包含当前应用的ServletContext的属性的Map,#application.userName,等价于application.getAttribute("username");

attr：用于按request→session→application顺序访问某个属性,#attr.userName,等价于按顺序在request,session,application范围内读取userName属性,直到找到为止。

2）用于过滤和投影（projecting）集合

如person.{?#this.age>20}

?--获取集合中所有满足选择逻辑的对象(拿sql来做比例就是"select * from xxx where age>20")

^--获取集合中第一个满足选择逻辑的对象(拿sql来做比例就是"select top(1) from xxx where age>20")

$--获取集合中最后一个满足选择逻辑的对象

3） 用来构造Map

如#{'foo1':'bar1', 'foo2':'bar2'}

# '%'运算符

用途是在标识的属性为字符串类型时,计算OGNL表达式的值,如：

<s:url value="test.jsp?age=#userlist['admin']">→test.jsp?#userlist['admin']---可见当字符串与OGNL表达式串起来时,只会被当作字符串对待,并不执行

<s:url value="test.jsp?age=%{#userlist['admin']}">→test.jsp?age=44---使用了该符号,就可以使得OGNL表达式被执行

# '$'运算符

两个用途：

1）用于在国际化资源文件中,引用OGNL表达式。例如在资源文件中有一个标签fileName,则可以在资源文件中引用：

validation.require=${getText(fileName)} is required

2）在struts2配置文件中引用OGNL表达式，如：

        <action name="AddPhoto" class="addPhoto">

          <result type="redirect">ListPhotos.action?albumId=${albumId}</result>--但这个albumId是从哪来的呢?

        </action>