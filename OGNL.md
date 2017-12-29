OGNL（Object-Graph Navigation Language）的全称是对象图导航语言，它是一种功能强大的开源表达式语言，使用这种表达式语言，可以通过某种表达式语法，存取Java对象的任意属性，调用Java对象的方法，同时能够自动实现必要的类型转换，如果把表达式看作是一个带有语义的字符串，那么OGNL无疑成为了这个语义字符串与Java对象之间沟通的桥梁。


## OGNL的作用
Struts2默认的表达式语言就是OGNL，它具有以下特点：

              支持对象方法调用，如：objName.methodName();

              支持类静态的方法调用和值访问，表达式的格式：@[类全名（包括包路径）]@[方法名 |  值名]；
                  例如： @java.lang.String@format('foo %s', 'bar')或@tutorial.MyConstant@APP_NAME；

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

    

