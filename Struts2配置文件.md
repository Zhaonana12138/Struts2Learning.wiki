## web.xml
web.xml配置文件是一个J2EE的配置文件，决定如何处理元素的HTTP请求由servlet容器。严格来说它不是一个Struts2的配置文件，但它是Struts2的工作需要进行配置的文件。

路径：WebContent/ WEB-INF下web.xml

             <?xml version="1.0" encoding="UTF-8"?>

             <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

                      xmlns="http://java.sun.com/xml/ns/javaee" 

                      xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"

                      xsi:schemaLocation="http://java.sun.com/xml/ns/javaee 

                      http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"

                      id="WebApp_ID" version="3.0">
   
                      <display-name>Struts 2</display-name>

                      <welcome-file-list>

                               <welcome-file>index.jsp</welcome-file>

                       </welcome-file-list>
   
                       <filter>

                               <filter-name>struts2</filter-name>

                               <filter-class>
 
                                        org.apache.struts2.dispatcher.FilterDispatcher

                               </filter-class>

                       </filter>

                       <filter-mapping>

                               <filter-name>struts2</filter-name>

                               <url-pattern>/*</url-pattern>

                       </filter-mapping>

             </web-app>
## struts.xml

             <?xml version="1.0" encoding="UTF-8"?>

             <!DOCTYPE struts PUBLIC

                       "-//Apache Software Foundation//DTD Struts Configuration 2.0//EN"

                       "http://struts.apache.org/dtds/struts-2.0.dtd">

             <struts>

                   <constant name="struts.devMode" value="true" />

                   <package name="helloworld" extends="struts-default">
     
                        <action name="hello" 

                                class="com.yiibai.struts2.HelloWorldAction" 

                                method="execute">

                             <result name="success">/HelloWorld.jsp</result>

                       </action>

                       <-- more actions can be listed here -->

                   </package>

                   <-- more packages can be listed here -->

             </struts>

             可以将文件分割为多个XML文件，并以下列方式将它们导入

             <?xml version="1.0" encoding="UTF-8"?>

             <!DOCTYPE struts PUBLIC

                       "-//Apache Software Foundation//DTD Struts Configuration 2.0//EN"

                       "http://struts.apache.org/dtds/struts-2.0.dtd">

             <struts>

                   <include file="my-struts1.xml"/>

                   <include file="my-struts2.xml"/>

             </struts>

## struts-config.xml

struts-config.xml 配置文件是在Web客户端组件的视图和模型之间的链接

                     SN	                           拦截 & 描述
                      1	          struts-config

                                  This is the root node of the configuration file.

                      2	          form-beans

                                  This is where you map your ActionForm subclass to a name. You use this name as an 
                                  alias for your ActionForm throughout the rest of the struts-config.xml file, and 
                                  even on your JSP pages.

                      3	          global forwards

                                  This section maps a page on your webapp to a name. You can use this name to refer 
                                  to the actual page. This avoids hardcoding URLs on your web pages.

                      4	          action-mappings

                                  This is where you declare form handlers and they are also known as action mappings.

                      5	          controller

                                  This section configures Struts internals and rarely used in practical situations.

                      6	          plug-in

                                  This section tells Struts where to find your properties files, which contain 
                                  prompts and error messages

下面是示例struts-config.xml文件：

               <?xml version="1.0" encoding="ISO-8859-1" ?>
               <!DOCTYPE struts-config PUBLIC
                         "-//Apache Software Foundation//DTD Struts Configuration 1.0//EN"
                         "http://jakarta.apache.org/struts/dtds/struts-config_1_0.dtd">

               <struts-config>

                       <!-- ========== Form Bean Definitions ============ -->
                       <form-beans>
                              <form-bean name="login" type="test.struts.LoginForm" />
                       </form-beans>

                       <!-- ========== Global Forward Definitions ========= -->
                       <global-forwards>
                       </global-forwards>

                       <!-- ========== Action Mapping Definitions ======== -->
                       <action-mappings>
                             <action
                                  path="/login"
                                  type="test.struts.LoginAction" >

                                  <forward name="valid" path="/jsp/MainMenu.jsp" />
                                  <forward name="invalid" path="/jsp/LoginView.jsp" />
                             </action>
                       </action-mappings>

                       <!-- ========== Controller Definitions ======== -->
                       <controller 
                              contentType="text/html;charset=UTF-8"
                              debug="3"
                              maxFileSize="1.618M"
                              locale="true"
                              nocache="true"/>

               </struts-config>