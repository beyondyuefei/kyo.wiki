(该框架已在原公司集群环境长期使用，以kyo命名，是因为我喜欢打拳皇游戏，主角名为kyo)

1、框架说明

  为了解决Tomcat集群环境的session集中存储问题，同时为了保证业务服务的高可用，集群环境在session问题上采用kyo框架实现session会话对象的集中存储，如下图所示:

   ![](http://dl.iteye.com/upload/picture/pic/132827/7a4db74c-8386-3f17-9e39-56d9bb69d50b.png)

2、框架的使用

1) 配置Filter过滤器:
       <filter>
        <filter-name>kyoSessionFilter</filter-name>  
        <filter-class>com.ruijie.framework.kyo.filter.KyoSessionFilter</filter-class>
       </filter>

   默认情况下，Kyo将从classPath跟目录下读取 kyo.properties配置文件，若自定义别的目录存放配置文件，可增加filter参数 config，参数值为配置文件的绝对路径，并且可配置多个，已第一个可用的配置文件为准.

   注意：为保证kyo正常工作，必须将kyo过滤器配置在web.xml中过滤器列表的第一个。

2) Kyo依赖的jar包

   将kyo.jar及其依赖的jar包导入工程的classPath路径下，其所依赖的jar包列表如下:

  ![](http://dl.iteye.com/upload/picture/pic/132823/a32b7542-a7a8-33eb-95bf-e412c585e6bf.png)

3) 默认配置项

   序列化方式: java序列化

   存储方式: redis

   Session超时时间: 30分钟

  配置文件: kyo.properties (classpath下)


4) 修改默认配置

  序列化方式: kyo内置还支持 fastjson、hessin序列化，如需要切换为fastjson，则在配置文件中配置 serialization = fastjson  (建议使用默认的java序列化，因为通常序列化不会成为系统性能瓶颈点，且java序列化较为全面，对于没有默认构造函数的对象，采用其他序列化方式可能会导致错误)

  存储方式: 如果扩展了mysql存储，则可配置为store = mysql，扩展方式下文介绍

  Session超时时间:  如要修改为10分钟，可配为timeout = 10

5) Kyo的扩展点:
  
   Kyo将核心功能，即session序列化和session存储 以SPI接口的形式暴露，任何第三方可将自己的实现方式替换Kyo的默认实现，Kyo的内置功能也是以第三方提供的形式实现，即将自身和第三方平等对待，实现类配置在 /META-INF/services目录下的接口名文件中。因此当需要扩展相关功能点的实现方式时，可自行参考kyo源码包下的代码开发实现:

   com.ruijie.framework.kyo.session.serialization

   com.ruijie.framework.kyo.session.store


6) Kyo的实现原理及不足:

 原理: Kyo根据 servlet规范，实现了自己的HttpSession接口，并且对 HttpServletRequest的实现进行了包装，当执行 request.getSession()，将返回由 Kyo自己实现的HttpSession，而不是web容器内部的HttpSession，从而实现了对Session对象的接管工作.

 ![](http://dl.iteye.com/upload/picture/pic/132825/af235e4b-5025-375e-89a4-a5685874b242.png)


 不足: 目前kyo只是实现了servlet 规范中，最核心的session存储功能，对于session监听器事件尚未实现，考虑此功能较少使用到，如果确实需要的话可在kyo上进一步开发支持。
